# A Guide to the XNU Kernel

This is a guide to reading and understanding the XNU kernel source
(xnu-12377.1.9).  It is not a reference manual — it is meant to be read
roughly in order, building up from the big picture to individual data
structures, explaining *why* things are the way they are along the way.

The existing documentation in `doc/` covers individual subsystems well.
This guide connects the dots between them.

---

## 1. Where XNU Sits

Before opening any source file, it helps to know what talks to XNU and
what XNU talks to.

```mermaid
graph TB
    subgraph Userspace
        A[Applications<br/>UIKit / AppKit / SwiftUI]
        F[Frameworks<br/>Foundation, CoreGraphics,<br/>IOKit.framework]
        D[Daemons<br/>launchd, configd,<br/>RunningBoard]
        DK[DriverKit Drivers<br/>USBDriverKit,<br/>NetworkingDriverKit]
    end

    subgraph XNU Kernel
        BSD[BSD Layer<br/>POSIX syscalls, VFS,<br/>networking, signals]
        MACH[Mach Layer<br/>tasks, threads, IPC,<br/>VM, scheduler]
        IOK[IOKit<br/>in-kernel drivers,<br/>power management]
    end

    subgraph Hardware
        CPU[CPU Cores<br/>arm64 / x86_64]
        DEV[Devices<br/>storage, GPU,<br/>USB, NVMe]
        SEP[Secure Enclave<br/>keys, biometrics]
    end

    A -->|POSIX syscalls| BSD
    A -->|Mach traps| MACH
    F -->|libsyscall| BSD
    F -->|MIG RPC| MACH
    D -->|syscalls + Mach IPC| BSD
    DK -->|MIG IPC| IOK

    BSD --> MACH
    IOK --> MACH
    MACH --> CPU
    IOK --> DEV
    MACH -->|SEPOS mailbox| SEP
```

XNU is a hybrid kernel.  It has two "personalities" — Mach and BSD —
that share a single address space but maintain separate abstractions for
almost everything.  Mach provides tasks, threads, IPC ports, virtual
memory, and the scheduler.  BSD provides the POSIX process model, file
descriptors, signals, sockets, and the VFS layer.  IOKit, the driver
framework, sits alongside both, implemented in a restricted subset of
C++.

User processes reach the kernel through two entry points: BSD syscalls
(positive syscall numbers via the `SVC` instruction) and Mach traps
(negative syscall numbers).  DriverKit drivers, which run in user space,
communicate with their in-kernel counterparts via MIG-generated IPC.

---

## 2. The Directory Map

The top-level directory structure maps directly to subsystem boundaries.
Each directory is a separate build unit with its own `conf/files`.

```mermaid
graph LR
    subgraph "Hardware Abstraction"
        PE[pexpert/<br/>Platform Expert<br/>──────────────<br/>DeviceTree, UART,<br/>interrupt controller,<br/>boot-args parsing]
    end

    subgraph "Mach Core - osfmk/"
        KERN[kern/<br/>──────────────<br/>tasks, threads,<br/>zones, scheduler,<br/>startup, turnstiles,<br/>locks, SMR, waitq]
        VM[vm/<br/>──────────────<br/>vm_map, vm_object,<br/>vm_page, pagers,<br/>pageout, compressor]
        IPC[ipc/<br/>──────────────<br/>ports, spaces,<br/>entries, kmsg,<br/>kobjects, vouchers]
        ARM[arm64/ or x86_64/<br/>──────────────<br/>trap handlers,<br/>pmap, PCB,<br/>context switch]
    end

    subgraph "BSD Layer - bsd/"
        BKERN[kern/<br/>──────────────<br/>proc, fork, exec,<br/>exit, signals,<br/>sysctl, memorystatus]
        VFS[vfs/<br/>──────────────<br/>vnodes, mount,<br/>namecache, UBC,<br/>pathname lookup]
        NET[net/ + netinet/<br/>──────────────<br/>sockets, TCP/IP,<br/>ifnet, routing,<br/>packet filter]
        SEC[security/<br/>──────────────<br/>MAC framework,<br/>policy modules,<br/>AMFI hooks]
    end

    subgraph "Driver Layer"
        IOKIT[iokit/<br/>──────────────<br/>IOService, IOWorkLoop,<br/>IOMemoryDescriptor,<br/>power management]
        LIBK[libkern/<br/>──────────────<br/>OSObject, OSCollection,<br/>crypto, compression,<br/>C++ runtime support]
    end

    PE --> KERN
    KERN --> VM
    KERN --> IPC
    ARM --> KERN
    BKERN --> KERN
    BKERN --> VM
    BKERN --> IPC
    VFS --> VM
    IOKIT --> LIBK
    SEC --> BKERN
```

Arrows mean "depends on / calls into."  The dependency flow is
roughly bottom-up: `pexpert` has no dependencies; `osfmk/kern` depends
only on `pexpert` and the arch layer; BSD depends on Mach; IOKit depends
on libkern.

The full dependency tree, in text form:

```
                        +-----------+
                        |  pexpert  |  board-specific HW abstraction
                        +-----+-----+
                              |
                    +---------+---------+
                    |     osfmk/kern    |  startup, locks, zones, tasks,
                    |                   |  threads, scheduler, turnstiles
                    +---------+---------+
                         /    |    \
            +-----------+     |     +-----------+
            |  osfmk/vm |     |     | osfmk/ipc |
            | maps,objs |     |     | ports,msgs|
            | pagers    |     |     | vouchers  |
            +-----+-----+     |     +-----+-----+
                   \          |          /
                    +----+----+----+----+
                         |         |
                    +----+----+----+----+
                    |    bsd/kern       |  bsd_init, proc, fork, exec,
                    |                   |  exit, signals, sysctl
                    +----+----+--------+
                        / |  \      \
           +-----------+  |   +---+  +----------+
           |  bsd/vfs  |  |   |net|  | security |
           | vnodes,   |  |   |TCP|  | MAC fwk  |
           | UBC, mnt  |  |   |UDP|  +----------+
           +-----------+  |   +---+
                          |
                    +-----+------+
                    |  bsd/vm    |  vnode_pager (file-backed pages)
                    +-----+------+  bridges osfmk/vm to VFS
                          |
                    +------+-----+
                    |   iokit    |  driver model (C++), IOWorkLoop,
                    |            |  IOMemoryDescriptor, power mgmt
                    +------+-----+
                          |
                    +------+-----+
                    |  libkern   |  OSObject, collections,
                    |            |  crypto, compression
                    +------+-----+
                          |
                    +------+-----+
                    |   libsa    |  bare bootstrap before
                    +------------+  C++ runtime is ready
```

