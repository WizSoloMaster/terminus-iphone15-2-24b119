# iPhone15,2 / iOS 27.2 (24B119) target profile

Terminus support is tied to an exact machine + OS build: the KASLR slide is
recovered from that build's kernelcache, and the ANE (HWX) exploit is driven
with a profile of kernel addresses, ANE plane geometry and template hashes.
This is the record for the **iPhone 14 Pro (`iPhone15,2`, A16)** on **iOS 27.2,
build `24B119`**.

The machine-readable copy is
[profile/iphone15,2-24b119.json](../profile/iphone15,2-24b119.json).

## Where the numbers come from

- Input: the iPhone15,2 iOS 27.2 restore IPSW → decoded fileset kernelcache
  `kernelcache.release.iphone15`:
  - IM4P sha256: `d5a4b2207e6550deff11b73ac77bef5c649a0ab8dc36e832c1a46f3dd6106717`
  - decoded fileset sha256: `9e9fad8e13b5a4ba4c0628372e983e372155a33f4cf7ca9ac258c459c9e3beab`
  - kernel UUID: `BF54DCA7-2727-3158-BA26-0AADDD2788DE`
  - config string: `KernelManagement_host-514.40.8`
- Method: `tools/target_profile.py` on the decoded fileset, cross-checked with
  OffsetFinder2 (the upstream PR #6 branch).
- Result: the A16 kernel layout and `com.apple.driver.AppleH11ANEInterface`
  `__TEXT_EXEC` are byte-identical to `24B156` (kext `__TEXT_EXEC` sha256
  `51347c72fa1fef9f19240a1f87c7673426ea5de94a4741f409a2071ba825f925`). The two
  filesets differ in 1826 bytes (version/build strings). Every address, sink
  plane, `hwx_cpu_subtype` and template hash therefore matches the 24B156 row.

## Addresses (static, unslid)

| Field | Value |
| --- | --- |
| `static_kernel_base` | `0xfffffff00700c000` |
| `text_exec_base` | `0xfffffff00a1a8000` |
| `image_size` | `0x3ee4000` |
| `text_exec_probe_size` | `0x100000` |
| `scratch_base` | `0xfffffff00adb5000` (size `0x3000`) |
| `trace_ring_base` | `0xfffffff00aeaebe0` |
| `trace_ring_counter` | `0xfffffff00aec6be0` |
| `host_vm_info64_control_base` | `0xfffffff00ace80f0` |
| `host_vm_info64_data_base` | `0xfffffff00ad75650` (`size 0x1a0`) |
| `bulk_read_control_base` | `0xfffffff00ace81e0` (flavor 3, count 4) |
| `bulk_read_data_base` | `0xfffffff00ad758ec` |
| `bulk_read_ack_control_base` | `0xfffffff00ace8118` (flavor 5, count 12) |
| `bulk_read_ack_data_base` | `0xfffffff00ad757f0` |

## ANE geometry and evidence

| Field | Value |
| --- | --- |
| ANE interface | `com.apple.driver.AppleH11ANEInterface` |
| `hwx_cpu_subtype` | `6` (arch string `h15`) |
| read sink planes | `235` / `236` |
| read context planes | `251` / `252` |
| write sink planes | `91` / `92` |
| `readPostObjectLinkOffset` | `0` |
| `host_stats_signature` | `0xfffffff00a1f0d04` (variant `umull`) |
| `graphics_data_base` | `0xfffffff00aeaa1b8` (size `0x1ca48`) |
| `kernel_bss_end` | `0xfffffff00adb4f48` |
| `kernel_data_segment_end` | `0xfffffff00adb8000` |
| `trace_ring_offset` | `0x4a28` |
| `trace_counter_offset` | `0x1ca28` |

**Scratch derivation.** `scratch_base` is the final page-aligned `0x3000` bytes
of the kernel `__DATA` linker padding: `__bss` ends at `0xfffffff00adb4f48`,
the writable segment ends at `0xfffffff00adb8000` (padding `0x30b8`), so the
scratch window starts `0xb8` above the end of `__bss`.

**Subtype 6.** `initializeANESoCConfig` maps the DeviceTree `ane-type` 144
(`0x90`) to field `+0x90 = 6` (`h15`). Subtype 6 has no native HWX carrier, so
the generic subtype-7 carriers are retargeted to 6.

## Templates

| Template | Resource | Size | SHA-256 |
| --- | --- | --- | --- |
| read | `read_template` | 65536 | `40105d616b233d7cc629b5ab58f213d419ae00c2840d3d5771ce337b08cb1e24` |
| write (max) | `write_max_template` | 81920 | `e42142a4703dc6f575eda8ce3b3044a77a4b35b51b22a731455c3585d188e280` |
| exact write | `write_exact6_template` | 81920 | `8c176a4379c7c7ad30558ba5452c3f1f573f7b3bb430ddff48ae14a08cc8b636` |
| zero | `zero_template` | 65536 | `2b75edc7f48c90260ede274c2934d835d4e3f9b918fd11e82a9aca9c5af44d63` |

`zeroMapCount = 1`, `exactBindVectorOffset = 0x160`.

**Capability mask `0xbff`** (BootKCRead, BootKCWrite, UnalignedBufferIO,
ExactRelayRestore, TransientZeroWrite, ArbitraryMappedRead,
ArbitraryMappedWrite, CrossQwordIO, CrossPageIO, NeighborPreserving,
PersistentLifecycle). This follows the runtime-validated `iPhone15,3 / 24B156`
configuration (same templates and `zeroMapCount`); `NoTargetZero` stays off
because the 24B119 device run used the `h12_zero_max` transient-zero exact
write route.

## On-device validation (iPhone15,2, iOS 27.2 = 24B119, 2026-12-27)

From the run log ([logs/roottest-rc33-startup.txt](../logs/roottest-rc33-startup.txt)
and the rc33 session log):

```
TARGET iphone15,2-24B119
templates verified (read/write_max/write_exact/zero64) hwx_subtype=6
KASLR CACHE MISS
KASLR KERNELCACHE using bundled exact-build image path=.../kernelcache.iphone15,2-24B119
KASLR DISCLOSURE com.apple.kernel BF54DCA7-2727-3158-BA26-0AADDD2788DE (kern.uuid), 725256 candidate return addresses
KASLR DISCLOSURE 2.7s  18694 reads  70007 pages  18 with a frame chain  best 0x3add0000, 57 votes to 12
KASLR DISCLOSURE [+] KASLR slide          0x3add0000
KASLR DISCLOSURE kernel load address  0xfffffff041ddc000 (com.apple.kernel)
KASLR DISCLOSURE result=0 total_ms=3071 reason=slide recovered
KASLR RESOLVED slide=0x000000003add0000 base=0xfffffff041ddc000; continuing into KRW setup
KRW POINTERS static=0xfffffff00700c000 slide=0x000000003add0000 base=0xfffffff041ddc000 top=0xfffffff045cc0000 trace_ring=0xfffffff045c7ebe0 scratch=0xfffffff045b85000
KRW_API INIT ready slide=0x3add0000 base=0xfffffff041ddc000 capabilities=0xbff elapsed_ms=3190
```

The profile-validation run (same build, same day) recorded the full KRW proof:

- `KRW_API INIT ready capabilities=0xbff`
- kread oracle `0xfffffff043a04400 -> 0xd503201f14000a49`
- `KWRITE 0xfffffff044613813 size=0xd unaligned=1 cross_qword=1 neighbors=preserved restore=exact`
- `KRW PROOF PASS total_ms=62270`

## The 24B156 sibling

[profile/iphone15,2-24b156.json](../profile/iphone15,2-24b156.json) is the
iOS 27.2.1 build (derived from `9b74ebad…` IM4P / `de463e15…` fileset; same
kernelcache as `iPhone15,3`). Its status is **offsets-verified**; an on-device
run on an `iPhone15,2` running 24B156 is still pending. On 24B156 the same
iPhone15,3-row validation covers the values.
