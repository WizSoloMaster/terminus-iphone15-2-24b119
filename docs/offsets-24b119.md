# 24B119 RemoteCall offsets

Every field below was measured in the exact 24B119 full-fileset kernelcache
(`kernelcache.release.iphone15`, UUID
`BF54DCA7-2727-3158-BA26-0AADDD2788DE`) and validated while running the
ROOTTEST session on device (2026-12-27). These are the offsets the RemoteCall
session in `demo/app/remotecall.m` uses on `iPhone15,2 / 24B119`; the 24B156
values are the same except where the 24B119 column says otherwise (e.g.
`thread_ro` links sit at `0x410` on 24B119 vs `0x408` on 24B156).

## Structs the session walks

| Field | Offset | Notes |
| --- | --- | --- |
| `kernproc` static slot | `0xfffffff007c6f380` | loaded by `proc_find`'s PID-0 path |
| `proc.p_list.le_next` | `0x00` | |
| `proc.p_list.le_prev` | `0x08` | back-walk used to find `kernproc`/self proc |
| `proc.p_proc_ro` | `0x18` | |
| `proc.p_pid` | `0x60` | |
| `proc.p_comm` | `0x55c` | 16-byte name |
| `proc_ro.task` | `0x08` | |
| `task` | — | via `proc_ro.task` |
| `task.threads` queue head | `0x50` | `task + 0x50` |
| `task.itk_space` | `0x310` | |
| `task.bsd_info_ro` | `0x3c8` | found by back-pointer scan (24B119) |
| `task.exc_guard` | `0x614` | `task_exc_guard` (32-bit) |
| `thread.task_threads.next` | `0x400` | 24B119 (0x3f8 on 24B156) |
| `thread.t_tro` | `0x410` | 24B119 (0x408 on 24B156) |
| `thread.options` | `0xc8` | `uint16_t`, `TH_IN_MACH_EXCEPTION = 0x8000` |
| `thread.ast` | `0x42c` | 24B119 (0x424 on 24B156); high half of qword at `0x428` |
| `thread.mutex` / mutex data | `0x430` / `0x438` | `state.data` at `+8` |
| `thread.ctid` | `0x4e8` | 24B119 (0x4d8 on 24B156) |
| `thread.mach_exc_info` | `0x3b0` | `os_reason` @+0, `type` @+4, `code` @+8, `subcode` @+0x10 |
| `thread_ro.proc` | `0x18` | |
| `thread_ro.task` | `0x28` | |
| `thread_ro.exc_actions` | `0x30` | per-thread exception-action array pointer |
| exception action entry | stride `0x20` | port @+0x00, flavor @+0x08, behavior @+0x0c |
| `ipc_space.table` | `0x48` | `ipc_space + 0x48` |
| `ipc_entry` | size `0x18` | object @+0x00 |
| `ipc_port.kobject` | `0x50` | port → kobject |

## Guard / session constants

| Constant | Value | Notes |
| --- | --- | --- |
| `AST_MACH_EXCEPTION` | `0x1000` | ORed into `thread.ast` via `kmax64` on the qword at `ast-4` |
| `OS_REASON_GUARD` | `23` | |
| `EXC_GUARD` exception type | `12` | |
| `GUARD_TYPE_MACH_PORT` | `0x1` | bits [63:61] of the code |
| guard flavor | `0x00100000` | `kGUARD_EXC_RCV_GUARDED_DESC`, always non-fatal (> `MAX_OPTIONAL` = 1<<19) |
| guard code | `(1 << 61) \| (0x100000 << 32) \| 0x4141` | target `0x4141` |
| `TASK_EXC_GUARD_MP_DELIVER` | `0x10` | |
| `TASK_EXC_GUARD_MP_ONCE` / `MP_CORPSE` / `MP_FATAL` | `0x20` / `0x40` / `0x80` | |
| `TH_IN_MACH_EXCEPTION` | `0x8000` | bit 15 of `thread.options` |
| `ARM_MACHINE_THREAD_DISABLE_USER_JOP` | bit 0 at `thread+0x100` | set before the guard; makes exception-reply state conversion skip PAC |
| `RC_LOCK_RELEASE` | `0x40000000` | written to the dummy mutex data to release the parked syscall thread |
| `RC_FAKE_LR` | `0x401` | unmapped return address: function return faults into our port |

## Disassembly evidence (from the header comments)

- `thread.ast` `0x42c`, `machine.cpuDatap` `0x1b8`, `cpu_pending_ast` `0x4c`:
  `thread_ast_set` + `ast_propagate` disassembly — `ldset #0x1000` at
  `thread+0x42c`, then `ldr x8,[tpidr_el1,#0x1b8]; ldr w10,[x8,#0x4c]`.
- `thread.mach_exc_info` `0x3b0`: an `exception_deliver`-style function at
  `0xfffffff00a2505c0` stores `[x19,#0x3b0]` / `[#0x3b4]` / `[#0x3b8]` /
  `[#0x3c0]`, then `ldset 0x1000` at `+0x42c`.
- `task.exc_guard` `0x614`: the guard delivery loop at `0xfffffff00a1cbab0`
  does `cas w12,w10,[x21,#0x614]` with the `MP_DELIVER` (0x10) bit; the task
  fork copies `[x22,#0x614]` → `[x19,#0x614]` at `0xfffffff00a23cd2c`.
- `kernproc` `0xfffffff007c6f380`: static pointer slot loaded by `proc_find`'s
  PID-0 path (`0xfffffff00a1cbf4c`: `adrp x8,...; ldr x0,[x8,#0x380]`).
- `task.threads` / `thread.task_threads` / `t_tro` / `thread_ro` links: proven
  live by the KERNEL PEEK run on 2026-12-27 09:37.
- `proc.p_comm` (0x55c), `allproc` (derived from `kernproc`'s predecessor:
  `launchd.p_list.le_prev == &allproc.lh_first`) and `vm_map.pmap` /
  `pmap.ttep` are discovered at runtime by the read-only preflight, not
  hardcoded here.