A note on build plumbing: each top-level directory has a `conf/files`
listing its compilation units and a `conf/Makefile.{arch}` selecting
architecture-specific sources.  The build iterates these per
`(ARCH_CONFIG, KERNEL_CONFIG, MACHINE_CONFIG)` triple.  MIG `.defs`
files (85 total, mostly under `osfmk/mach/`) generate server stubs
(kernel-side dispatch by message ID), user stubs (user-space wrappers in
libsyscall), and header pairs for both sides.  The subsystem number in
each `.defs` file (e.g., `mach_port 3200`) is the base message ID;
`ipc_kobject.c` dispatches incoming messages to the correct MIG-generated
server routine.

---

## 3. Where to Start Reading

Start from the outside in, then follow the boot path.

### Phase 1 — Orientation

1. **`osfmk/kern/startup.h`** — Read the `startup_subsystem_id_t` enum.
   This is the kernel's initialization spine; every subsystem you will
   encounter is listed here in the order it comes to life.

2. **`doc/lifecycle/startup.md`** — Companion prose for each startup
   phase.  Explains what services become available at each stage and how
   ranks order initializers within a phase.

3. **`bsd/sys/proc_ro.h`** — The `proc_ro` struct is the Rosetta Stone
   between Mach and BSD.  It holds the read-only fields that both
   `task_t` and `proc_t` point to and is the canonical place to see what
   belongs to each side.

### Phase 2 — Mach layer (osfmk/)

4. **`osfmk/kern/task.h`** — The task struct.  Note `map` (address
   space), `bsd_info_ro` (BSD linkage), and `itk_*` ports (IPC
   identity).

5. **`osfmk/kern/zalloc.h`** then **`doc/allocators/api-basics.md`** —
   Every kernel data structure is allocated from a zone.  Understand
   zone creation flags (`ZC_CACHING`, `ZC_READONLY`, `ZC_PERCPU`) before
   diving into any subsystem that allocates objects.

6. **`osfmk/ipc/ipc_port.h`** then **`doc/mach_ipc/kmsg.md`** — Ports
   are XNU's capability tokens.  The kmsg doc explains the four
   in-memory message layouts and the security rationale for separating
   kernel pointers from user-controlled data.

7. **`osfmk/vm/vm_map.h`** then **`osfmk/vm/vm_object.c`** (first 200
   lines) — The VM object/shadow chain is the core abstraction for
   copy-on-write.  Read `doc/vm/pageout_scan.md` for the eviction
   policy.

8. **`osfmk/kern/sched_prim.h`** then
   **`doc/scheduler/sched_clutch_edge.md`** — The three-level clutch
   scheduler (root bucket / thread group / thread) replaces the flat
   Mach priority queue.

### Phase 3 — BSD layer (bsd/)

9. **`bsd/kern/bsd_init.c`** (`bsd_init()`) — This is the only function
   the Mach side calls to start BSD.  Trace its `set_bsdtask_info()`
   call to see how the kernel process is stitched to `kernel_task`.

10. **`bsd/kern/syscalls.master`** — The syscall table source.
    `makesyscalls.sh` generates `init_sysent.c`, `syscall.h`, and
    `sysproto.h` from it.  Mach traps are separate
    (`osfmk/mach/mach_traps.h`).

11. **`bsd/sys/proc_internal.h`** — The `proc` struct.  Note the
    per-process locks (`p_mlock`, `p_ucred_mlock`, `p_slock`) and their
    documented ordering (TTYL > LL > PGL).

12. **`bsd/sys/vnode_internal.h`** — VFS vnode.  Pay attention to the
    dual reference counts (`v_usecount` vs `v_iocount`) and the
    credential cache (`v_cred`, `v_authorized_actions`).

### Phase 4 — Supporting subsystems

13. **`security/mac_framework.h`** — MAC policy hooks.  Every security
    decision point in the kernel has a `mac_*_check_*` callout.

14. **`pexpert/pexpert/pexpert.h`** — The platform expert abstracts
    board-specific hardware (UART, interrupt controller, device tree).

15. **`libkern/libkern/c++/OSObject.h`** — Root of the I/O Kit class
    hierarchy.  Understand `OSMetaClass` RTTI and `OSDeclare*/OSDefine*`
    macros before reading any driver code.

16. **`iokit/IOKit/IOService.h`** — Driver lifecycle: `init` / `probe` /
    `start` / `stop`.  `IOWorkLoop` + `IOCommandGate` is the event-loop
    pattern all drivers use for synchronized access.

---

## 4. The Task/Proc Duality

The most important thing to understand about XNU is that every process
is represented by *two* objects: a Mach `task_t` and a BSD `proc_t`.
This is not historical debt — it is an intentional design.

Mach `task_t` owns the address space, IPC port namespace, and threads.
BSD `proc_t` owns the process hierarchy, signals, file descriptors, and
credentials.  They are linked through `proc_ro` — a read-only zone
allocation that holds pointers in both directions (`pr_proc`, `pr_task`).

