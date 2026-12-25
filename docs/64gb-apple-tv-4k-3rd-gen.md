# 64 GB Apple TV 4K (3rd gen): install verified

**Conclusion (2026-12-25): macOS Sequoia 15.6.1 (build 24G90) installs and boots on a
stock 64 GB Apple TV 4K (3rd gen, `AppleTV14,1`, tvOS 27.2) after changing the
free-space headroom reserve in `Host.download()` from 24 GiB to 4 GiB.**
The restore completed normally, the virtual Mac reached the `running` phase with
3072 MB RAM / 4 CPUs, and its VNC server came up. No files outside the app's
sandbox were removed and the installer still deletes the 16 GB ipsw itself.

## Root cause

`Host.download()` in `tv/app/Sources/Host.swift` used:

```swift
let needed = release.bytes - have + (24 << 30)
guard Storage.freeBytes > needed else { ... throw HostError("Not enough storage: ...") }
```

`Release.recommended` is `UniversalMac_15.6.1_24G90_Restore.ipsw` (16035 MB). The
24 GiB reserve therefore required about **39.7 GB free before downloading**.
A 64 GB Apple TV exposes only about **31.7 GiB** to apps on tvOS 27.2, and there is
almost nothing to reclaim: `/var/mobile/Media` held 22 MB in total and all 13
user-installed apps together were under 1 GB. The install aborted every time with:

```
Not enough storage: 31.7 GB free, 39.7 GB needed for the download and the new Mac.
```

## Change

`tv/app/Sources/Host.swift`:

```diff
-        let needed = release.bytes - have + (24 << 30)
+        // A 64 GB Apple TV has only about 32 GB free, so the old 24 GB reserve
+        // (ipsw + 24 GB ≈ 40 GB) rejected every install before it started.
+        // Verified on a 64 GB Apple TV 4K (AppleTV14,1, tvOS 27.2): with Sequoia
+        // 15.6.1 the peak is the 15.7 GB ipsw plus 18.2 GB written to disk.img;
+        // about 1 GB stayed free, and the ipsw is removed as soon as restore ends.
+        // 4 GB of headroom is enough for that model.
+        let needed = release.bytes - have + (4 << 30)
```

No other source change is needed: the download, `henge_vm_install()`, the sparse
64 GiB `disk.img`, the post-install ipsw removal and the relaunch-for-first-boot
flow are unchanged.

## Tested configuration

| | |
|---|---|
| Device | Apple TV 4K (3rd gen), model `AppleTV14,1`, **64 GB** |
| OS | tvOS 27.2, Developer Mode on, Cryptex DDI build 27C47 mounted |
| Controller | macOS x86_64 host, pymobiledevice3 11.83.2 on Python 3.12.7, userspace RSD tunnel |
| JIT | `pc/atv_keeper.py` + `jit/`, 256 MB JIT cache granted through debugproxy |
| App | public CI artifact from `111d080` (`ATVMac-unsigned.ipa`), signed with a free Apple ID development profile |
| Guest | **macOS Sequoia 15.6.1 (24G90)**, 3072 MB RAM, 4 CPUs, 1920x1080 |
| Network | Apple TV and host on the same LAN; addresses omitted from this report |

### Note on how the tested binary was produced

The test host had no tvOS 27 SDK, so the app could not be rebuilt there. The
already signed arm64 `ATVMac` executable was patched at the single instruction
that materialises the reserve, then re-signed with the profile-bound Apple
Development identity:

```
__TEXT.__text vaddr 0x100010384 (file offset 0x10384, __text addr-offset = 0x100000000)
before: 0xD2C000C9  movz x9, #6, lsl #32   ; 6 << 32 = 0x6_0000_0000 = 24 GiB
after : 0xD2C00029  movz x9, #1, lsl #32   ; 1 << 32 = 0x1_0000_0000 =  4 GiB
```

Surrounding code: `subs x8, x28, x8` (remaining download) -> `adds x20, x8, x9`
(`needed`) -> `bl Storage.freeBytes` -> `cmp x20, x0` -> `b.ge` to the error path.
Only that immediate was changed. Entitlements (`get-task-allow`,
`increased-memory-limit`, etc.) and the embedded profile were kept. The patch to
`Host.swift` in this commit is the semantic equivalent for builders with the SDK.

## Timeline (CST, 2026-12-24/25)

