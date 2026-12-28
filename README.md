# Terminus on iPhone15,2 — iOS 27.2 (24B119)

Notes and derived artifacts for two pieces of work on **iPhone 14 Pro
(`iPhone15,2`) / iOS 27.2 build `24B119`**:

1. **The Terminus target profile** — how the 24B119 profile was derived from
   the restore kernelcache and what it contains (kernel addresses, ANE plane
   geometry, template hashes, capability mask).
2. **The recoverable root session (`RC ROOTTEST`)** — how a thread inside a
   uid-0 system daemon is turned into a call context with Terminus's kernel
   read/write and a synchronously handled `EXC_GUARD`, and then restored.

This repository is documentation only. Terminus itself (the ANE exploit, the
KRW primitive, the KASLR resolver and the RemoteCall demo) lives at
[Revealer-team/Terminus](https://github.com/Revealer-team/Terminus); the
profile and RemoteCall/ROOTTEST changes are submitted in
[Revealer-team/Terminus#37](https://github.com/Revealer-team/Terminus/pull/37).

| | |
| --- | --- |
| Device | iPhone 14 Pro (`iPhone15,2`), A16 |
| OS | iOS 27.2, build `24B119` |
| Kernel | `xnu-13432.42.3~28`, UUID `BF54DCA7-2727-3158-BA26-0AADDD2788DE` |
| Kernelcache | `kernelcache.release.iphone15` from the iPhone15,2 27.2 restore IPSW |
| Profile | runtime-validated on device, 2026-12-27 |
| ROOTTEST | PASS on device, 2026-12-27 (watchdogd, uid 0) |

## Contents

| File | What it covers |
| --- | --- |
| [docs/profile.md](docs/profile.md) | the 24B119 target profile — kernelcache hashes, derivation, every address, ANE geometry, template hashes, capability mask, on-device proof |
| [docs/root.md](docs/root.md) | the recoverable root session — exception-action install from kernel memory, EXC_GUARD AST injection, the call/reply loop, restore, target selection, failure modes |
| [docs/offsets-24b119.md](docs/offsets-24b119.md) | the 24B119 RemoteCall offsets used by the session, with the disassembly evidence for each field |
| [profile/](profile/) | the machine-readable profiles (`iphone15,2-24b119.json`, plus the `24b156` sibling) |
| [logs/](logs/) | the rc33 ROOTTEST run: full RC log, result file, and the KASLR/KRW startup excerpt |

## The result in one screen

From [logs/roottest-rc33-log.txt](logs/roottest-rc33-log.txt) (iPhone15,2,
iOS 27.2 / 24B119, 2026-12-27):

```
[rc] roottest: candidate watchdogd      proc=0xffffffdf016f00e0 pid=66 task=0xffffffdf016f0848 threads=3
[rc] roottest: try thread[1]=0xffffffe0cee40380 tro=0xffffffdcea011bb0 ast=0 (attempt 1)
[rc] guard: task exc_guard=0x99 q=0x9900000000
[rc] guard: ast=0x1000 r=0 cpu=0 active=0 pend=0 kicked=0 code=0x2010000000004141
[rc] exception type=12 code=0x2010000000004141,0 pc=0x24b213c68 lr=0x1bdc3f8f8 sp=0x16b1cae90 x0=0x31 flags=0x1
[rc] session: ready (guard held), original pc=0x24b213c68 sp=0x16b1cae90
[rc] roottest: watchdogd remote pid=66 uid=0
[rc] roottest: watchdogd buf=0x7a48c5db00
[rc] roottest: open(/private/var/root, O_RDONLY) -> fd=3
[rc] session: restored pc=0x24b213c68 flags=0x1
[rc] roottest done root=1 opened=1
[roottest] PASS (status 0)
```

With the kernel read/write primitive, the demo starts an exception-guard
session on a thread of a uid-0 system daemon, runs ordinary libc calls in that
process's context (its uid, its sandbox), and ends the session by answering
the thread's pending exception with its original register state. The thread
resumes where it was; no reboot needed.

What it is not: persistence. Nothing is written to disk, code signing and the
sealed system volume are untouched, and a reboot removes everything. The
session is bound by the daemon's sandbox and by the userspace watchdog — a
daemon whose thread is held too long stops checking in and the kernel panics
(≈180 s for `logd`, ≈90 s for `watchdogd`).

## Credit and licence

Terminus — the ANE exploit, the KRW primitive, the KASLR resolver and the
original RemoteCall demo — is by 0xjohnny, @ecc521, forcequit and htrowii; see
the upstream readme and credits. The iPhone15,2 / 24B119 profile and the
ROOTTEST session work are by
[WizSoloMaster](https://github.com/WizSoloMaster). This repository is
GPL-3.0, the same as Terminus — see [LICENSE](LICENSE).
