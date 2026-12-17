# Release v1.4: WhateverXe 0.9.0

Date: 2026-12-18

## Summary

- `EFI-Sequoia/` and `EFI-Tahoe/` now ship `WhateverXe.kext` **0.9.0** in place of
  0.8.7.
- The kext comes from upstream release `WhateverXe-0.9.0-RELEASE.zip` published on
  2026-12-14 (`cd360df8065b0a4a2ee360885f3b4eff20736e8a9a4dccc229e9bafc14c33e28`).
- Upstream pairs 0.9.0 with **WhateverXe-Graphics 0.4.6**, the same package already
  listed for 0.8.7. The graphics package does not change in this release.
- Sequoia 15.8.3 boot, Wi-Fi, audio, and Fn brightness were verified with
  WhateverXe 0.8.7. The 0.9.0 files have not been boot-tested on the reference
  machine yet. Test from USB before copying to the internal ESP.
- Tahoe 26.7.x remains not boot-tested. Bluetooth is still under investigation
  after the AirportRTW switch: toggle On, no devices discovered. AirDrop and AWDL
  remain unverified.

## What changed from v1.3

Only the `WhateverXe.kext` bundle and the checksum manifests changed in both EFI
folders.

| Part | v1.3 | v1.4 |
|---|---|---|
| `Contents/MacOS/WhateverXe` | 0.8.7, sha256 `81a1c610a7d2a43af4f4970d20152b606081b217cb6f8efa36139ff0fb6b4c3f` | 0.9.0, sha256 `3f5af800b8dab5b435e56da0bfdce9f4dcf39cc117ddb330107904f715948989` |
| `Contents/Info.plist` | `CFBundleShortVersionString`, `CFBundleVersion`, `OSBundleCompatibleVersion` all `0.8.7` | Same three keys set to `0.9.0`; no other plist differences |
| Dependencies | Lilu 1.2.0+, standard kernel and IOPCIFamily libraries | Unchanged |
| `config.plist` | WhateverXe entry at `Kernel/Add[4]` | Unchanged; no kext path, boot-args, ACPI, or SMBIOS edits |
| Checksums | Manifests for 0.8.7 files | Regenerated for the 0.9.0 files |

Upstream 0.9.0 changes listed in its release notes cover display work: the
Tiger Lake internal eDP link rate table, `-wex-tgl-edp-keep` handling, startup on
USB-C DisplayPort Alt Mode on compatible Alder Lake and Raptor Lake systems,
internal display detection on some Alder Lake and Raptor Lake laptops, DisplayPort
link training retries, and reporting failed display buffer allocations. No new
boot-arg is enabled by this repository.

## Verification performed

- Upstream `WhateverXe-0.9.0-RELEASE.zip` and debug ZIP checked against upstream
  `SHA256SUMS`: both OK.
- Extracted kext has two files (`Contents/Info.plist` and
  `Contents/MacOS/WhateverXe`); plist version is `0.9.0` and only the three
  version keys differ from 0.8.7.
- Both public EFI folders and both release ZIPs:
  - `sha256sum -c SHA256SUMS.txt` from inside `EFI/`: 485 OK for Sequoia,
    474 OK for Tahoe.
  - `ocvalidate` 1.0.8: No issues found on both configs.
  - Manifest does not list itself; archive paths are relative with no symlinks.
  - Sensitive-value scan found no personal serial, MLB, UUID, or ROM values.
  - `PlatformInfo -> Generic` stays `MacBookPro16,2` with empty serial and MLB,
    zero UUID, and six zero ROM bytes.
- Extracted release trees match the repository folders byte for byte.

## Assets

| Asset | Contents | Files | Size (bytes) | SHA-256 |
|---|---|---|---|---|
| `EFI-Sequoia.zip` | `EFI-Sequoia/EFI/` | 486 | 40140156 | `5587a940a95330575771884a0dcc11231b431e75634025ae52d1a925f7764c98` |
| `EFI-Tahoe.zip` | `EFI-Tahoe/EFI/` | 475 | 34666440 | `a0230901bb8834cdc7f30e03f79daedb5153cfcb6a4a7ed040e82b13b4d96872` |

`SHA256SUMS.txt` with both ZIP hashes is attached to the release.

## Rollback

- Use the v1.3 release assets if boot with 0.9.0 fails, or restore the previous
  `WhateverXe.kext` from the 0.8.7 package.
- Keep the Windows and Fedora EFI folders untouched and never load OpenCore from
  GRUB.

## Open items from v1.3

- Bluetooth: toggle On, no devices discovered after switching to AirportRTW.
  Waiting for `ioreg` BroadTek properties and `bluetoothd` logs from macOS.
- AirDrop / AWDL: not verified. AWDL status on this AirportRTW build is unknown.
- Sleep / Deep Idle: experimental, not shipped. Wi-Fi did not return after wake
  in the earlier test.
- Tahoe: not boot-tested; `HoRNDIS 9.2` has `kpi.unsupported=15.0` and may be
  rejected on Darwin 25.
