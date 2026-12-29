# The recoverable root session (`RC ROOTTEST`)

This is how the Terminus demo turns an existing thread of a uid-0 system daemon
into a call context **without any thread port for that daemon**, runs calls in
its process (uid 0, its sandbox), and puts the thread back untouched — using
only the kernel read/write primitive and one exception port of the demo's own
process.

Verified on iPhone15,2 / iOS 27.2 (`24B119`): first against `watchdogd`
(pid 66, uid 0), 2026-12-27; then against **launchd (pid 1, uid 0)** on
2026-12-28/29 with the uid-0 file channel in
[root-file-access.md](root-file-access.md).

```
[rc] session: ready (guard held), original pc=0x24b213c68 sp=0x16b1cae90
[rc] roottest: watchdogd remote pid=66 uid=0
[rc] roottest: watchdogd buf=0x7a48c5db00
[rc] roottest: open(/private/var/root, O_RDONLY) -> fd=3
[rc] session: restored pc=0x24b213c68 flags=0x1
[rc] roottest done root=1 opened=1
[roottest] PASS (status 0)
```

Full log: [logs/roottest-rc33-log.txt](../logs/roottest-rc33-log.txt).

## Primer: RemoteCall

The Terminus demo's RemoteCall (upstream, by forcequit) already did this for
SpringBoard: set an exception port on a thread, reply to its fault with a
synthetic `thread_state64` (pc, sp, lr, x0..x29), and the thread executes your
function with your arguments. `thread_set_exception_ports` is an ordinary Mach
call on the thread port, so springboard's own task is easy — we own its thread
ports from the SpringBoard-injected context.

A daemon we have *no* port for is different: no thread port, so no
`thread_set_exception_ports`, and no fault to reply to. Both are made from
kernel memory.

## Overview

```mermaid
sequenceDiagram
    participant App as demo process
    participant K as kernel
    participant D as daemon thread (watchdogd)

    App->>K: 1. kernel R/W: put our exception action on D's thread_ro
    App->>K: 2. thread.mach_exc_info = (OS_REASON_GUARD, EXC_GUARD, guard code)
    App->>K: 3. set AST_MACH_EXCEPTION in thread.ast (+ cpu pending_ast)
    D->>K: next return to userspace → ast_taken → guard_ast → mach_port_guard_ast
    K->>App: exception message: EXC_GUARD + thread_state64 on exPort
    Note over D: blocked in exception_deliver until answered
    App->>D: reply pc=fn, x0..x7=args, lr=0x401
    D->>K: runs fn, returns to 0x401 → fault
    K->>App: exception message, x0 = return value
    App->>D: (repeat per call)
    App->>D: reply original saved state (session stop)
    D->>K: resumes where it was
```

## Step 1 — install exception actions on a foreign thread

