# Release v1.3: AirportRTW Sequoia EFI, Fn brightness fix, BroadTek

Date: 2026-12-18

## Summary

- `EFI-Sequoia/` is the tested configuration for the Dell Inspiron 15 3511. macOS
  Sequoia 15.8.3 boots, connects to Wi-Fi through `AirportRTW 2.3.3` (Sequoia
  build), plays internal audio with AppleALC `layout-id 13`, and responds to
  `Fn+F6` / `Fn+F7` brightness keys.
- `EFI-Tahoe/` has not been boot-tested. It follows the Sequoia recipe: model
  `MacBookPro16,2`, `AirportRTW 2.3.3` Tahoe build, WhateverXe `0.8.7`,
  BroadTek `1.0.0`, `BlueToolFixup` before `RealtekBluetoothFirmware`, the two
  NVRAM Bluetooth keys, and the `Count = 21` ACPI patch fix. It keeps `-v` in
  boot-args for first-boot diagnosis.
- Both published EFIs have blank SMBIOS identity fields. The model stays
  `MacBookPro16,2`.
- Bluetooth is still under investigation. After switching Wi-Fi to AirportRTW,
  the Bluetooth toggle turns On but macOS discovers no devices. The cause is not
  known yet. The EFI keeps the earlier Bluetooth fix and adds BroadTek; Bluetooth
  is not claimed as working in this release.
- AirDrop and AWDL are not verified. `awdl0` status on this driver build is
  unknown.
- Sleep and Deep Idle files are not included. Both were experimental on this
  machine and lost Wi-Fi after wake.

## Changes from v1.2

| Part | v1.2 | v1.3 | Evidence |
|---|---|---|---|
| Wi-Fi | Legacy `AirPort_RTW88 2.0.1` with `IO80211FamilyLegacy` + legacy `IOSkywalkFamily` | `AirportRTW 2.3.3` (Sequoia build in `EFI-Sequoia`, Tahoe build in `EFI-Tahoe`) with native `IO80211Family 1.5.0` and native `IOSkywalkFamily`. `Kernel -> Block` for `com.apple.iokit.IOSkywalkFamily` disabled. Legacy kexts remain in `EFI-Sequoia` as disabled files. | Wi-Fi connected on Sequoia 15.8.3 on 2026-12-18 with the Sequoia build. Tahoe build not boot-tested. |
| WhateverXe | `0.8.6` | `0.8.7`; use `WhateverXe-Graphics-0.4.6.pkg` for the matching graphics package | Newer upstream pair. Metal 2 and 1536 MB VRAM were verified on the earlier `0.8.6` + Graphics `0.4.5` pair. |
| Fn brightness keys | `ACPI/Patch[0]` (`_OSI -> XOSI`) had `Count = 0`, which also renamed the `\_SB_` + `OSID` boundary inside `SMEE` to `\_SBX.OSID` (`AE_NOT_FOUND`) | `Count = 21` with updated Comment; DSDT has 21 real `_OSI` calls plus one boundary match | `Fn+F6` and `Fn+F7` worked on Sequoia 15.8.3 on 2026-12-18 after the change |
| Bluetooth wiring | `RealtekBluetoothFirmware` before `BlueToolFixup`; NVRAM keys present | `BlueToolFixup 2.7.2` before `RealtekBluetoothFirmware 1.0.2`; `bluetoothExternalDongleFailed = 00` and `bluetoothInternalControllerInfo` (14 zero bytes) in both EFIs | Recipe from 2026-12-02 on the old Wi-Fi stack. Current discovery problem after AirportRTW switch is undiagnosed. |
| BroadTek | Not included | `BroadTek.kext 1.0.0` at `Kernel/Add[1]` after Lilu (`MinKernel 22.0.0`), boot-args `-broadtekdbg -broadtekadvaddr` | Added for BLE advertising diagnostics. `-broadtekrw` is not active. |
| SMBIOS | Sequoia used `MacBookAir9,1`; Tahoe used `MacBookPro16,4` (both with blank fields) | Both use `MacBookPro16,2`; serial and MLB empty, UUID all zeros, ROM six zero bytes | Matches the tested identity model without exposing personal identity data |
| Repository layout | `EFI-Sequoia`, `EFI-Sequoia-MBP164`, `EFI-Tahoe` | `EFI-Sequoia`, `EFI-Tahoe`; `EFI-Sequoia-MBP164` removed | Old MBP16,4 variant was stale |
| Checksum manifest | Mixed path format | `EFI/SHA256SUMS.txt` in each folder, paths relative to `EFI/`, manifest excludes itself | `sha256sum -c` works from inside `EFI/`: 485 OK for Sequoia, 474 OK for Tahoe |