```mermaid
classDiagram
    class task {
        vm_map_t map
        ipc_space_t itk_space
        proc_ro* bsd_info_ro
        queue_head_t threads
        coalition_t[] coalitions
        ledger_t ledger
        uint32_t t_flags
    }

    class proc {
        pid_t p_pid
        proc* p_pptr -- parent
        filedesc* p_fd
        sigacts* p_sigacts
        lck_mtx_t p_mlock
        uint16_t p_stat
        list_t p_children
    }

    class proc_ro {
        proc* pr_proc
        task* pr_task
        uint64_t p_uniqueid
        uint32_t p_csflags
        ucred* p_ucred -- SMR
        syscall_filter_mask
        security_token_t sec_token
        audit_token_t audit_token
        uint32_t t_flags_ro
    }
    note for proc_ro "ZC_READONLY zone"

    class thread {
        task_t task
        uint16_t sched_pri
        uint16_t base_pri
        sched_mode_t sched_mode
        wait_event_t wait_event
        turnstile* turnstile
        uthread* uthread
        thread_group_t thread_group
    }

    class uthread {
        proc_t uu_proc
        int uu_rval[2]
        sigset_t uu_sigmask
        vfs_context_t uu_context
    }

    task "1" --> "*" thread : threads list
    task "1" --> "1" proc_ro : bsd_info_ro
    proc "1" --> "1" proc_ro : via proc_ro_get
    proc_ro "1" --> "1" task : pr_task
    proc_ro "1" --> "1" proc : pr_proc
    thread "1" --> "1" uthread : BSD personality
    uthread --> proc : uu_proc
```

Not every Mach task has a BSD proc — kernel worker tasks do not.  The
kernel deliberately checks `task_has_proc()` before touching BSD state.
`set_bsdtask_info()` panics if you try to associate a proc with the
wrong task; this is an integrity check, not a setter.

The `proc_ro` struct lives in a `ZC_READONLY` zone, which means its
pages are mapped read-only to the kernel itself.  Writes go through
`zalloc_ro_mut()`, which temporarily remaps the page.  This exists
because modern attackers favour data-only attacks over control-flow
hijacking (PAC makes the latter hard).  Credentials (`ucred`), MAC
labels, and code-signing flags all live here — anything an attacker
would target to escalate privilege.  See `doc/allocators/read-only.md`.

---

## 5. How Code Gets to the Kernel

There are two completely separate paths from userspace into the kernel.

```mermaid
flowchart TB
    USR[Userspace Process] -->|"SVC #0x80 (arm64)"| EXC[Exception Vector<br/>sleh.c: handle_svc]

    EXC -->|"syscall number >= 0"| UNIX[unix_syscall<br/>systemcalls.c]
    EXC -->|"syscall number < 0<br/>negated Mach trap number"| MACH_T[mach_syscall<br/>systemcalls.c]
    EXC -->|"0x80000000 bit set"| MDEP[machdep_syscall<br/>platform-specific]

    UNIX --> SYSENT["sysent[] table<br/>generated from<br/>syscalls.master"]
    SYSENT --> HANDLER["sy_call()<br/>e.g. read, write,<br/>open, fork, ioctl"]

    MACH_T --> MTABLE["mach_trap_table[]<br/>mach_traps.h"]
    MTABLE --> MHANDLER["e.g. mach_msg_trap,<br/>task_for_pid,<br/>thread_switch"]

    MHANDLER -->|"mach_msg_trap<br/>sends a Mach message"| MIG_FLOW[ipc_kmsg_send<br/>then ipc_kobject_server<br/>then MIG server stub]

    style USR fill:#e1f5fe
    style EXC fill:#fff3e0
    style UNIX fill:#e8f5e9
    style MACH_T fill:#fce4ec
```

| Path | Definition | Dispatch table | Trap mechanism |
|------|-----------|----------------|----------------|
| BSD syscalls | `bsd/kern/syscalls.master` | `sysent[]` in generated `init_sysent.c` | `syscall` instruction, number in register |
| Mach traps | `osfmk/mach/mach_traps.h` | `mach_trap_table[]` | negative syscall numbers |

BSD syscalls are the familiar POSIX interface: `read`, `write`, `open`,
`fork`, `ioctl`, and so on.  The syscall number (a non-negative integer
in a register) indexes into the `sysent[]` table.

Mach traps use *negative* syscall numbers.  Most Mach functionality is
not exposed through traps directly — instead, `mach_msg_trap` is the
universal entry point.  A user process marshals arguments into a Mach
message, sends it to a kernel port, and the kernel dispatches it through
MIG-generated server stubs.

---

## 6. Mach IPC — The Capability System

Mach IPC is the most distinctive subsystem in XNU.  Ports are capability
tokens: holding a send right to a port grants the ability to send
messages to whatever is on the other end.  The kernel itself is on the
receiving end of many ports, which is how user processes invoke kernel
services beyond simple syscalls.

### The name-to-port chain

Each task has an IPC space (a per-task namespace).  Inside that space,
*names* (32-bit integers like `0x103`) map to *entries*, and each entry
points to an *ipc_port* kernel object.

```mermaid
classDiagram
    class ipc_space {
        is_table_t is_table
        ipc_entry_num_t is_table_size
        lck_mtx_t is_lock
        task_t is_task
        ipc_space_policy_t is_policy
    }
    note for ipc_space "per-task namespace"

    class ipc_entry {
        mach_port_name_t ie_name
        mach_port_type_t ie_bits
        ipc_object_t ie_object
        uint32_t ie_index
        uint32_t ie_dist
    }
    note for ipc_entry "bits encode: type, gen,\nurefs, pinned flag"

    class ipc_port {
        ipc_mqueue ip_messages
        ipc_space_t ip_receiver
        natural_t ip_srights
        natural_t ip_sorights
        ipc_kobject_type_t ip_kotype
        ipc_kobject_t ip_kobject
        turnstile* ip_turnstile
        boolean_t ip_pinned
        boolean_t ip_immovable_receive
    }
    note for ipc_port "zone: ipc_port_zone"

    class ipc_kmsg {
        mach_msg_header_t* ikm_header
        ipc_kmsg_vector_t ikm_kdata
        ipc_kmsg_vector_t ikm_udata
        ipc_port_t ikm_voucher_port
        mach_msg_type_name_t ikm_type
    }
    note for ipc_kmsg "four layout variants"

    class kernel_object["kernel object\n(task, thread,\nsemaphore, clock)"]

    ipc_space "1" --> "*" ipc_entry : is_table
    ipc_entry --> ipc_port : ie_object
    ipc_port --> kernel_object : ip_kobject
    ipc_port "1" --> "*" ipc_kmsg : ip_messages queue
    ipc_port --> ipc_space : ip_receiver
```

