# XNU Codebase Guide

A reading order, dependency map, and catalogue of non-obvious design decisions
for the XNU kernel source (xnu-12377.1.9).

Existing documentation in `doc/` covers individual subsystems well.
This guide connects the dots between them.

---

## Reading Order

Start from the outside in, then follow the boot path.

### Phase 1 -- Orientation

1. **`osfmk/kern/startup.h`** -- Read the `startup_subsystem_id_t` enum.
   This is the kernel's initialization spine; every subsystem you will encounter
   is listed here in the order it comes to life.

2. **`doc/lifecycle/startup.md`** -- Companion prose for each startup phase.
   Explains what services become available at each stage and how ranks order
   initializers within a phase.

3. **`bsd/sys/proc_ro.h`** -- The `proc_ro` struct is the Rosetta Stone
   between Mach and BSD.  It holds the read-only fields that both `task_t`
   and `proc_t` point to and is the canonical place to see what belongs to
   each side.

### Phase 2 -- Mach layer (osfmk/)

4. **`osfmk/kern/task.h`** -- The task struct.  Note `map` (address space),
   `bsd_info_ro` (BSD linkage), and `itk_*` ports (IPC identity).

5. **`osfmk/kern/zalloc.h`** then **`doc/allocators/api-basics.md`** --
   Every kernel data structure is allocated from a zone.  Understand zone
   creation flags (`ZC_CACHING`, `ZC_READONLY`, `ZC_PERCPU`) before diving
   into any subsystem that allocates objects.

6. **`osfmk/ipc/ipc_port.h`** then **`doc/mach_ipc/kmsg.md`** -- Ports are
   XNU's capability tokens.  The kmsg doc explains the four in-memory
   message layouts and the security rationale for separating kernel
   pointers from user-controlled data.

7. **`osfmk/vm/vm_map.h`** then **`osfmk/vm/vm_object.c`** (first 200
   lines) -- The VM object/shadow chain is the core abstraction for
   copy-on-write.  Read `doc/vm/pageout_scan.md` for the eviction policy.

8. **`osfmk/kern/sched_prim.h`** then **`doc/scheduler/sched_clutch_edge.md`** --
   The three-level clutch scheduler (root bucket / thread group / thread)
   replaces the flat Mach priority queue.

### Phase 3 -- BSD layer (bsd/)

9. **`bsd/kern/bsd_init.c`** (`bsd_init()`) -- This is the only function
   the Mach side calls to start BSD.  Trace its `set_bsdtask_info()` call
   to see how the kernel process is stitched to `kernel_task`.

10. **`bsd/kern/syscalls.master`** -- The syscall table source.
    `makesyscalls.sh` generates `init_sysent.c`, `syscall.h`, and
    `sysproto.h` from it.  Mach traps are separate
    (`osfmk/mach/mach_traps.h`).

11. **`bsd/sys/proc_internal.h`** -- The `proc` struct.  Note the
    per-process locks (`p_mlock`, `p_ucred_mlock`, `p_slock`) and their
    documented ordering (TTYL > LL > PGL).

12. **`bsd/sys/vnode_internal.h`** -- VFS vnode.  Pay attention to the
    dual reference counts (`v_usecount` vs `v_iocount`) and the credential
    cache (`v_cred`, `v_authorized_actions`).

### Phase 4 -- Supporting subsystems

13. **`security/mac_framework.h`** -- MAC policy hooks.  Every security
    decision point in the kernel has a `mac_*_check_*` callout.

14. **`pexpert/pexpert/pexpert.h`** -- The platform expert abstracts
    board-specific hardware (UART, interrupt controller, device tree).

15. **`libkern/libkern/c++/OSObject.h`** -- Root of the I/O Kit class
    hierarchy.  Understand `OSMetaClass` RTTI and `OSDeclare*/OSDefine*`
    macros before reading any driver code.

16. **`iokit/IOKit/IOService.h`** -- Driver lifecycle: `init` / `probe` /
    `start` / `stop`.  `IOWorkLoop` + `IOCommandGate` is the event-loop
    pattern all drivers use for synchronized access.

---

## Dependency Map