## Assets

| Asset | Contents | Files | Size (bytes) | SHA-256 |
|---|---|---|---|---|
| `EFI-Sequoia.zip` | `EFI-Sequoia/EFI/` | 486 | 40104982 | `2335994e67d41958ae0c8d60098b03d2b480126ae1d67ecff7798f1aea48ac3d` |
| `EFI-Tahoe.zip` | `EFI-Tahoe/EFI/` | 475 | 34631266 | `77a71985eb275f5c66f6899914185bdfb52f676a80ae797b7300f0b04a95f329` |

Both archives place the EFI folder at the top level as in the repository
(`EFI-Sequoia/EFI/...` and `EFI-Tahoe/EFI/...`).

## Verification performed

- Extracted both ZIP files into a clean directory and ran
  `sha256sum -c SHA256SUMS.txt` from inside each `EFI/` folder. Results: 485 OK
  for Sequoia and 474 OK for Tahoe.
- Checked the archive hashes against `SHA256SUMS.txt` beside the ZIP files:
  both OK.
- `ocvalidate` 1.0.8 (Linux build) on both public configs: No issues found.
- Structure check: every enabled ACPI table, kext bundle, executable, plist,
  UEFI driver, and tool path exists.
- Sensitive-value scan of both extracted archives found no real serial, MLB,
  UUID, or ROM values. `PlatformInfo -> Generic` carries the blank fields.
- Archive paths are relative, with no symlinks and no absolute paths.
- Extracted trees match the repository folders byte for byte.

## Install outline

1. Use a FAT32 USB drive with GPT.
2. Extract the ZIP and copy `EFI-Sequoia/EFI` or `EFI-Tahoe/EFI` to the USB root
   as `EFI/`.
3. Put `com.apple.recovery.boot/` beside `EFI/` using
   [macrecovery](https://github.com/acidanthera/OpenCorePkg/tree/master/Utilities/macrecovery)
   or build it from `InstallAssistant.pkg`.
4. Boot with F12, select the USB drive, then pick `com.apple.recovery.boot`
   in OpenCore.
5. Install macOS to the APFS container. Do not touch the Windows or Fedora
   partitions or their EFI folders.
6. After first boot, install `WhateverXe-Graphics-0.4.6.pkg` and restart.
7. Move the EFI to the internal ESP only after USB boot and install are stable.
   Keep `EFI/fedora` and `EFI/Microsoft` intact. Booting OpenCore from GRUB is
   not recommended because of NVRAM emulation issues.

Generate your own SMBIOS serial, MLB, UUID, and ROM with GenSMBIOS before signing
in to Apple services.

## Known limits

- Bluetooth: toggle On, no devices discovered after the AirportRTW switch. Need
  `ioreg` BroadTek properties and `bluetoothd` logs from macOS to diagnose.
- AirDrop and AWDL: not verified. AirDrop needs both BLE and AWDL; BroadTek does
  not add AWDL to the Wi-Fi driver.
- Tahoe 26.7.x: not boot-tested. `HoRNDIS 9.2` has `kpi.unsupported=15.0` and may
  be rejected on Darwin 25. The dotted pointer issue on this Intel graphics
  configuration is open upstream (issue #256). If the internal eDP panel stays
  dark during boot handoff (issue #261), boot-arg `-wex-tgl-edp-keep` is the
  upstream workaround and may lower color depth.
- Sleep / Deep Idle: not shipped. On 2026-12-02 the experimental setup entered
  Deep Idle (sleep type 7) and woke in 0.508 seconds, but the fan stayed on and
  Wi-Fi stayed dead after wake until reboot.
- NVMeFix is disabled on purpose because it caused an `IONVMeController` hang on
  this machine.
- Touchpad I2C is not solved. PS/2 fallback works and the `VoodooI2C` entries
  stay disabled.
- The installed WhateverXe-Graphics package version inside macOS could not be
  inspected from this Linux workspace. The repository lists `0.4.6` as the
  matching package for WhateverXe `0.8.7`.