`rc_install_actions()` (in the demo's `remotecall.m`) gets our action array
installed onto the target thread without any port for it, by making a syscall
thread of ours call the real `thread_set_exception_ports` while its kernel-side
`thread_ro` is swapped:

1. Create a suspended **dummy** thread (`pthread_create_suspended_np`) and
   resolve its `thread_t` from its Mach thread port (`ipc_port → kobject`).
   Its `thread_ro` (`thread + 0x410`) becomes the needle.
2. Create a second **syscall** thread, bootstrapped through its own exception
   port so that its saved state executes
   `thread_set_exception_ports(dummyPort, EXC_MASK, exPort, EXC_BEHAVIOR,
   ARM_THREAD_STATE64)` with `lr` set to an unmapped address.
3. Arm the dummy's `mutex_data` (`thread + 0x430`) with the installer thread's
   ctid (`kmax64`). The mutex now "looks owned" by a running thread, so the
   syscall thread's `lck_mtx_lock` inside `thread_set_exception_ports_internal`
   parks on the turnstile and spills `thread_ro` (x27) on its kernel stack.
4. Locate that spilled qword on the blocked thread's saved kernel stack and
   rewrite it from the dummy's `thread_ro` to the **target thread's**
   `thread_ro` with a single `kmax64`.
5. Release the mutex (write `RC_LOCK_RELEASE = 0x40000000` to the mutex data)
   and kick the waiter with one more `thread_set_exception_ports` on the dummy
   port. The syscall resumes holding the target's `thread_ro`, so the kernel
   itself installs our action array there: exception types
   `EXC_BAD_ACCESS (1)` and `EXC_GUARD (12)`, flavor `ARM_THREAD_STATE64`,
   behavior `EXCEPTION_STATE | MACH_EXCEPTION_CODES` (`0x80000002`), port =
   our `exPort`.
6. Verify: `targetTro + 0x30` holds the actions array the kernel just
   populated; entries 1 and 12 point at our port.

If the release cannot be verified, the installer latches `g_rcSessionUnsafe`
and refuses further installs: a fake-owned mutex left with a waiter can hang
the kernel (observed in earlier builds: the next installs deadlock and the
watchdog panics).

## Step 2 — raise an EXC_GUARD for the target thread

The daemon thread is asleep in the kernel: we cannot make it fault on demand.
But a thread takes care of *pending AST work* on its next return to userspace.
So we arm a mach-port guard exception on it (all by kernel write):

- `task->task_exc_guard` (`task + 0x614`): read; if `MP_DELIVER (0x10)` is not
  set, set it with an atomic-max qword store (`0x99` on these daemons already
  has MP_DELIVER | MP_FATAL | VM_*).
- fill the thread's `mach_exc_info` (`thread + 0x3b0`):
  - `os_reason = OS_REASON_GUARD (23)` and `exception_type = EXC_GUARD (12)`
    (written together as `(12 << 32) | 23` with `kmax64`)
  - `code = (GUARD_TYPE_MACH_PORT << 61) | (flavor << 32) | 0x4141`, with
    flavor `kGUARD_EXC_RCV_GUARDED_DESC = 0x00100000` — the "always non-fatal"
    guard class, above `MAX_OPTIONAL_kGUARD_EXC_CODE` (`1 << 19`)
  - `subcode = 0`
- set `AST_MACH_EXCEPTION (0x1000)` in the thread's ast word
  (`thread + 0x42c`, the high half of the qword at `0x428` — a `kmax64` OR
  that doesn't disturb the neighbouring field), and if the thread is currently
  on a CPU also propagate to `cpu_data.pending_ast` (`+0x4c`) the way
  `ast_propagate` does. (A userspace-spinning thread never reaches
  `ast_taken` without the CPU-side pending bit.)

On its next return to userspace the thread runs:
`ast_taken()` → `mach_exception_ast()` → `guard_ast()` → `mach_port_guard_ast()`.
In XNU's `mach_port_guard_ast`:

- `reason = EXC_GUARD_DECODE_GUARD_FLAVOR(code)` = `0x100000`, which is
  `> MAX_FATAL_kGUARD_EXC_CODE` (128), so this takes the "task settings" branch
  rather than the fatal path.
- `TASK_EXC_GUARD_MP_DELIVER` is set → `task_exception_notify(EXC_GUARD, ...)`
  → `exception_triage` → the thread's exception actions (the array we
  installed in step 1) → **our `exPort`**.
- `fatal = (MP_FATAL set) && (reason <= MAX_OPTIONAL)` → false, because
  `0x100000 > 1<<19`; so with `sync_exception_result == KERN_SUCCESS` no
  simulated crash / `task_violated_guard` is raised.

The thread is now blocked in `exception_deliver` waiting for our reply, and the
exception message carries a full `thread_state64` for it (pc, sp, lr,
x0..x29, flags).

## Step 3 — call functions in that context

`rc_session_call_core()` answers the pending exception with a **forged state**:

- `pc` = the function to call. libc and system-library symbols come from the
  dyld shared cache and have the same address in every process for the boot
  (in the log: `getpid`, `getuid`, `malloc`, `open`, `close`, `setjmp`).
- `x0..x7` = up to 8 arguments.
- `lr = RC_FAKE_LR (0x401)` — an unmapped address, so when the function
  returns (or the thread resumes there) it faults into our port again.
- Before replying, clear `TH_IN_MACH_EXCEPTION` (bit 15 of the `uint16_t`
  options at `thread + 0xc8`). Otherwise the reply's `thread_set_state_allowed`
  takes the cross-task branch, raises a fatal `GUARD_TYPE_THREAD_SET_STATE`
  guard and kills the target. The log's `tss: options ... -> ... want 0x22`
  round-trip is that clear (exact zero then max store to put the other option
  bits back).

Now the thread runs as the daemon with our arguments. The reply makes it
return to `0x401`, fault, and the next exception message carries the return
value in `x0`; we hold that exception (it becomes the pending one) and answer
it with the next call. One call = one reply, one fault, one message.

**Writing data into the target.** The reply state also overwrites `x19..x28`
(10 qwords). Calling `setjmp(env)` with those loaded writes x19..x28 at
`env+0x00` (`setjmp` stores them raw) — an 80-byte memory store from a single
call. That is how the path string was planted into `malloc`'d memory before
`open()`.

## Step 4 — restore

`rc_session_stop()` clears `TH_IN_MACH_EXCEPTION` one last time and replies the
thread's **original** saved state verbatim — `flags` included, because the
delivered flags carry the kernel-signing / user-diversifier bits that make the
real pc/lr round-trip correctly. The daemon resumes exactly where it was
(successful run: `restored pc=0x24b213c68 flags=0x1`), the exception port is
released and the session is over.

## Choosing a target

The first target was `watchdogd`: its thread[1] delivered the guard in the
first run. But watchdogd's sandbox refuses `posix_spawn` (`EPERM`, rc44), so
from rc60 on the target is **launchd (pid 1)** — unsandboxed, found with the
PID-hash lookup (`rc_proc_find_hash`, pid 1) rather than a name scan.

- Candidate daemons resolved from the kernproc list (`rc_proc_scan`):
  `watchdogd, runningboardd, notifyd, fseventsd, configd, powerd, launchd,
  backboardd, logd` (uid 0 except logd 272 and SpringBoard/backboardd 501).
- Threads come from the task's thread list (`task + 0x50` → `thread + 0x400`
  back-pointer), validated by the `thread_ro` back-pointer (`thread + 0x410`).