Arrows mean "depends on / calls into."
Items at the same indent level are peers with no ordering requirement.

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

### Per-subsystem conf/ files

Each top-level directory has a `conf/files` listing its compilation units
and a `conf/Makefile.{arch}` selecting architecture-specific sources.
The build iterates these per `(ARCH_CONFIG, KERNEL_CONFIG, MACHINE_CONFIG)`
triple.

### MIG plumbing

`.defs` files (85 total, mostly under `osfmk/mach/`) declare the RPC
surface.  MIG generates:

- **Server stubs** (kernel-side dispatch by message ID)
- **User stubs** (user-space wrapper in libsyscall)
- **Header pairs** for both sides

The subsystem number in each `.defs` file (e.g., `mach_port 3200`) is the
base message ID.  `ipc_kobject.c` dispatches incoming messages to the
correct MIG-generated server routine.

### Syscall paths (two separate tables)

| Path | Definition | Dispatch table | Trap mechanism |
|------|-----------|----------------|----------------|
| BSD syscalls | `bsd/kern/syscalls.master` | `sysent[]` in generated `init_sysent.c` | `syscall` instruction, number in register |
| Mach traps | `osfmk/mach/mach_traps.h` | `mach_trap_table[]` | negative syscall numbers |

---

## Non-Obvious Design Decisions

### 1. The task/proc duality is intentional, not historical debt

Mach `task_t` owns the address space, IPC port namespace, and threads.
BSD `proc_t` owns the process hierarchy, signals, file descriptors, and
credentials.  They are linked through `proc_ro` -- a read-only zone
allocation that holds pointers in both directions (`pr_proc`, `pr_task`).

**Why it matters:** Not every Mach task has a BSD proc (kernel worker
tasks do not).  The kernel deliberately checks `task_has_proc()` before
touching BSD state.  `set_bsdtask_info()` panics if you try to associate
a proc with the wrong task -- this is an integrity check, not a setter.

### 2. Read-only allocations are a security boundary, not an optimization

`ZC_READONLY` zones store allocations in pages that are mapped read-only
to the kernel itself.  Writes go through `zalloc_ro_mut()`, which
temporarily remaps the page.  This exists because modern attackers favour
data-only attacks over control-flow hijacking (PAC makes the latter hard).

**Where it is used:** `proc_ro`, credentials (`ucred`), MAC labels --
anything an attacker would target to escalate privilege.
See `doc/allocators/read-only.md`.

### 3. IPC kmsg layouts split kernel pointers from user data by design

Message descriptors (which contain kernel port pointers in flight) are
stored separately from the message body (which contains user-controlled
bytes).  Four layout variants (`IKM_TYPE_ALL_INLINED`, `UDATA_OOL`,
`KDATA_OOL`, `ALL_OOL`) trade inline space for this separation.

**Why:** Mach messages have been the primary kernel exploitation vector
for a decade.  Mixing pointers and attacker-controlled data in the same
allocation gave attackers adjacent-overwrite primitives.  The split makes
heap shaping attacks significantly harder.

Descriptors are also PAC-signed while messages are in flight
(`__ipc_desc_sign`), and the header/trailer carry a gPAC signature
diversified by the kmsg address.

### 4. The startup system replaces explicit init-call ordering

Rather than a hand-maintained sequence of `foo_init()` calls, subsystems
register themselves with `STARTUP()` macros.  The linker collects these
into `__startup_data` / `__startup_func` sections, and `kernel_startup_bootstrap()`
runs them in `(subsystem, rank)` order.

**After lockdown**, the startup sections are unmapped entirely and
`SECURITY_READ_ONLY_LATE` data becomes read-only.  This shrinks the
attack surface by removing code and making configuration immutable after
boot.

### 5. The zone allocator exists for security, not just performance

Zones enforce type segregation: a `proc` and an `ipc_port` can never
share a page.  `zone_require()` validates at runtime that a pointer
actually came from the expected zone, catching use-after-free / type
confusion.

The typed allocator (`kalloc_type`) goes further: it uses compiler-derived
type signatures to route allocations so that pointer-containing types
never share pages with data-only types.  This defeats a class of
exploitation that overlaps a freed pointer-type object with attacker-
controlled data bytes.