### Message flow

When a user process calls a MIG-generated function (say,
`mach_port_allocate()`), here is the full journey through the kernel:

```mermaid
sequenceDiagram
    participant U as User Process
    participant LIB as libsyscall<br/>MIG user stub
    participant TRAP as mach_msg_trap
    participant SEND as ipc_kmsg_send
    participant PORT as ipc_port<br/>(destination)
    participant KOBJ as ipc_kobject_server
    participant MIG as MIG server stub
    participant IMPL as Kernel impl

    U->>LIB: mach_port_allocate()
    LIB->>LIB: marshal args into<br/>mach_msg header + body
    LIB->>TRAP: mach_msg_trap(send|recv)
    TRAP->>SEND: ipc_kmsg_send()
    SEND->>SEND: copyin msg + descriptors<br/>(separate kdata/udata)
    SEND->>PORT: enqueue kmsg on port
    Note over PORT: Port has ip_kotype<br/>identifying kernel object
    PORT->>KOBJ: ipc_kobject_server()
    KOBJ->>KOBJ: lookup MIG subsystem<br/>by msgh_id range
    KOBJ->>MIG: dispatch to routine[id - base]
    MIG->>MIG: unmarshal args from kmsg
    MIG->>IMPL: call real implementation
    IMPL-->>MIG: return result
    MIG-->>KOBJ: marshal reply kmsg
    KOBJ-->>TRAP: ipc_kmsg_put (copyout)
    TRAP-->>U: mach_msg returns
```

### Why kmsgs split kernel pointers from user data

Message descriptors (which contain kernel port pointers in flight) are
stored separately from the message body (which contains user-controlled
bytes).  Four layout variants (`IKM_TYPE_ALL_INLINED`, `UDATA_OOL`,
`KDATA_OOL`, `ALL_OOL`) trade inline space for this separation.

Mach messages have been the primary kernel exploitation vector for a
decade.  Mixing pointers and attacker-controlled data in the same
allocation gave attackers adjacent-overwrite primitives.  The split makes
heap shaping attacks significantly harder.  Descriptors are also
PAC-signed while messages are in flight (`__ipc_desc_sign`), and the
header/trailer carry a gPAC signature diversified by the kmsg address.

### Pinned entries defend against confused-deputy attacks

Task and thread control ports are "pinned" in their owning IPC space:
the send right cannot be deallocated while the task/thread is alive.
This prevents an attacker from freeing and recycling a task port name to
confuse code that assumes `mach_task_self()` always refers to the current
task.

The enforcement level depends on process hardening: hardened processes
get a process-kill; others get `KERN_INVALID_CAPABILITY` and a guard
exception.

### Port-based security model

```mermaid
graph TB
    subgraph "Task A IPC Space"
        NAME1["name 0x103<br/>type: SEND<br/>urefs: 2"]
        NAME2["name 0x207<br/>type: SEND_ONCE"]
        NAME3["name 0x30b<br/>type: RECV<br/>pinned: yes"]
    end

    subgraph "Kernel Port Objects"
        PORT_A["ipc_port - task B control<br/>ip_receiver: task B space<br/>ip_kotype: IKOT_TASK_CONTROL<br/>ip_kobject: task B ptr<br/>ip_srights: 3<br/>ip_messages: queue"]
        PORT_B["ipc_port - task A self<br/>ip_receiver: task A space<br/>ip_kotype: IKOT_TASK_CONTROL<br/>ip_kobject: task A ptr<br/>ip_pinned: true"]
    end

    subgraph "Security Checks"
        POL["ipc_policy_array<br/>per port-type rules:<br/>can move? can copy?<br/>reply semantics?<br/>immovable recv?"]
        SPACE_POL["is_policy dPAC-signed<br/>platform_binary?<br/>hardened_runtime?<br/>simulated?"]
    end

    NAME1 -->|ie_object| PORT_A
    NAME3 -->|ie_object| PORT_B
    PORT_A -->|kobject| TASK_B["task_t - task B"]
    PORT_B -->|kobject| TASK_A["task_t - task A"]

    NAME1 -.->|checked against| POL
    NAME1 -.->|checked against| SPACE_POL
```

---

## 7. Virtual Memory

XNU's virtual memory system implements copy-on-write through a shadow
chain of `vm_object` structures.  Understanding this chain is essential
to understanding `fork()`, memory-mapped files, and page fault handling.

### The object/shadow chain

```mermaid
classDiagram
    class vm_map {
        pmap_t pmap
        vm_map_entry hdr_entries
        int nentries
        lck_rw_t lock
    }

    class vm_map_entry {
        vm_map_offset_t start
        vm_map_offset_t end
        vm_object_t object
        vm_object_offset_t offset
        vm_prot_t protection
        vm_prot_t max_protection
        vm_inherit_t inheritance
        boolean_t needs_copy
    }

    class vm_object {
        vm_page_queue resident_pages
        vm_object_t shadow
        vm_object_offset_t vo_shadow_offset
        memory_object_t pager
        uint32_t ref_count
        uint32_t resident_page_count
        vm_object_t copy
        boolean_t internal
    }
    note for vm_object "zone: vm_object_zone"

    class vm_page {
        vm_object_t vmp_object
        vm_object_offset_t vmp_offset
        ppnum_t vmp_phys_page
        unsigned vmp_busy : 1
        unsigned vmp_dirty : 1
        unsigned vmp_laundry : 1
    }
    note for vm_page "zone: vm_page_zone"

    class pmap {
        tt_entry_t* tte
        uint32_t ref_count
    }
    note for pmap "HW page tables"

    vm_map "1" --> "*" vm_map_entry
    vm_map_entry --> vm_object : object + offset
    vm_object --> vm_object : shadow chain - COW
    vm_object "1" --> "*" vm_page : resident pages
    vm_map --> pmap : hardware mapping
    vm_page ..> pmap : pmap_enter installs PTE
```