- **launchd thread facts (rc60–rc100):**
  - index 0 never delivers the guard;
  - index 1 reads `options = 0x1000002` at pick time (all others `0x2`) and
    is the one that most often times out; a boot usually succeeds on
    thread 2, 3 or 5;
  - order used since rc89: skip 0, then 2,3,4,5, and keep 1 last — so a boot
    with a live thread needs **one** install;
  - threads up to 6 in the list; `exc_guard = 0x59` on launchd (0x99 on the
    other daemons).
- **Skip threads whose `ast != 0`** (pending AST): the threads that died while
  the install ran had `ast == 0x40` at pick time. The guard is taken with
  `ast == 0x1000` or `0x80000`; a thread with `ast == 0x1000` and
  `active == 0` usually never takes it (15 s of waits → timeout).
- Wait up to 30 s with a per-second re-read of `thread->machine.cpuDatap` and a
  kick retry (`thread_set_exception_ports` on the thread) — rc70.
- If the thread dies during the install (`thread_ro` back-pointer reads 0),
  zero the exception-actions slot (+0x30) written into the freed `thread_ro`,
  so the zone's modified-after-free check cannot trip on the next allocation.
- Before the guard is armed the target's `ARM_MACHINE_THREAD_DISABLE_USER_JOP`
  flag (`thread + 0x100`, bit 0) is set with a max store. Platform tasks
  (SpringBoard) sign exception-reply state with a per-task JOP key; with this
  flag the kernel's state conversion accepts a raw reply state.
- **One install if possible.** A second install in the same boot is the most
  common trigger for both the ANE `Kernel data abort` and the watchdog hangs
  (rc88, rc89). `rc64` therefore restricted to one attempt; `rc76` relaxed it
  back to three because single-thread boots got stuck in guard timeouts; the
  rc89 ordering gets the best of both.

## Watchdog budgets

Holding a daemon's thread in the exception stops that daemon from checking in:

- `logd` — userspace watchdog panics after 180 s:
  `userspace watchdog timeout: no successful checkins from logd (0 induced crashes) in 180 seconds`.
  (rc29 held a logd thread while doing 5 slow per-byte calls and hit it.)
- `watchdogd` — kernel watchdog panics after ~90 s:
  `watchdog timeout: no checkins from watchdogd in 92 seconds`.

