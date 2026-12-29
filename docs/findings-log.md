# Findings log — rc33 → rc100

Chronological record of what was tried on **iPhone 14 Pro (`iPhone15,2`), iOS
27.2 `24B119`** and what each run proved or disproved. Build numbers are the
demo's `rcNN` iteration (all on top of Terminus + the iPhone15,2 / 24B119
profile in [profile/](../profile/)). The device was rebooted between runs unless
noted ("same boot").

## Milestones

| build | what | evidence |
| --- | --- | --- |
| rc33 | first ROOTTEST PASS on **watchdogd** (pid 66, uid 0): `open(/private/var/root) -> fd=3` | [logs/roottest-rc33-log.txt](../logs/roottest-rc33-log.txt) |
| rc44 | `posix_spawn` from watchdogd's session → `EPERM` (its sandbox); from **launchd (pid 1)** → `0` | log |
| rc60 | launchd session: remote pid=1 uid=0, `open(/private/var/root) -> fd=25`, three daemon spawns → 0 | log |
| rc67–70 | session survives the spawn and the probes: drop the 1.5 s hold after spawn, 30×1 s guard wait with per-second CPU kick retry | log |
| rc87 | **launchd can create files in `/private/var/tmp`** (`open(wtest, O_CREAT) -> 24`); fixed a stack overflow in `img`; spawn self → 0 but no output | log |
| rc89 | `access(exe, X_OK) -> 0`; file actions work; `posix_spawn(self) -> 0`; child log 0 bytes | log |
| rc91 | control: `posix_spawn("/bin/ps")` → child ran, log 189 bytes | log |
| rc92 | self-spawn wait status **0x0006 = SIGABRT**, no dyld output | log |
| rc93 | **uid-0 write proof**: `/private/var/root/terminus-root-proof.txt` (21 B) via open/write/close, verified by access/reopen/lseek | log |
| rc95 | **read-back channel**: launchd writes `Documents/terminus_root_dump.txt`; app reads it (`root\n`) | log |
| rc96–99 | **root read**: copy proof file + `__getdirentries64(/private/var/root)` into the app container; chown/chmod make them readable; names parsed | [logs/roottest-rc99-*](../logs/) |

## Per-build record

### rc33 — the original session
- Target: **watchdogd** (pid 66, uid 0). 3 threads. Session up on thread[1].
- `open("/private/var/root", O_RDONLY) -> fd=3`, restored clean.
- Watchdog budget: watchdogd → kernel watchdog after ~90 s; logd → userspace
  watchdog after 180 s.

### rc34–rc59 — reliability of the install path
- The exception-action install (steps in [root.md](root.md)) goes through the
  KBULK/ANE transport (150–500 windows per boot). The recurring failure is an
  **ANE `Kernel data abort` in `AppleH11ANEInterface` `populateBufferBinds`**
  (pc `…f91c`, the `stur xzr, [x29, #-0x80]` store, `far` = `tro+0x30` or
  `cred+0x18`), panicking task `aned`. It is a per-boot lottery (~1 in 2 at
  the worst) and is **not** hardware: healthy boots do 500 windows on the same
  device, and the fault address is always a field the exploit just wrote.
  Mitigation: keep the run to one install when possible (a second install is
  the most common trigger).
- Read-only-zone writes (proc_ro/cred/thread_ro) fault by design (PPL,
  `zone_require_ro`); fake cred objects panic. That route is closed.

### rc60–rc72 — launchd as the target
- rc60: launchd found via the PID-hash lookup (`rc_proc_find_hash`), 5–6
  threads. Session on thread[1] delivered the guard; uid 0, `open` fine,
  `posix_spawn` of three system daemons → 0.
- rc61–62: `argv[1]=="rcroot"` helper mode in `main()`; `posix_spawn(self)` →
  0, but no `/private/var/root/terminus_root_helper.log`, no ctor marker.
- rc63: two installs in one run → ANE fault (the second) → single-install rule
  (rc64) → guard timeout.
- rc65: skip launchd `thread[0]` (never delivered the guard in 5 runs).
- rc65/66: launchd `SIGTRAP` (`initproc exited -- exit reason namespace 2
  subcode 0x5`) whenever the session stayed held 1.5 s after a spawn → fixed
  by restoring the thread immediately after the last call (rc67).
- rc69–70: guard delivery is asynchronous; when the target thread is idle on a
  CPU (`ast=0x1000`, `active=0`, `kicked=0`) the AST is never taken. A 30 s
  wait with a per-second `thread_set_exception_ports` kick was added (rc70).