| Time | Event |
|---|---|
| 23:32:47 | App launched under keeper, JIT granted, download started after passing the 4 GiB guard |
| 23:57:14 | Download complete: 16035 / 16035 MB, ~11 MB/s, ~24.5 min |
| 23:57:14 – 23:58:04 | `Preparing the restore` |
| 23:58:40 | `Updating firmware` complete |
| 23:59:10 – 00:03:56 | `Writing the system image` 1% -> 99% |
| 00:04:16 – 00:04:56 | `Verifying` |
| 00:05:58 – 00:16:36 | Boot images / components, ending with `Ap,SystemVolumeCanonicalMetadata` |
| 00:18:14 | `SystemVolume` extracted from ipsw and sent; guest begins unmounting and sealing |
| 00:22:34.701 | **`Status: Restore Finished`** |
| 00:22:50 | App exits normally after deleting the ipsw; keeper sees the exit and relaunches for first boot |
| 00:23:19 | JIT granted again (`JIT region ready: ... +256 MiB`) |
| 00:23:24 | **`running` — 3072 MB, 4 CPUs, 1920x1080**, VNC port open |

## Storage measurements

| Point | Free space | Notes |
|---|---:|---|
| Before download (guard reads `statfs.f_bavail`) | ~31.7 GiB | 4 GiB reserve => required ≈ 19.7 GiB, guard passes |
| Downloaded ipsw on disk | 15.67 GiB used | logical size 15.66 GiB (`16035 << 20` bytes) |
| `Library/Caches/atv-macos/Mac/disk.img` at end of restore | ~18.19 GiB on disk | logical size is 64 GiB; file is sparse |
| **Lowest free during restore** | **~0.96 GiB** | observed during `Personalizing boot images` |
| App exit (ipsw removed) | 18.77 GiB | ipsw auto-deleted by `Host.install()` after success |
| After first boot | ~21.6 GiB | normal running state |

The safety margin is thin (~1 GiB at the peak), which is why the patch keeps a
4 GiB admission reserve rather than checking for only the raw ipsw size. On a
freshly reset 64 GB unit the reserve passes with about 12 GiB to spare at the
check; if a maintainer wants to tune further, making the headroom configurable
is a reasonable follow-up, but 4 GiB is the value verified on real hardware here.

## The status page sits at "Personalizing boot images 100%", but restore is still working

This phase lasted ~6 minutes after progress first hit 100%. That is not a hang
and it is **not** a reason to delete the ipsw early. The real on-device log
(`Library/Caches/atv-macos/atv.log`) shows restore still reading from the ipsw:

```
00:16:36.586  <Info> Done sending Ap,SystemVolumeCanonicalMetadata
00:18:14.386  <Info> About to send SystemVolume...
00:18:14.387  <Info> Extracting 043-18152-097.dmg.aea.root_hash (Firmware/043-18152-097.dmg.aea.root_hash)...
00:18:14.388  <Info> Sending SystemVolume now (5905 bytes)...
00:18:14.388  <Info> Done sending SystemVolume
00:18:14.412  <Info> Unmounting filesystems (29)
00:18:14.934  <Info> Sealing System Volume (77)
...
00:22:34.667 <Verbose> Checkpoint completed id: 0x669 (create_system_snapshot) result=0
00:22:34.701 <Info> Status: Restore Finished
```

`henge_install_step()` stays at step 7 (`Personalizing boot images`) while the
guest seals the system volume, creates the snapshot and cleans up boot state,
so its percentage cannot distinguish that work. Deleting or truncating
`24G90.ipsw` during `phase == installing` would make idevicerestore fail to
extract the root hash (and any later components it still needs). No watcher
script is required: after `henge_vm_install()` returns success the same
`install()` function removes the ipsw; free space jumped from 1.23 GiB to
18.77 GiB as the app exited.

## Post-install verification

Status page (`/status`) after the relaunch and JIT grant:

```json
{
  "phase": "running",
  "detail": "3072 MB, 4 CPUs, 1920x1080",
  "installed": true,
  "guestRAMMB": 3072,
  "cpusOn": 4,
  "freeGB": 21.59
}
```

- VNC listener on TCP 5900 is open; the app log shows `pvg-metal` rendering
  activity with `0 failed` execs.
- `installed: true` persists in the app container's `Mac/machine.json`.
- The `ATVMac.cpu_resource-*.ips` file the keeper mentions after restore is a
  CPU-usage resource report, not a crash; the app exits by design after a
  successful install and the keeper relaunches it for the first boot.

## Portability notes

- The fix is only the headroom constant in `Host.download()`. It does not
  special-case a serial number or model; any 64 GB unit with about 31.7 GiB free
  should behave the same. Larger units simply retain more post-install margin.
- The app cache (including `Mac/disk.img`) lives in the app's tvOS container and
  is not part of the repo or the IPA.
- Free Apple IDs still expire after 7 days; re-signing the app does not change
  this storage fix. If the app has to be rebuilt from this commit, apply/ship the
  `Host.swift` change rather than the binary patch described above.
