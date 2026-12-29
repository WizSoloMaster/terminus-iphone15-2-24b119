# Terminus on iPhone15,2 — iOS 27.2 (24B119)

Notes and derived artifacts for work on **iPhone 14 Pro (`iPhone15,2`) / iOS 27.2
build `24B119`**:

1. **The Terminus target profile** — how the 24B119 profile was derived from
   the restore kernelcache and what it contains (kernel addresses, ANE plane
   geometry, template hashes, capability mask).
2. **The recoverable root session (`RC ROOTTEST`)** — how a thread inside a
   uid-0 system daemon is turned into a call context with Terminus's kernel
   read/write and a synchronously handled `EXC_GUARD`, and then restored.
3. **The uid-0 file channel (rc87–rc100)** — from that session: proof of a
   uid-0 write into `/private/var/root`, a read-back channel through the demo's
   own `Documents` directory, a root read of `/private/var/root` (directory
   listing + file contents) — and the limits (exec of the app's own binary is
   refused; no `launchctl`).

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
| ROOTTEST | PASS on device, 2026-12-27 (watchdogd, uid 0); launchd session + root file access PASS 2026-12-28/29 (rc99) |

## Contents

| File | What it covers |
| --- | --- |
| [docs/profile.md](docs/profile.md) | the 24B119 target profile — kernelcache hashes, derivation, every address, ANE geometry, template hashes, capability mask, on-device proof |
| [docs/root.md](docs/root.md) | the recoverable root session — exception-action install from kernel memory, EXC_GUARD AST injection, the call/reply loop, restore, target selection, failure modes |
| [docs/root-file-access.md](docs/root-file-access.md) | the uid-0 file channel: proof write in `/private/var/root`, the Documents bridge, the root read of `/private/var/root`, the spawn/exec findings |
| [docs/findings-log.md](docs/findings-log.md) | the per-build findings log rc33 → rc100: what each experiment proved or disproved |
| [docs/offsets-24b119.md](docs/offsets-24b119.md) | the 24B119 RemoteCall offsets used by the session, with the disassembly evidence for each field |
| [profile/](profile/) | the machine-readable profiles (`iphone15,2-24b119.json`, plus the `24b156` sibling) |
| [logs/](logs/) | rc33 ROOTTEST run; rc99 run: the session log, `rp.txt` (root proof, 21 B), `rd.bin` (`/private/var/root` listing, 312 B) and its parsed text |

## The result in one screen

rc99 (iPhone15,2, iOS 27.2 / 24B119, 2026-12-29), from
[logs/roottest-rc99-self-test.log](logs/roottest-rc99-self-test.log) and
[logs/roottest-rc99-root-dir-parsed.txt](logs/roottest-rc99-root-dir-parsed.txt):

```
[rc] roottest: session up on thread[2]
[rc] t99: open(/private/var/root/terminus-root-proof.txt) -> 25
[rc] t99: read(src) -> 21
[rc] t99: copy out fd=25 write=21 chown=0 chmod=0
[rc] t99: open(/private/var/root) -> 25
[rc] t99: getdirentries64(/private/var/root) -> 312
[rc] t99: dir out fd=25 write=312 chown=0 chmod=0
[rc] roottest: root-proof-copy.txt exists=1 bytes=21 content=terminus uid-0 write
[rc] roottest: root-dir.bin exists=1 bytes=312
[rc] roottest done root=1 opened=1
[summary] roottest=0
```

`/private/var/root` as uid 0 saw it (312-byte `__getdirentries64` dump):

```
 4         35  32 .
 4          2  32 ..
 8      18333  40 .aks_allowlist
 8      51264  48 .mkb_seshat_health
 8   52073854  48 terminus-root-proof.txt
 8      64968  40 .aks_migrate
 4         36  32 Library
 8         46  40 .bootstrapped
```

With the kernel read/write primitive the demo starts an exception-guard session
on a thread of **launchd (pid 1)**, runs ordinary libc calls in its context
(uid 0), writes a proof file into `/private/var/root`, reads files and the
directory listing back through its own `Documents` directory, and ends the
session by answering the thread's pending exception with its original register
state. The thread resumes where it was; no reboot needed.

What it is not: persistence. The session lives only while the demo runs and a
reboot removes everything. Nothing here is a jailbreak: PPL/SPTM are untouched,
no code signing is bypassed, and the one thing that does not work is `exec`ing
the app's own binary from launchd's context (it dies with SIGABRT before dyld
prints). See [docs/root-file-access.md](docs/root-file-access.md) for the
experiment table and the remaining limits.

## Credit and licence

Terminus — the ANE exploit, the KRW primitive, the KASLR resolver and the
original RemoteCall demo — is by 0xjohnny, @ecc521, forcequit and htrowii; see
the upstream readme and credits. The iPhone15,2 / 24B119 profile and the
ROOTTEST session work are by
[WizSoloMaster](https://github.com/WizSoloMaster). This repository is
GPL-3.0, the same as Terminus — see [LICENSE](LICENSE).
