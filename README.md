# macOS Sequoia 15.8.3 / Tahoe 26.7.x for Dell Inspiron 15 3511

OpenCore EFI for the Dell Inspiron 15 3511 with Intel Core i3-1115G4 and Intel UHD
Graphics `8086:9A78`.

## Status (2026-12-18)

- macOS Sequoia 15.8.3 boots and runs on the machine this repository was built for.
  `EFI-Sequoia/` is the tested EFI.
- The current EFIs ship WhateverXe 0.9.0 (binary sha256 `3f5af800…`). Sequoia
  boot and Wi-Fi were verified with WhateverXe 0.8.7; the 0.9.0 files have not
  been boot-tested on this machine yet. WhateverXe-Graphics 0.4.6 remains the
  matching graphics package.
- Wi-Fi connects through `AirportRTW.kext 2.3.3` (Sequoia build) with native
  `IO80211Family 1.5.0` and native `IOSkywalkFamily`. The legacy `AirPort_RTW88`
  stack and the `com.apple.iokit.IOSkywalkFamily` block are disabled.
- The Fn brightness keys `Fn+F6` (down) and `Fn+F7` (up) work in Sequoia 15.8.3 after
  the `ACPI/Patch[0]` (`_OSI -> XOSI`) `Count` was changed from `0` to `21`.
- Internal audio works with AppleALC `layout-id 13`.
- Bluetooth is under investigation. With the older `AirPort_RTW88` stack, Bluetooth
  worked with `BlueToolFixup` loaded before `RealtekBluetoothFirmware` plus two NVRAM
  keys. After switching to AirportRTW, the toggle turns On but the Mac does not
  discover devices. The cause is not known yet. The current EFI keeps the old
  Bluetooth recipe and adds `BroadTek.kext 1.0.0`.
- AirDrop and AWDL are not verified working. AirDrop needs BLE and AWDL. BroadTek
  covers the BLE side; AWDL support for RTL8821CE on this AirportRTW build has not
  been established.
- Tahoe 26.7.x has not been boot-tested. `EFI-Tahoe/` is provided for testing and is
  marked untested.

This repository ships EFI folders only. Recovery media and installers are not part
of the release archives; the install outline below shows how to build them from
Apple's files.

## Hardware (verified from the machine)

| Component | Value |
|---|---|
| Laptop | Dell Inspiron 15 3511, BIOS 1.48.0 (UEFI, Secure Boot off, Above 4G on) |
| CPU | Intel Core i3-1115G4 (Tiger Lake-UP3, 2C/4T) |
| iGPU | Intel UHD Graphics G4 `8086:9A78` (48 EU), `PciRoot(0x0)/Pci(0x2,0x0)`, ACPI `\_SB.PC00.GFX0` |
| Display | AUO4199 eDP 1920x1080 (60 Hz) |
| Audio | Realtek ALC3204 `10EC:0236` (HDEF, AppleALC `layout-id 13`) |
| Wi-Fi | Realtek RTL8821CE `10EC:C821` (PCIe) |
| Bluetooth | Realtek `0BDA:C829` (USB, internal port via USBMap) |
| Input | PS/2 keyboard (VoodooPS2), I2C HID touchpad `27C6:0D43` (PS/2 fallback works; I2C is not solved) |
| Storage | NVMe Lexar NM620 256 GB + SATA WDC WD5000LPCX |
| RAM | 4 GB single-channel (DIMM B); 8 GB is recommended for installers and heavy apps |
| BIOS notes | No CFG Lock toggle (quirks required), VT-d on (DisableIoMapper), no Fastboot option, AHCI/NVMe mode |

Full hardware report: [`docs/hardware-report.json`](docs/hardware-report.json)

## Repository layout

| Path | Contents |
|---|---|
| [`EFI-Sequoia/`](EFI-Sequoia/) | Tested Sequoia 15.8.x EFI. `AirportRTW 2.3.3` Sequoia build, WhateverXe 0.9.0, BroadTek 1.0.0, Fn brightness fix, SMBIOS model `MacBookPro16,2` with blank identity fields. |
| [`EFI-Tahoe/`](EFI-Tahoe/) | Tahoe 26.7.x EFI, not boot-tested. `AirportRTW 2.3.3` Tahoe build, WhateverXe 0.9.0, BroadTek 1.0.0, Bluetooth order and NVRAM keys aligned with Sequoia, Fn brightness fix, SMBIOS model `MacBookPro16,2` with blank identity fields. Keeps `-v` for first-boot diagnosis. |
| [`EFI-Dell-3511-Monterey/`](EFI-Dell-3511-Monterey/) | Historical Monterey 12.7.6 EFI, not updated in v1.4. |
| [`docs/`](docs/) | Hardware report and the original Monterey guide. Some folders named in the old Monterey guide (`efi-dell-3511-xe/`, `installer/`) were removed from this repository. |
| `build-efi.py`, `fix-exitbs.py` | Historical Monterey build helper and Tiger Lake `EXITBS` patch script. |