- rc71–72: `posix_spawn_file_actions_addopen` into the app container's
  `Documents/LOGS TERMINUS` path → `ENOENT`; file actions dropped.

### rc75–rc83 — the wrong turn that taught two lessons
- rc75: `__attribute__((constructor))` marker (`rc_ctor_marker` writes
  `/private/var/tmp/terminus_root_ctor.log`). Never seen — consistent with
  exec never reaching dyld for the app binary.
- rc79: added the `/private/var/tmp/terminus_wtest` open probe **and** a
  stack bug: `uint8_t img[0x120]` while `memcpy(img+0x120, …)` and a 0x140
  blit both went 32 bytes past the end.
- rc79–rc83: every run died with launchd `initproc exited -- exit reason
  namespace 2 subcode 0xa` (SIGBUS) right after the session's first call.
  Two theories were chased and **disproved** (see "Red herrings").
- rc84–rc85: the session without the `img` build did two plain malloc calls
  and two data-blit chunks fine → the death was tied to the image-building
  code path. rc86 restored the flow and died again; rc87 grew `img` to `0x140`
  and **passed** (4 blit chunks completed). That was the actual bug: our own
  32-byte stack overflow in the demo app, present only in rc79+.

### rc87–rc99 — the file channel (details in root-file-access.md)
| build | change | result |
| --- | --- | --- |
| rc87 | `img[0x140]`; `wtest` open probe | PASS; `open(wtest) -> 24` |
| rc88 | spawn with file actions → `/private/var/tmp/trm_child.log`; `waitpid`; probes | 2 boots froze in the **second install's** kernel-stack walk (watchdog panics) → reorder threads (rc89) |
| rc89 | try threads other than `[1]` first | PASS on thread[2] attempt 1; `access(exe, X_OK) -> 0`; spawn self → 0; child log exists size 0; `waitpid(-1) -> 671` |
| rc90 | `/bin/ls` control | `posix_spawn -> 2` (ENOENT: not on 27.2) |
| rc91 | `access()` probe of 14 paths + spawn first existing | only `/bin/ps`, `/sbin/launchd`, `/usr/libexec/logd_helper`, `/usr/libexec/watchdogd` exist; `/bin/ps` child wrote **189 bytes** |
| rc92 | self-spawn + `DYLD_PRINT_LIBRARIES=1` + status memcmp oracle | **SIGABRT (0x0006)**, 0 bytes written |
| rc93 | `posix_spawn("/usr/lib/dyld", exe, "rcroot", log)`; direct `/private/var/root` proof write | dyld `8` ENOEXEC; **proof write PASS** (21 B) |
| rc94 | launchctl plist bootstrap plan | `/bin/launchctl`, `/usr/libexec/launchctl`, `/usr/local/bin/launchctl`, `/Library/LaunchDaemons` all `-1` |
| rc95 | launchd writes `<Documents>/terminus_root_dump.txt` | `open -> 25`, `write 5`; **app reads it** (`root\n`) |
| rc96 | copy proof + `getdirentries64(/private/var/root)` into Documents | copied, but names truncated to `root-pro`/`root-dir` by a 95-byte path cap; app couldn't read root-owned files (Files greyed them out) |
| rc97 | short names | `rd.bin` created; `rp.txt` path slot overlapped → `open -1`; root-owned files still unreadable by the app |
| rc98 | 0x100 path slots + `chown(501,501)` + `chmod(0644)` | **`rp.txt` readable: `terminus uid-0 write` (21 B)** |
| rc99 | move scratch buffer off the path slots (getdirentries64 had clobbered the rd.bin path) | **`rd.bin` 312 B readable**; `/private/var/root` listing with `terminus-root-proof.txt` (ino 52073854); dirent parser layout wrong (printed empty) |
| rc100 | fix the dirent parser; add `/private/etc/master.passwd` copy | built, awaiting run |

## Failure catalogue (with signatures)