A `vm_map` is a task's address space.  It contains a list of
`vm_map_entry` structures, each describing a contiguous range of virtual
addresses.  Each entry points to a `vm_object`, which is the backing
store.  When `fork()` creates a child, the parent's `vm_object` is not
copied — instead, a new shadow object is interposed.  Both parent and
child point to their own shadow, which points back to the original.
Pages are only physically copied when one side writes (copy-on-write).

### Resolving a page fault

When a thread touches an address that has no hardware page table entry,
`vm_fault_internal` walks the shadow chain to find or create the page:

```mermaid
flowchart TB
    FAULT["vm_fault(map, vaddr, fault_type)"]
    FAULT --> LOOKUP["vm_map_lookup_and_lock_object<br/>find vm_map_entry for vaddr,<br/>get object, offset, protection"]

    LOOKUP --> CHECK_PAGE{"page resident<br/>in object?"}

    CHECK_PAGE -->|yes, clean| ENTER["vm_fault_enter<br/>pmap_enter: install<br/>PTE in hardware<br/>page table"]

    CHECK_PAGE -->|"yes, but COW<br/>write fault"| COW["copy-on-write<br/>vm_page_copy: alloc new page,<br/>copy contents,<br/>insert into top object"]
    COW --> ENTER

    CHECK_PAGE -->|no| SHADOW{"object has<br/>shadow?"}

    SHADOW -->|yes| WALK["cur_object = shadow<br/>cur_offset += shadow_offset<br/>walk up shadow chain"]
    WALK --> CHECK_PAGE

    SHADOW -->|no| PAGER{"object has<br/>pager?"}

    PAGER -->|yes, vnode_pager| FILE_IN["memory_object_data_request<br/>read page from file<br/>via VFS / UBC"]
    FILE_IN --> ENTER

    PAGER -->|yes, compressor| DECOMP["vm_compressor_pager_get<br/>decompress page<br/>from compressor store"]
    DECOMP --> ENTER

    PAGER -->|"no pager<br/>anonymous"| ZERO["vm_page_zero_fill<br/>allocate + zero a page<br/>demand zero / ZFOD"]
    ZERO --> ENTER

    ENTER --> DONE["return KERN_SUCCESS<br/>thread resumes"]

    style FAULT fill:#e1f5fe
    style DONE fill:#c8e6c9
```

There are four outcomes: the page is already resident (fast path), it
needs to be copied on write, it needs to be paged in from a file or
decompressed, or it is a fresh anonymous page that gets zero-filled.

---

## 8. The Scheduler

Traditional Mach scheduled individual threads by decayed priority.  XNU
replaces this with a three-level **clutch scheduler** that groups threads
instead of sorting them individually.

```mermaid
graph TB
    subgraph "Per-Cluster Root Hierarchy"
        direction TB
        RB_FP["Root Bucket: FIXPRI<br/>realtime / AboveUI<br/>selected by native<br/>priority comparison"]
        RB_FG["Root Bucket: FG<br/>WCEL = 0 us<br/>Warp = 8 ms"]
        RB_IN["Root Bucket: IN<br/>WCEL = 37.5 ms<br/>Warp = 4 ms"]
        RB_DF["Root Bucket: DF<br/>WCEL = 75 ms<br/>Warp = 2 ms"]
        RB_UT["Root Bucket: UT<br/>WCEL = 150 ms<br/>Warp = 1 ms"]
        RB_BG["Root Bucket: BG<br/>WCEL = 250 ms<br/>Warp = 0 ms"]

        EDF{{"EDF priority queue<br/>ordered by deadline =<br/>first_runnable + WCEL"}}

        RB_FP --> EDF
        RB_FG --> EDF
        RB_IN --> EDF
        RB_DF --> EDF
        RB_UT --> EDF
        RB_BG --> EDF
    end

    EDF -->|selects| WINNER_RB[Winning Root Bucket]

    WINNER_RB --> CB_RQ{{"Clutch Bucket Runqueue<br/>ordered by priority =<br/>max thread_pri +<br/>interactivity_score"}}

    subgraph "Clutch Buckets per thread group"
        CB1["Safari TG<br/>interactive=high<br/>3 runnable threads"]
        CB2["Photos Sync TG<br/>interactive=low<br/>5 runnable threads"]
        CB3["Mail TG<br/>interactive=med<br/>1 runnable thread"]
    end

    CB1 --> CB_RQ
    CB2 --> CB_RQ
    CB3 --> CB_RQ

    CB_RQ -->|selects| WINNER_CB[Winning Clutch Bucket]

    WINNER_CB --> TH_RQ{{"Thread Runqueue<br/>Mach priority decay:<br/>sched_pri = f(base_pri,<br/>cpu_usage, load)"}}

    subgraph "Threads"
        T1["Thread A<br/>sched_pri=47"]
        T2["Thread B<br/>sched_pri=44"]
        T3["Thread C<br/>sched_pri=41"]
    end

    T1 --> TH_RQ
    T2 --> TH_RQ
    T3 --> TH_RQ

    TH_RQ -->|selects| RUN["Thread A runs<br/>on this CPU"]
```

The three levels are:

- **Root buckets** (QoS class, e.g. UI / Default / Background) —
  selected by Earliest Deadline First with a "warp" mechanism for
  latency-sensitive bursts.
- **Clutch buckets** (per thread group within a QoS) — selected by
  interactivity score (block-time / CPU-time ratio).
- **Threads** — within a clutch bucket, classic priority decay.

Why grouping matters: thread-level scheduling cannot distinguish between
a UI thread and a background daemon at the same numeric priority.  Thread
groups let the scheduler prefer the app the user is interacting with,
even when a background sync job has inflated its priority.

---

## 9. Locking and Concurrency

XNU historically serialized all BSD code through a single "kernel funnel"
lock.  The funnel is long gone, replaced by fine-grained per-object
locks.  The synchronization mechanisms, from lightest to heaviest:

```mermaid
graph TB
    subgraph "Lock-Free"
        ATOMIC["os_atomic_*<br/>single-word CAS,<br/>load-acquire,<br/>store-release"]
        SMR_L["SMR sections<br/>read-side: smr_enter/leave<br/>write-side: smr_call<br/>Used by: IPC entry<br/>lookup, ucred access"]
    end

    subgraph "Spinning"
        HW["hw_lock_lock<br/>lowest-level spin,<br/>disables preemption"]
        SIMPLE["lck_spin_t<br/>thin wrapper on hw_lock<br/>with lock group stats"]
    end

    subgraph "Blocking"
        MTX["lck_mtx_t<br/>adaptive mutex:<br/>spins if owner is<br/>running, else blocks.<br/>Supports turnstile PI"]
        RW["lck_rw_t<br/>reader-writer lock:<br/>multiple readers OR<br/>one writer.<br/>Writer gets PI via<br/>turnstile"]
    end

    subgraph "Priority Inheritance"
        TURN_L["turnstile<br/>tracks resource owner,<br/>boosts owner to max<br/>waiter priority.<br/>Used by: mutexes,<br/>rw-locks, IPC ports,<br/>kernel semaphores"]
    end

    subgraph "Condition Signaling"
        WAITQ_L["waitq<br/>event-based sleep<br/>with wakeup_one /<br/>wakeup_all"]
    end

    ATOMIC --> SMR_L
    HW --> SIMPLE
    SIMPLE --> MTX
    MTX --> TURN_L
    RW --> TURN_L
    TURN_L --> WAITQ_L
```

### Turnstiles replaced wait queues for priority inheritance

Wait queues have no notion of who is holding a resource.  Turnstiles
track the current owner, enabling the kernel to boost the owner's
priority to the level of the highest-priority waiter (priority
inheritance).  This prevents priority inversion across IPC, mutexes, and
reader-writer locks.

Turnstiles are also used for IPC port sends: if a send blocks because
the queue is full, the sender's priority propagates to the receiver
through `ipc_importance`.

### SMR replaces RCU for lock-free reads

Safe Memory Reclamation (`osfmk/kern/smr.h`) lets readers traverse data
structures without acquiring any lock.  Writers defer freeing until all
readers that could have observed the old pointer have left their critical
sections.

It is used in IPC space table lookups (`ipc_entry_lookup`), process
credential access (`p_ucred`), and other hot read paths.

Unlike Linux RCU, SMR does not use per-CPU callback lists.  It instead
batches deferred frees through generation counters, which avoids the
thundering-herd problem RCU has on CPU-hotplug.

### Lock ordering

Per-process locks (`p_mlock`, `p_ucred_mlock`, `p_slock`) and
per-subsystem locks (VFS, networking, IPC) have a documented ordering
(e.g. `TTYL > LL > PGL` in `proc_internal.h`).  Lock groups (`lck_grp_t`)
provide per-subsystem statistics for debugging contention.

---

## 10. The Zone Allocator

Every kernel data structure is allocated from a zone.  This is a
security boundary, not just a performance optimization.

```mermaid
flowchart TB
    subgraph "Allocation Fast Path"
        CALL["zalloc(zone)<br/>or kalloc_type(size, type)"]
        CACHE{"per-CPU<br/>magazine<br/>non-empty?"}
        CACHE -->|yes| POP["pop from magazine<br/>no locks, just<br/>disable preemption"]
        CACHE -->|no| DEPOT{"zone depot<br/>full magazines<br/>available?"}
        DEPOT -->|yes| SWAP["swap empty magazine<br/>for full one"]
        DEPOT -->|no| EXPAND["zone_expand_locked<br/>allocate new pages,<br/>carve into elem_size<br/>chunks, add to freelist"]
    end

    POP --> RETURN["return zeroed element"]
    SWAP --> POP
    EXPAND --> POP

    subgraph "Security Features"
        SEG["Type Segregation<br/>each zone = 1 type<br/>proc never shares<br/>pages with ipc_port"]
        REQ["zone_require(ptr, zone)<br/>runtime check: ptr<br/>came from expected zone"]
        RO_Z["ZC_READONLY zone<br/>pages mapped RO,<br/>writes only via<br/>zalloc_ro_mut"]
        TYPED["kalloc_type<br/>compiler-derived sig<br/>ptr types isolated<br/>from data-only"]
    end

    RETURN -.-> SEG
    RETURN -.-> REQ

    style RO_Z fill:#fff3e0
    style CALL fill:#e1f5fe
```

Zones enforce **type segregation**: a `proc` and an `ipc_port` can never
share a page.  `zone_require()` validates at runtime that a pointer
actually came from the expected zone, catching use-after-free and type
confusion.

The typed allocator (`kalloc_type`) goes further: it uses
compiler-derived type signatures to route allocations so that
pointer-containing types never share pages with data-only types.  This
defeats a class of exploitation that overlaps a freed pointer-type object
with attacker-controlled data bytes.

`ZC_READONLY` zones store allocations in pages that are mapped read-only
to the kernel itself.  Writes go through `zalloc_ro_mut()`, which
temporarily remaps the page.  This is used for `proc_ro`, credentials
(`ucred`), and MAC labels — anything an attacker would target to escalate
privilege.

---

## 11. Security Architecture

Every syscall and IPC message passes through multiple security
boundaries.  Here is the full chain:

```mermaid
flowchart LR
    REQ["Incoming Request<br/>syscall or Mach msg"]

    REQ --> SANDBOX["Sandbox<br/>MAC policy<br/>profile-based<br/>allow/deny"]

    SANDBOX -->|allowed| AMFI["AMFI<br/>MAC policy<br/>code signing,<br/>entitlements"]

    AMFI -->|allowed| CRED["Credential Check<br/>kauth / ucred<br/>UID/GID, groups,<br/>POSIX perms"]

    CRED -->|allowed| KOBJECT["Kernel Object<br/>Access Check<br/>port type policy,<br/>pinned entries"]

    KOBJECT -->|allowed| RO["Data Integrity<br/>proc_ro RO zone,<br/>PAC on ptrs,<br/>zone_require"]

    RO -->|validated| EXEC["Execute<br/>Operation"]

    SANDBOX -->|denied| DENY["EPERM /<br/>KERN_DENIED"]
    AMFI -->|denied| DENY
    CRED -->|denied| DENY
    KOBJECT -->|denied| DENY

    style DENY fill:#ffcdd2
    style EXEC fill:#c8e6c9
```