The whole session must finish inside that window. In the successful run the
session was up in <1 s and the calls took a few seconds.

## Failure modes seen on the way

- **host_statistics64 record-pointer clobber** (early recon panics): the
  48-byte cache record's data pointer read differently in the kernel's
  flavor-3 copyout than in our ACK. Fixed by guarding the pointer band
  (`0xffffffdc .. 0xfffffff0`), deferring ACK/POINTER logging until after the
  copyout, and re-reading the pointer right before the copyout.
- **`[threads]` / `[threads_ro]: element modified after free`** — a thread that
  exits during the install leaves our exception-actions pointer in its freed
  `thread_ro` (or the guard fields in a freed `thread` element); the zone's
  zero-check panics on the next allocation. Avoided by skipping `ast != 0`
  threads, re-validating the thread/tro pair before the guard, and zeroing the
  actions slot when the tro was freed.
- **Stalled KBULK (ANE) transport** — a `write64_max` / `kreadbuf` that never
  completes leaves threads queued behind the driver workloop and watchdogd
  panics ~90 s later. Seen in rc30/rc31.
- **Holding logd past its watchdog budget** (rc29) — see above.
- **The demo's own `img[0x120]` stack overflow (rc79+ → rc87).** The blit
  image was declared `uint8_t img[0x120]` but `memcpy(img + 0x120, wtest,
  …)` and a `0x140` blit both wrote/read 32 bytes past it. Every run died with
  launchd `initproc exited -- exit reason namespace 2 subcode 0xa` (SIGBUS)
  right after the session's first call — the kernel backtrace ends
  `lr: 0x401` on the hijacked thread. Fixed by `img[0x140]` (rc87); the
  sessions that had no `img` (rc84, rc85) ran fine, which localised it.
- **SIGTRAP after a held session** (`subcode 0x5`, rc65/66): a session kept
  held 1.5 s after a spawn kills launchd; restore immediately after the last
  call (rc67).
- **Watchdog hangs during the second install** (`watchdog timeout: no checkins
  from watchdogd in 93/94 s`, panicked task `kernel_task`; or `userspace
  watchdog timeout: no successful checkins from logd in 180 s`, panicked task
  `watchdogd`), rc88 ×2 and rc89 ×1: the kernel-stack frame walk of the
  second install freezes inside the KBULK/ANE store path (last log line is an
  un-ACKed `write64_max issued`). Mitigation: rc89 thread order.
- **Reading the thread options word is not diagnostic.** `options 0x8000` /
  `want=0` vs `0x100008002` / `want=0x2` at `tss:` split dying from surviving
  runs until rc84: a session with `want=0` on its first call survived and
  restored. `0x8000` is just `TH_IN_MACH_EXCEPTION` set at delivery; the
  `0x1…` high word is our own previous kmax write. rc80 (narrow exact clear)
  and rc82 (pick-time filter) were reverted in rc83.
- **Spawn of the app's own binary dies with SIGABRT** (rc89–rc93): launchd
  can spawn system binaries (`/bin/ps` ran, 189 bytes of output) and `access`
  the app executable, `posix_spawn(self)` returns 0, but the child dies with
  wait status `0x0006` and produces no dyld output even with
  `DYLD_PRINT_LIBRARIES=1`. `/usr/lib/dyld …` is `ENOEXEC`, and there is no
  `launchctl`/`/Library/LaunchDaemons` on 27.2 to bootstrap a real job. See
  [root-file-access.md](root-file-access.md) §4.

## Where the code is

In the Terminus demo's `remotecall.m`: `rc_proc_scan`, `rc_tro_of`,
`rc_install_actions`, `rc_inject_guard`, `rc_target_disable_user_jop`,
`rc_target_clear_in_mach_exception`, `rc_session_start`, `rc_session_call`,
`rc_session_call_data`, `rc_session_stop`, and the probe program in
`frankiesl0p_rc_roottest` (rc87–rc100: `wtest` open, posix_spawn probes, the
`/private/var/root` proof write, the Documents bridge, the copy/dirent calls).
`src/main.m` carries the `rcroot` helper mode and the `rc_ctor_marker`
constructor for the exec experiments. Submitted upstream in
[Revealer-team/Terminus#37](https://github.com/Revealer-team/Terminus/pull/37).