### 6. The clutch scheduler groups threads instead of sorting them

Traditional Mach scheduled individual threads by decayed priority.
The clutch scheduler introduces a three-level hierarchy:

- **Root buckets** (QoS class, e.g. UI / Default / Background) --
  selected by Earliest Deadline First with a "warp" mechanism for
  latency-sensitive bursts.
- **Clutch buckets** (per thread group within a QoS) -- selected by
  interactivity score (block-time / CPU-time ratio).
- **Threads** -- within a clutch bucket, classic priority decay.

**Why grouping matters:** Thread-level scheduling cannot distinguish
between a UI thread and a background daemon at the same numeric priority.
Thread groups let the scheduler prefer the app the user is interacting
with, even when a background sync job has inflated its priority.

### 7. Turnstiles replaced wait queues for priority inheritance

Wait queues have no notion of who is holding a resource.  Turnstiles
track the current owner, enabling the kernel to boost the owner's
priority to the level of the highest-priority waiter (priority
inheritance).  This prevents priority inversion across IPC, mutexes,
and reader-writer locks.

Turnstiles are also used for IPC port sends: if a send blocks because
the queue is full, the sender's priority propagates to the receiver
through `ipc_importance`.

### 8. SMR replaces RCU for lock-free reads

Safe Memory Reclamation (`osfmk/kern/smr.h`) lets readers traverse
data structures without acquiring any lock.  Writers defer freeing
until all readers that could have observed the old pointer have left
their critical sections.

**Where it is used:** IPC space table lookups (`ipc_entry_lookup`),
process credential access (`p_ucred`), and other hot read paths.

Unlike Linux RCU, SMR does not use per-CPU callback lists.  It instead
batches deferred frees through generation counters, which avoids the
thundering-herd problem RCU has on CPU-hotplug.

### 9. Credentials are cached on vnodes to skip repeated authorization

Each vnode caches the last credential (`v_cred`) and the set of
authorized actions for that credential.  Subsequent accesses by the
same user skip the full kauth/MAC evaluation.  A generation counter
detects stale caches.

This matters because file access checks are extremely hot and the MAC
framework can invoke multiple policy modules per check.

### 10. The BSD funnel is gone; lock ordering is now per-subsystem

XNU historically serialized all BSD code through a single "kernel funnel"
lock.  This was removed in favour of fine-grained per-object locks:

- `p_mlock` (process state)
- `p_ucred_mlock` (credentials)
- `p_slock` (spin, for timers)
- Per-subsystem locks (VFS, networking, IPC)

Lock ordering is documented inline (e.g. `TTYL > LL > PGL` in
`proc_internal.h`).  Lock groups (`lck_grp_t`) provide per-subsystem
statistics for debugging contention.

### 11. Pinned IPC entries defend against confused-deputy attacks

Task and thread control ports are "pinned" in their owning IPC space:
the send right cannot be deallocated while the task/thread is alive.
This prevents an attacker from freeing and recycling a task port name
to confuse code that assumes `mach_task_self()` always refers to the
current task.

The enforcement level depends on process hardening:
hardened processes get a process-kill; others get `KERN_INVALID_CAPABILITY`
and a guard exception.

### 12. The platform expert is the only hardware-specific layer

`pexpert/` abstracts everything board-specific: UART, interrupt
controller, device tree, boot arguments.  The rest of the kernel
(including arch-specific code in `osfmk/arm64/`) calls into pexpert
rather than touching hardware registers directly.  This is what
allows the same kernel binary to boot on multiple SoCs (T8101, T6000,
etc.) without compile-time board selection.

### 13. DriverKit and IOKit share IOService but not an address space

DriverKit drivers run in user space but inherit the same `IOService`
lifecycle (`init` / `probe` / `start` / `stop`).  The kernel
communicates with them through MIG-generated IPC, not function calls.
`iokit/DriverKit/` contains the user-side headers that mirror the
in-kernel IOKit API.  This is why `IKM_TYPE_KDATA_OOL` (the legacy
linear kmsg layout) still exists: it serves DriverKit replies with
a fixed 0x17c0-byte buffer.