Release v1.4 assets on the
[Releases page](https://github.com/aditdotid/Hackintosh-Dell-Inspiron-15-3511/releases/latest):

| Asset | Contents |
|---|---|
| `EFI-Sequoia.zip` | `EFI-Sequoia/EFI/` only, 486 files, SMBIOS blank |
| `EFI-Tahoe.zip` | `EFI-Tahoe/EFI/` only, 475 files, SMBIOS blank |

## SMBIOS policy

Every EFI folder in this repository ships with blank SMBIOS identity fields:
`SystemSerialNumber` and `MLB` are empty, `SystemUUID` is
`00000000-0000-0000-0000-000000000000`, and `ROM` is six zero bytes. The model
(`MacBookPro16,2`) stays because it is part of the configuration.

Generate your own identity with
[GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) and fill
`PlatformInfo -> Generic -> SystemSerialNumber, MLB, SystemUUID, ROM` before signing
in to Apple services. Do not publish a config with a filled identity.

## Wi-Fi

The tested Sequoia EFI uses the native AirportRTW stack:

- `AMFIPass.kext 1.4.1` is enabled and `AirportRTW.kext 2.3.3` (senmiko) loads
  right after it. AirportRTW uses native `IO80211Family 1.5.0` and native
  `IOSkywalkFamily`.
- `Kernel -> Block` entry `com.apple.iokit.IOSkywalkFamily` is disabled.
- The legacy `IOSkywalkFamily.kext`, `IO80211FamilyLegacy.kext`, and
  `AirPort_RTW88.kext` files stay in `EFI-Sequoia/` as disabled fallbacks. Do not
  enable the legacy stack and AirportRTW at the same time.
- `SecureBootModel = Disabled`, `csr-active-config = 03080000`, and boot-arg
  `-amfipassbeta` are included.

Sequoia 15.8.3 connected with this configuration on 2026-12-18. The Tahoe EFI uses
the Tahoe build of AirportRTW 2.3.3 with the same native-stack arrangement, but it
has not been boot-tested.

AWDL and AirDrop are not verified. Check `ifconfig awdl0` in macOS to see whether
an AWDL interface exists on this driver build.

## Bluetooth and AirDrop

The Bluetooth recipe that worked with the previous `AirPort_RTW88` Wi-Fi stack on
Sequoia 15.8.3 (2026-12-02) had two parts:

1. `BlueToolFixup.kext 2.7.2` must load before `RealtekBluetoothFirmware.kext 1.0.2`
   in `Kernel -> Add`.
2. In `NVRAM -> 7C436110-AB2A-4BBB-A880-FE41995C9F82 -> Add`:
   - `bluetoothExternalDongleFailed` = `00` (data, 1 byte)
   - `bluetoothInternalControllerInfo` = `0000000000000000000000000000` (data, 14 bytes)

Deleting those keys in `NVRAM -> Delete` without writing values is not enough. The
controller is never marked OK and `bluetoothd` stalls.

The current EFIs keep both parts. They also include `BroadTek.kext 1.0.0` immediately
after `Lilu.kext`, with boot-args `-broadtekdbg` and `-broadtekadvaddr`. BroadTek
patches the `bluetoothd` BLE advertising path and HCI advertising commands for the
Realtek controller.

Current problem: after switching the Wi-Fi driver to AirportRTW, the Bluetooth
toggle turns On but the Mac does not find devices. The cause has not been
diagnosed yet. Diagnostic output from macOS (`ioreg` BroadTek properties and
`bluetoothd` logs) is still needed before claiming Bluetooth works on this EFI.
`BlueToolFixup 2.7.2` is also old; keep it in mind if Bluetooth breaks after a
macOS update.

AirDrop needs BLE for discovery and AWDL for the data path. BroadTek addresses
BLE advertising; it does not add AWDL to the Wi-Fi driver. If `awdl0` is absent or
down, a working Bluetooth half alone will not make AirDrop transfers succeed.

## Fn brightness keys

`Fn+F6` (brightness down) and `Fn+F7` (brightness up) were confirmed working in
Sequoia 15.8.3 on 2026-12-18.

The earlier failure came from `ACPI/Patch[0]` (`_OSI -> XOSI`) with `Count = 0`.
That patch also matched the `\_SB_` + `OSID` name boundary inside `SMEE`, which
turned `\_SB.OSID` into `\_SBX.OSID` and returned `AE_NOT_FOUND`. The brightness
notification chain `ECDV._Q66 -> NEVT -> SMIE -> SMEE -> EV6 -> BRT6 ->
Notify(LCD, 0x86/0x87)` stopped before reaching the LCD notify.

The fix sets `Count` to `21`. This DSDT has 22 matches: 21 real `_OSI` calls plus
one boundary that must stay intact. Keep `Count = 21` as long as the DSDT is
unchanged.

The brightness slider works through `SSDT-PNLF` with `_UID = 0x13 (19)`, which
WhateverXe requires for its backlight profile (`XeBacklightProfile::eligible()`).

## What works and what is open

Tested on Sequoia 15.8.3 unless noted otherwise.

| Item | State |
|---|---|
| Boot to Sequoia 15.8.3 | Works with `EFI-Sequoia/` (verified with WhateverXe 0.8.7; 0.9.0 not boot-tested yet). |
| Graphics acceleration | Verified earlier with WhateverXe 0.8.6 + WhateverXe-Graphics 0.4.5 (`Metal 2`, VRAM 1536 MB, 1920x1080@60). The current EFIs ship WhateverXe 0.9.0; use the matching WhateverXe-Graphics 0.4.6 package. |
| Brightness slider | Works with `SSDT-PNLF` `_UID 19`. |
| Fn brightness keys | Works: `Fn+F6` down, `Fn+F7` up. |
| Audio | Works: AppleALC `layout-id 13`. |
| Wi-Fi | Works: `AirportRTW 2.3.3` Sequoia build connects. |
| Bluetooth | Under investigation after the AirportRTW switch: On toggle, no devices discovered. The previous `BlueToolFixup` + `RealtekBluetoothFirmware` order and NVRAM recipe worked on the legacy Wi-Fi stack. |
| AirDrop / Handoff | Not verified; needs BLE and AWDL. AWDL on this Wi-Fi driver build is not established. |
| USB tethering (HoRNDIS) | Proven in recovery on Monterey. Not tested on Tahoe; `kpi.unsupported=15.0` may reject the kext on Darwin 25. |
| Touchpad I2C | Not solved. PS/2 fallback works; `VoodooI2C` entries are disabled. |
| Sleep / Deep Idle | Experimental, not shipped in these EFIs. See below. |
| NVMeFix | Disabled on purpose; it caused an `IONVMeController` hang on this machine. |
| Tahoe 26.7.x | EFI provided in `EFI-Tahoe/`, not boot-tested. |

## Sleep and wake (not shipped)

On 2026-12-02, Sequoia 15.8.3 with `SSDT-DEEPIDLE` and `S0ixStandby 0.6.7`
entered Deep Idle sleep (`IOPMSystemSleepType = 7`) and woke in about 0.5 seconds
(`WakeTime: 0.508 sec`). The fan kept running, so the package likely never reached
S0ix (`SLP_S0` was not measured). Wi-Fi did not return after wake: the interface
stayed On but scans returned zero networks until a reboot.

Those files are not included in `EFI-Sequoia/` or `EFI-Tahoe/`. Treat sleep and
wake as experimental on this machine.

## Install outline

Use a USB flash drive with FAT32 (GPT).

1. Use at least 16 GB for the recovery method. A full `createinstallmedia` USB
   needs at least 32 GB; a 16 GB drive failed with an additional 1.76 GB needed
   message during testing.
2. Download a release ZIP and extract it. Copy `EFI-Sequoia/EFI` or `EFI-Tahoe/EFI`
   to the USB root as `EFI/`. The ZIP archives have the EFI folder name at the top
   level.
3. Create `com.apple.recovery.boot/` next to `EFI/` using
   [macrecovery](https://github.com/acidanthera/OpenCorePkg/tree/master/Utilities/macrecovery),
   or build it from the full `InstallAssistant.pkg`.
   - Sequoia: `python3 macrecovery.py -b Mac-7BA5B2D9E42DDD94 -m 00000000000000000 -os latest download`
   - Tahoe: `python3 macrecovery.py -b Mac-CFF7D910A743CAAF -m 00000000000000000 -os latest download`
4. Keep the matching `WhateverXe-Graphics-0.4.6.pkg` on another USB or drive for
   post-install.
5. Boot with F12, select the USB drive, then select `com.apple.recovery.boot`
   (macOS Base System) in the OpenCore picker.
6. In recovery, connect USB tethering (HoRNDIS) or Wi-Fi if available and open
   Utilities -> Terminal.
7. Identify the destination APFS container with `diskutil list`. Do not touch the
   Windows or Fedora partitions or their EFI folders.
8. Install macOS from the installer you prepared, or use Reinstall macOS. On the
   tested board IDs, Apple's recovery catalog stopped at 15.6.1 for Sequoia and
   26.6.2 for Tahoe; recovery is only the boot vehicle and the installer decides
   the installed version.
9. After first boot, install `WhateverXe-Graphics-0.4.6.pkg` and restart. Verify
   with `system_profiler SPDisplaysDataType`.
10. Check `system_profiler SPAirPortDataType` and
    `system_profiler SPBluetoothDataType`. Fn brightness keys are already configured
    in the EFI.
11. Move the EFI to the internal ESP only after the USB setup is stable. Keep
    `EFI/fedora` and `EFI/Microsoft` intact and back up the existing `BOOTx64.efi`.
    Booting OpenCore from GRUB is not recommended because of NVRAM emulation
    issues.

## Verify checksums

Each EFI folder has `EFI/SHA256SUMS.txt` with paths relative to `EFI/`. The
manifest does not list itself.

```sh
cd EFI-Sequoia/EFI && sha256sum -c SHA256SUMS.txt
cd EFI-Tahoe/EFI && sha256sum -c SHA256SUMS.txt
```

Expected result: 485 `OK` lines for Sequoia and 474 `OK` lines for Tahoe.

## Tahoe notes

- `EFI-Tahoe/` has not been boot-tested. It keeps `-v` in boot-args for the first
  test.
- If the internal eDP panel stays dark when macOS takes over the boot screen
  (upstream issue #261), try boot-arg `-wex-tgl-edp-keep`. It may lower color depth.
- The dotted pointer issue on this Intel graphics configuration (upstream issue
  #256, reported on identical i3-1115G4 / `0x9A78` hardware) is still open
  upstream. Zoom is the known workaround.
- Tahoe is the last major macOS release for Intel Macs.

## Project history

This repository started as a Monterey 12.7.6 EFI for the same laptop. The original
guide is kept at [`docs/README-monterey.md`](docs/README-monterey.md) with the
`EFI-Dell-3511-Monterey/` folder. Version v1.2 documented Sequoia 15.8.3 with the
legacy `AirPort_RTW88` Wi-Fi stack. Version v1.3 updates the Sequoia EFI to the
native AirportRTW stack, adds BroadTek, fixes the Fn brightness patch, ships
WhateverXe 0.8.7, and aligns the Tahoe EFI. Version v1.4 updates WhateverXe from
0.8.7 to 0.9.0 and keeps WhateverXe-Graphics 0.4.6.

## Credits

- [WhateverXe](https://github.com/b00t0x/WhateverXe) and
  [WhateverXe-Graphics](https://github.com/b00t0x/WhateverXe-Graphics) by b00t0x.
  The PNLF `_UID 19` requirement is documented upstream in issue #211.
- [AMFIAnchor](https://github.com/b00t0x/AMFIAnchor) by b00t0x.
- [AirportRTW](https://github.com/souissiak1-maker/AirportRTW) (senmiko lineage)
  for the native AirportRTW driver.
- [AirPort_RTW88](https://github.com/xnoah222/AirPort_RTW88) /
  [Realtek-AirPort-Family](https://github.com/xnoah222/Realtek-AirPort-Family) by
  xnoah222 for the legacy Realtek Wi-Fi stack kept as a disabled fallback.
- BroadTek by FranciumOS (`org.franciumos.BroadTek`), derived from
  [FranciumOS-org/BroadTek](https://github.com/FranciumOS-org/BroadTek).
- [RealtekBluetoothFirmware](https://github.com/thegwchr/RealtekBluetoothFirmware)
  by thegwchr for the Realtek Bluetooth firmware upload.
- [S0ixStandby](https://github.com/labrouss/S0ixStandby) by labrouss, used for the
  sleep experiments and not shipped here.
- OpenCorePkg, Lilu, VirtualSMC, AppleALC, VoodooPS2, BrightnessKeys,
  RestrictEvents, ECEnabler, CPUFriend, RTCMemoryFixup, BlueToolFixup by
  acidanthera and contributors; HoRNDIS by jwise.
- USB map created with USBToolBox; SMBIOS generated with GenSMBIOS.

## License

EFI configurations are used at your own risk. Each kext and driver keeps its
upstream license. No Apple software is distributed in this repository. Installer
packages must be obtained from Apple.

Dokumentasi Bahasa Indonesia: [`README.id.md`](README.id.md)