| signature | where | cause / fix |
| --- | --- | --- |
| `Kernel data abort` pc `…f91c` in `populateBufferBinds`, task `aned`, `far` = `tro+0x30` | install (any attempt, 2nd more likely) | ANE driver residue from KBULK; per-boot lottery; run one install |
| `initproc exited -- namespace 2 subcode 0xa` (SIGBUS), panicked task pid 1 launchd, backtrace ends `lr 0x401` | after the session's first call (rc79–rc83) | **our** `img[0x120]` stack overflow; fixed rc87 |
| `initproc exited -- namespace 2 subcode 0x5` (SIGTRAP) | session held after a spawn (rc65/66) | restore immediately after the last call (rc67) |
| `watchdog timeout: no checkins from watchdogd in 93/94 s`, panicked task `kernel_task` | second install's kernel-stack walk (rc88 ×2, rc89 ×1) | freeze in the KBULK/ANE walk; avoid the second install (thread order rc89) |
| `userspace watchdog timeout: no successful checkins from logd in 180 s`, panicked task `watchdogd` | same freeze, other boot (rc88 run 2) | as above |
| guard timeout: `guard: ast=0x1000 … active=0 pend=0 kicked=0`, 15× `(ipc/rcv) timed out` | thread not scheduled | skipped thread[1] last (rc89); kick retry (rc70) |
| `tss: options 0x8000 … want=0 ok=1` **or** `0x100008002 … want=0x2` | every call | **not** a predictor (see red herrings) |

## Red herrings (do not re-chase)

- **The thread options word at `thread+0xc8`.** Dying sessions printed
  `options 0x8000` / `want=0`; surviving ones `0x100008002` / `want=0x2`. rc84
  disproved it: a session with `want=0` on its first call survived two calls
  and restored. `0x8000` is just `TH_IN_MACH_EXCEPTION` set by the kernel on
  delivery; the high word (`0x1…`) is our own previous kmax write
  (`0x100000000`), not a state that predicts anything. rc80's narrow exact
  clear and rc82's pick-time filter were both reverted in rc83.
- **`/bin/ls` as a control.** Not present on 27.2 (`posix_spawn -> 2`).
- **"The phone is tired".** The failure streaks (hangs, ANE faults) were never
  hardware: two of the three dies were traced to bugs in the demo (the stack
  overflow; the path truncation/overlap). The ANE faults remain a per-boot
  lottery, but healthy runs do 500 KBULK windows on the same device.
- **App-sandbox refusal of `/private/var/tmp`.** The app cannot read it, but
  launchd can create files there (rc87) — the sandbox was never the blocker.
- **`access()` of an app-Documents subfolder returning -1 (rc72).** Directly in
  `Documents` works (rc95/rc98); don't put bridge files in a subfolder.

## Session facts worth remembering

- **launchd threads**: index 0 never delivers the guard; thread 1 reads
  `opt=0x1000002` at pick time (all others `0x2`) and times out far more often
  than the rest. `rc89` order: skip 0, try 2,3,4,5 then 1.
- Guard delivered with `ast=0` or `0x80000` usually returns within seconds;
  `ast=0x1000` with `active=0` usually times out.
- A remote call is: `rc_target_clear_in_mach_exception` (prints `tss:`) →
  `rc_reply` with `pc=fn`, `lr=0x401` → the thread faults at 0x401 → the
  exception message's `x0` is the return value. `rc_session_call_data` also
  sets `x19..x28` for the 80-byte `setjmp` blit.
- `rc_read_safe` refuses user VAs (`rc_kptr_ok`): the demo cannot read launchd
  memory. Data comes back through `Documents` or as an `x0` value.
- launchd's `umask` makes files it creates in the app container root-owned and
  unreadable to the app (Files greys them out) until `chown 501` + `chmod 0644`.
- `memcmp` against a blitted guess is a usable 1-bit-per-call oracle for a
  memory word (used for the wait status: 0x0006 = SIGABRT).
- The 0x400 blit image is 13 chunks of 80 bytes; each is a full call.
- `__getdirentries64` writes up to `bufsize` bytes into the buffer and updates
  `*basep` — keep both away from any path strings you still need.

## Public context (2026-12)

- Terminus (The Revealer Project, published 2026-12-25) is the ANE HWX
  `PlanarMap` property `0x581` kernel read/write plus an LZFSE `bvxn`
  truncated-stream KASLR disclosure; fixed in iOS 27.3 beta 1 (`24C5037i`), no
  CVE claimed by the authors. Not a jailbreak: SPTM/dyld stay in force; on
  A14+ there is no SPTM bypass. Device table is small (no iPhone15,2; our PR
  #37 adds the profiles, closed unmerged).
- `hotd0g` (lostfnm, 0-day on 27.3 RC) gives a sandbox escape to
  `/private/var/mobile/{Containers,Media,Library}` from a sandboxed app; it
  does **not** reach `/private/var/root` or `/private/var/tmp`, and it was not
  needed: the Documents bridge (§2 of root-file-access.md) supersedes it for
  this work. `worse_query` is the older sandbox escape closed in 27.3 as
  CVE-2026-132413.