The layers, inside out:

1. **Sandbox** — a MAC policy module that enforces per-process profiles.
   Most App Store apps run in a tight sandbox that denies access to most
   of the filesystem, network, and IPC namespace.

2. **AMFI** (Apple Mobile File Integrity) — another MAC policy module
   that enforces code signing and entitlements.  Entitlements gate access
   to privileged kernel interfaces.

3. **Credential checks** — classic POSIX UID/GID authorization through
   kauth and the `ucred` structure.

4. **Kernel object access checks** — per-port-type policy
   (`ipc_policy_array`) that controls whether a right can be moved,
   copied, or sent.  IPC space policy (`is_policy`, dPAC-signed)
   distinguishes platform binaries from third-party code.

5. **Data integrity** — read-only zones, PAC-signed pointers, and
   `zone_require()` ensure that even if an attacker gets arbitrary
   write, they cannot modify security-critical structures without
   detection.

---

## 12. Boot Sequence

From power-on to `launchd`:

```mermaid
flowchart TB
    subgraph "Firmware"
        BOOT["iBoot / EFI<br/>loads kernel<br/>+ DeviceTree"]
    end

    subgraph "Early Machine Init"
        ENTRY["arm_init / i386_init<br/>page tables,<br/>exception vectors,<br/>bootstrap CPU data"]
        PE_INIT["PE_init_platform<br/>parse DeviceTree,<br/>configure UART,<br/>read boot-args"]
    end

    subgraph "STARTUP subsystems in order"
        S1["TUNABLES<br/>parse boot-args<br/>into globals"]
        S3["LOCKS<br/>LCK_GRP, LCK_MTX,<br/>LCK_SPIN init"]
        S4["KPRINTF<br/>console output"]
        S5["PMAP_STEAL<br/>carve out memory<br/>before allocator"]
        S6["KMEM<br/>kmem_alloc ready"]
        S7["ZALLOC<br/>zone + kalloc init"]
        S8["PERCPU<br/>per-CPU data"]
        S9["MACH_IPC<br/>port/space/entry<br/>zones + tables"]
        S10["SYSCTL<br/>register tree"]
        S11["EARLY_BOOT<br/>interrupts ON,<br/>preemption ON"]
    end

    subgraph "BSD Bootstrap"
        BSD_INIT["bsd_init<br/>create proc0,<br/>set_bsdtask_info,<br/>mount rootfs,<br/>init VFS/network"]
        LOAD_INIT["load_init_program<br/>exec /sbin/launchd<br/>as PID 1"]
    end

    subgraph "Lockdown"
        LD["STARTUP_SUB_LOCKDOWN<br/>unmap __startup_func,<br/>__startup_data.<br/>SECURITY_READ_ONLY_LATE<br/>becomes read-only"]
    end

    BOOT --> ENTRY --> PE_INIT
    PE_INIT --> S1 --> S3 --> S4 --> S5 --> S6 --> S7 --> S8 --> S9 --> S10 --> S11
    S11 --> BSD_INIT --> LOAD_INIT
    LOAD_INIT --> LD

    style LD fill:#ffecb3
```

Rather than a hand-maintained sequence of `foo_init()` calls, subsystems
register themselves with `STARTUP()` macros.  The linker collects these
into `__startup_data` / `__startup_func` sections, and
`kernel_startup_bootstrap()` runs them in `(subsystem, rank)` order.

After lockdown, the startup sections are **unmapped entirely** and
`SECURITY_READ_ONLY_LATE` data becomes read-only.  This shrinks the
attack surface by removing code and making configuration immutable after
boot.

---

## 13. Process Lifecycle

Fork, exec, exit — and how the Mach/BSD duality plays out in each.

```mermaid
stateDiagram-v2
    [*] --> fork1: fork() / posix_spawn()

    fork1 --> cloneproc: fork1() calls cloneproc()

    state cloneproc {
        direction LR
        ct: task_create_internal<br/>COW vm_map_fork
        cp: forkproc<br/>alloc proc + proc_ro<br/>copy credentials
        lk: set_bsdtask_info<br/>link task and proc<br/>via proc_ro
        th: thread_create<br/>first thread

        ct --> cp
        cp --> lk
        lk --> th
    }

    cloneproc --> running: thread_resume()
    running --> exec: posix_spawn / execve()

    state exec {
        direction LR
        ac: exec_activate_image<br/>parse Mach-O
        nm: create new vm_map<br/>map TEXT, DATA,<br/>dyld, stack
        sm: task_swap map<br/>old map for new
        rc: update proc_ro<br/>csflags, platform

        ac --> nm
        nm --> sm
        sm --> rc
    }

    exec --> userspace: return to userspace<br/>at dyld entry point

    userspace --> exit_path: exit() or killed

    state exit_path {
        direction LR
        be: proc_exit<br/>close FDs, signals,<br/>reparent children
        me: task_terminate_internal<br/>destroy IPC space,<br/>terminate threads,<br/>deallocate vm_map
        rp: reap_child_locked<br/>free proc + proc_ro

        be --> me
        me --> rp
    }

    exit_path --> [*]: parent wait() collects
```

Notice that every lifecycle stage involves both sides: `fork` creates a
Mach task *and* a BSD proc, `exec` replaces the Mach address space while
updating BSD credentials, and `exit` tears down both in coordination.

---

## 14. Memory Pressure and Jetsam

When physical memory is scarce, two systems respond in parallel: the
Mach VM pageout scanner and the BSD memorystatus/jetsam thread.

```mermaid
flowchart TB
    subgraph "Detection"
        GRAB["vm_page_grab<br/>free_count < free_reserved<br/>faulting threads BLOCK"]
        WAKE["free_count < free_min<br/>wake vm_pageout_scan"]
        JETSAM_W["memorystatus thresholds<br/>wake memorystatus_thread"]
    end

    subgraph "vm_pageout_scan - Mach VM"
        direction TB
        INIT_T["Phase 1: init targets<br/>calculate anon/speculative<br/>reclaim thresholds"]
        SPEC["reclaim speculative<br/>pages - clean, unmapped"]
        CLEAN["evict clean pages<br/>file-backed, unmodified"]
        COMPRESS["compress dirty anon pages<br/>via vm_compressor_pager"]
        EXTERNAL["page out file-backed<br/>dirty pages to vnode_pager"]

        INIT_T --> SPEC --> CLEAN --> COMPRESS --> EXTERNAL
    end

    subgraph "memorystatus_thread - BSD"
        direction TB
        HEALTH["memorystatus_health_check<br/>check: free pages, vnodes,<br/>compressor space, zone VA"]
        DECIDE["memorystatus_pick_action"]
        WARN["send memory pressure<br/>notification to apps"]
        FREEZE["freeze background app<br/>compress + swap to disk"]
        SOFT["kill procs over<br/>soft memory limit"]
        JETSAM_K["jetsam: kill lowest<br/>priority proc in<br/>ascending band order"]

        HEALTH --> DECIDE
        DECIDE -->|healthy enough| WARN
        DECIDE -->|somewhat low| SOFT
        DECIDE -->|critical| JETSAM_K
        DECIDE -->|idle app| FREEZE
    end

    GRAB --> WAKE
    WAKE --> INIT_T
    JETSAM_W --> HEALTH

    JETSAM_K -->|frees task VM| GRAB
    COMPRESS -->|compressor full| JETSAM_W

    style JETSAM_K fill:#ffcdd2
    style FREEZE fill:#e1f5fe
```

The Mach side reclaims pages through compression and eviction.  The BSD
side (memorystatus/jetsam) makes policy decisions: warn apps, freeze
background processes, or kill the lowest-priority process when things get
critical.  These two systems feed back into each other — when the
compressor runs out of space, it wakes the jetsam thread.

---

## 15. File I/O and the VFS Layer

The VFS layer connects POSIX file operations to the virtual memory
system through the Unified Buffer Cache.

```mermaid
flowchart LR
    subgraph "VFS Layer"
        VNODE["vnode<br/>v_type: VREG<br/>v_mount: mount ptr<br/>v_op: vnode ops"]
        UBC["ubc_info<br/>ui_pager<br/>ui_control<br/>ui_size<br/>cs_blobs"]
        NC["namecache<br/>fast name-to-vnode"]
    end

    subgraph "BSD VM Bridge"
        VPAGER["vnode_pager<br/>memory_object_t<br/>bridges VFS to VM"]
    end

    subgraph "Mach VM"
        VMOBJ["vm_object<br/>pager = vnode_pager<br/>resident_page_count<br/>shadow chain"]
        VMPAGE["vm_page<br/>vmp_phys_page<br/>vmp_dirty<br/>vmp_busy"]
        PMAP_L["pmap<br/>HW page tables<br/>TLB entries"]
    end

    subgraph "File Read Path"
        READ["read() syscall"] --> VNOP["VNOP_READ"]
        VNOP --> CLUSTER["cluster_read<br/>UBC clustering"]
        CLUSTER --> PAGEIN["ubc_upl_map<br/>page-in via pager"]
    end

    VNODE -->|v_ubcinfo| UBC
    UBC -->|ui_pager| VPAGER
    VPAGER --> VMOBJ
    VMOBJ --> VMPAGE
    VMPAGE --> PMAP_L
    PAGEIN --> VPAGER

    style READ fill:#e1f5fe
```

The key insight is that file contents and virtual memory are *the same
pages*.  When you `read()` a file, the data flows through the vnode
pager into a `vm_object`, which holds `vm_page` structures backed by
physical memory.  When you `mmap()` the same file, you get a direct
mapping of those same pages.  The Unified Buffer Cache (UBC) ensures
there is only one copy.

### Credential caching on vnodes

Each vnode caches the last credential (`v_cred`) and the set of
authorized actions for that credential.  Subsequent accesses by the same
user skip the full kauth/MAC evaluation.  A generation counter detects
stale caches.

This matters because file access checks are extremely hot and the MAC
framework can invoke multiple policy modules per check.

---

## 16. Drivers: IOKit and DriverKit

`pexpert/` is the only hardware-specific layer in the kernel.  It
abstracts everything board-specific: UART, interrupt controller, device
tree, boot arguments.  The rest of the kernel (including arch-specific
code in `osfmk/arm64/`) calls into `pexpert` rather than touching
hardware registers directly.  This is what allows the same kernel binary
to boot on multiple SoCs (T8101, T6000, etc.) without compile-time board
selection.

Above `pexpert`, IOKit provides the driver model.  It is implemented in
a restricted subset of C++ rooted at `OSObject` (in `libkern`).  Every
driver follows the `IOService` lifecycle: `init` / `probe` / `start` /
`stop`.  `IOWorkLoop` + `IOCommandGate` is the event-loop pattern all
drivers use for synchronized access.

DriverKit drivers run in user space but inherit the same `IOService`
lifecycle.  The kernel communicates with them through MIG-generated IPC,
not function calls.  `iokit/DriverKit/` contains the user-side headers
that mirror the in-kernel IOKit API.  This is why `IKM_TYPE_KDATA_OOL`
(the legacy linear kmsg layout) still exists: it serves DriverKit replies
with a fixed 0x17c0-byte buffer.

---

## 17. Where to Go Next

After reading this guide, good next steps are:

- **`doc/mach_ipc/kmsg.md`** for the full story on message layouts and
  PAC signing.
- **`doc/allocators/read-only.md`** for the threat model behind
  read-only zones.
- **`doc/scheduler/sched_clutch_edge.md`** for the Edge extension that
  handles P/E core clusters on Apple Silicon.
- **`doc/vm/pageout_scan.md`** for the detailed eviction policy.
- **`doc/lifecycle/startup.md`** to walk through every startup phase
  with running commentary.

The source code itself is remarkably well-commented.  Start with the
header files listed in Section 3, follow the cross-references, and let
the code teach you the rest.
