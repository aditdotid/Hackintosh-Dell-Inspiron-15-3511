# macOS Tahoe 26 / Sequoia 15 — Dell Inspiron 15 3511 (i3-1115G4, Intel UHD 8086:9A78)

OpenCore EFI and recovery kit for **Dell Inspiron 15 3511** (Tiger Lake-UP3 i3-1115G4, 2C/4T,
Intel UHD Graphics `8086:9A78` 48 EU, no dGPU), built and tested by walking through the
whole process on the actual machine — Monterey → Sequoia-prep → Tahoe.

> **Status**: EFI boot-tested on Monterey with the same graphic stack (WhateverXe + AMFIAnchor
> + PNLF fix); **Tahoe 26.7.3 not yet installed** — this repository is the starting point.
> Report your results in Issues.

## Project history

This repository started as a **Monterey 12.7.6** EFI for this laptop (see
[`docs/README-monterey.md`](docs/README-monterey.md) — the original bilingual guide,
`EFI-Dell-3511-Monterey/` and `efi-dell-3511-xe/` folders, plus `build-efi.py` and the
verified `fix-exitbs.py`). Monterey is still proven-working on this machine with the
WhateverXe stack and the PNLF `_UID 19` backlight fix.

The current focus is **Tahoe 26.7.x** (with Sequoia 15.8.x as a documented fallback),
using the same proven base updated for Darwin 25 (WhateverXe 0.8.6 + Graphics 0.4.5,
SMBIOS MacBookPro16,4).

## Hardware (verified from the machine)

| Component | Value |
|---|---|
| Laptop | Dell Inspiron 15 3511, BIOS 1.48.0 (UEFI, Secure Boot off, Above 4G on) |
| CPU | Intel Core i3-1115G4 (Tiger Lake-UP3, 2C/4T) |
| iGPU | Intel UHD Graphics G4 `8086:9A78` (48 EU), `PciRoot(0x0)/Pci(0x2,0x0)`, ACPI `\_SB.PC00.GFX0` |
| Display | AUO4199 eDP 1920×1080 (60 Hz) |
| Audio | Realtek ALC3204 `10EC:0236` (HDEF, AppleALC **layout-id 13**) |
| Wi-Fi | Realtek RTL8821CE `10EC:C821` (PCIe) |
| Bluetooth | Realtek `0BDA:C829` (USB, internal port via USBMap) |
| Input | PS/2 keyboard (VoodooPS2), I2C HID touchpad `27C6:0D43` (PS/2 fallback works; I2C not solved) |
| Storage | NVMe Lexar NM620 256 GB + SATA WDC WD5000LPCX |
| RAM | 4 GB single-channel (DIMM B) — installer is slow, 8 GB recommended |
| BIOS notes | No CFG Lock toggle (quirks required), VT-d on (DisableIoMapper), no Fastboot option, AHCI/NVMe mode |

Full hardware report: [`docs/hardware-report.json`](docs/hardware-report.json)

## Repository layout

| Path | What it is |
|---|---|
| [`EFI-Tahoe/`](EFI-Tahoe/) | EFI for **macOS Tahoe 26.7.x** — WhateverXe **0.8.6** + AMFIAnchor 0.1.2 + AMFIPass 1.4.1, SMBIOS **MacBookPro16,4** |
| [`EFI-Sequoia/`](EFI-Sequoia/) | EFI for **macOS Sequoia 15.8.x** — WhateverXe **0.8.3**, SMBIOS **MacBookAir9,1** (proven on this machine) |
| [`EFI-Sequoia-MBP164/`](EFI-Sequoia-MBP164/) | Same as EFI-Sequoia but with SMBIOS **MacBookPro16,4** — use if you want one Apple identity across Tahoe and Sequoia |
| `EFI-Tahoe.zip` (release asset) | EFI Tahoe only (no recovery) — SMBIOS blank |
| `EFI-Sequoia.zip` (release asset) | EFI Sequoia only (no recovery) — SMBIOS blank |
| `EFI-Sequoia-MBP164.zip` (release asset) | EFI Sequoia with MBP16,4 identity (no recovery) — SMBIOS blank |
| [`docs/hardware-report.json`](docs/hardware-report.json) | Verified hardware dump of this exact machine |

## SMBIOS policy

All EFI folders in this repository ship with **blank serial / MLB and zero UUID / ROM**
(`SystemUUID = 00000000-…-000000000000`, `ROM = 00…00`). The model (`MacBookPro16,4` /
`MacBookAir9,1`) is part of the configuration and stays.

**You must generate your own identity** with [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS)
and fill `PlatformInfo → Generic → SystemSerialNumber, MLB, SystemUUID, ROM` before booting
with Apple services. Never publish a filled config.

## What works / known limits (Monterey, same stack)

| Feature | State |
|---|---|
| Graphics acceleration (Metal) via WhateverXe | ✅ (Monterey; Tahoe pending) |
| Brightness slider | ✅ after the **PNLF `_UID = 0x13 (19)` fix** — WhateverXe only installs a backlight profile when PNLF `_UID` is 19 (`XeBacklightProfile::eligible()`); upstream issue #211 |
| Fn brightness keys | ❌ machine limit: Dell sends them via ACPI `Notify(LCD, 0x86/0x87)` (EC → `NEVT → SMIE → SMEE → EV6 → BRT6`), macOS listens for F14/F15 scan codes only; Fn volume/mute work (HID consumer keys) |
| Audio (internal speakers) | ✅ AppleALC layout-id 13 (user-confirmed setting) |
| Wi-Fi | AirportRTW — proven on Monterey; **Darwin 25 untested**. Recommended future option: `AirPort_RTW88 2.0.1` (xnoah222, Ventura→Tahoe, ships `IO80211FamilyLegacy` + `IOSkywalkFamily` + AMFIPass "Legacy Stack") |
| Bluetooth | ❌ HCI rises but `bluetoothd` never completes On (Monterey); needs investigation |
| USB tethering (HoRNDIS) | ✅ proven in recovery (Monterey era); **HoRNDIS on Tahoe untested** — `kpi.unsupported=15.0` may be rejected on Darwin 25 |
| Sleep/wake | ❌ not attempted (Deliberate: graphics first) |
| NVMeFix | ❌ deliberately disabled — caused `IONVMeController` hang on this machine |

## Roadmap

Open work, in the order it will be tackled. Each item states what blocks it today, the concrete
first step, and the definition of done — no dates are promised. Items move to
*What works* only after a reproducible test on this exact hardware.

| # | Goal | Today | Blocker | Effort |
|---|---|---|---|---|
| 1 | Bluetooth on | HCI rises, `bluetoothd` never completes On | Realtek combo firmware / `BlueToolFixup` scope on Darwin 25 | M |
| 2 | Fn brightness keys | Dead (slider works) | Dell uses an ACPI notify, not scan codes | L |
| 3 | AirDrop / Handoff | Impossible with this card | No AWDL in AirportRTW/RTW88, Bluetooth off | hardware swap |
| 4 | Sleep / wake | Never attempted | Tiger Lake + Xe stack + 4 GB; upstream recipe untested here | M |

### 1. Bluetooth (Realtek `0BDA:C829`)

- **Today:** the USB device enumerates on its internal port and HCI comes up, but `bluetoothd`
  spins and never finishes powering the controller On. Nothing pairs, no BLE.
- **Root cause:** unproven. Candidates: firmware upload for the 8821C combo
  (`RealtekBluetoothFirmware 1.0.2`), `BlueToolFixup 2.7.2` not covering Darwin 25, or the port type
  in `USBMap.kext` (must be *Internal*, 255).
- **First step:** `log show --last 5m --predicate 'process == "bluetoothd" OR subsystem == "com.apple.bluetooth"'`
  plus `system_profiler SPBluetoothDataType` — look for firmware-download or HCI timeout lines.
- **Done when:** the Bluetooth menu turns On, a BT mouse/keyboard pairs and survives a reboot.
- **Note:** Bluetooth is also required for AirDrop's BLE discovery, so #1 gates #3.

### 2. Fn brightness keys

- **Today:** Fn+F11/F12 do nothing; the menu-bar/Control-Center slider works (PNLF `_UID 19` fix).
- **Root cause (verified):** Dell's EC emits `Notify(LCD, 0x86/0x87)` through
  `_Q66 → NEVT → SMIE → SMEE → EV6 → BRT6` — an ACPI notification, not a keyboard scan code.
  `BrightnessKeys` only reacts to F14/F15 usages, and remapping tools never see the press.
- **Plan:** two tracks, in order — (a) check whether the EC event is observable from userspace
  (a small `IOService` observer) and drive brightness via `IODisplaySetFloatParameter`;
  (b) if it is not observable, an SSDT intercepting `_Q66` is the only remaining path and is most
  likely a dead end — at which point this stays documented as a machine limit.
- **Done when:** Fn+F11/F12 change brightness and the slider stays in sync.
- **Fallback:** current state; the slider and `brightness` CLI cover daily use.

### 3. AirDrop / Handoff / Continuity

- **Today:** unavailable, and no kext can add it on this card.
- **Root cause:** AirDrop needs **AWDL** (Wi-Fi peer-to-peer) plus **BLE** (Bluetooth). AirportRTW
  and AirPort_RTW88 are plain 802.11 data drivers — no AWDL, no AirDrop, no AirPlay-to-Mac. On top of
  that, Bluetooth is still off (#1).
- **Plan:** the reliable route is a card swap — the M.2 2230 slot with a natively supported Broadcom
  (e.g. BCM94360NG / DW1560) gives AirDrop, Handoff, Continuity and Apple Watch unlock with no kext
  at all. Check first that BIOS/Secure Boot does not whitelist the slot.
- **Interim:** USB tethering / SMB for file transfer; `AirPort_RTW88 2.0.1` if only internet matters.
- **Done when:** AirDrop works laptop ↔ iPhone and Handoff clipboard works.

### 4. Sleep / wake

- **Today:** deliberately never attempted — graphics first. No sleep test has run on Sequoia or Tahoe.
- **Root cause:** Tiger Lake + WhateverXe + 4 GB. Sleep on TGL needs the display-wake path fixed or the
  panel returns black; hibernation additionally needs a memory image that fits in 4 GB.
- **Plan (upstream WhateverXe issue #199):** HibernationFixup 1.5.4, `ReservedMemory 0x8B000`,
  `hibernatemode 25`, boot-args `-nodisplaysleepDC6 -noDC9 dc6config=0`,
  `PowerTimeoutKernelPanic=false`, GPRW→XPRW patch active, RTC check (`RTCMemoryFixup` already in EFI).
- **Done when:** 10 manual `pmset sleepnow` cycles — display returns, no panic, USB and Wi-Fi recover,
  `pmset -g log` shows clean Sleep/Wake pairs.
- **Risk:** on 4 GB a truncated hibernation image can corrupt the APFS volume — keep a bootable
  Sequoia USB and a fresh backup before starting.

### How to help

Open an Issue with the `log show` excerpt and the exact EFI variant you booted. Reports from the twin
hardware (Samsung NP550XDA, same i3-1115G4 / `0x9A78`) are welcome too.

## Install outline (Tahoe, recovery method)

1. Format a USB (≥16 GB) **FAT32**.
2. Copy the unzipped `EFI-Tahoe.zip` (`EFI/` folder) to the USB root.
3. Get the Tahoe recovery folder `com.apple.recovery.boot/` (BaseSystem.dmg + chunklist) —
   download with [macrecovery](https://github.com/acidanthera/OpenCorePkg/tree/master/Utilities/macrecovery)
   (`python3 macrecovery.py -b Mac-CFF7D910A743CAAF -m 00000000000000000 -os latest download`,
   serves Tahoe 26.6.2) or build it from the full `InstallAssistant.pkg`, and copy the folder
   to the USB root next to `EFI/`.
4. Keep `WhateverXe-Graphics-0.4.5.pkg` somewhere reachable (second USB / HDD) for post-install.
2. Boot → **F12** → USB → OpenCore picker → `com.apple.recovery.boot` (macOS Base System).
3. In recovery: connect **USB tethering** (HoRNDIS) or Wi-Fi if your kext works → Utilities → Terminal.
4. Identify disks: `diskutil list` (internal NVMe = 238 GB; target volume `nvme0n1p4` on Linux =
   the APFS volume on that disk).
5. Either run the Tahoe installer app you already have (recommended: install `InstallAssistant.pkg`
   with `installer -pkg … -target /` on an existing macOS, get `/Applications/Install macOS Tahoe.app`,
   then `startosinstall --volume /Volumes/<target> --agreetolicense`), **or** use Reinstall macOS
   online (you get whatever version Apple's recovery catalog serves — for this board-id that was
   **26.6.2**, not 26.7.x).
6. After install and first boot into Tahoe → open `WhateverXe-Graphics-0.4.5.pkg` → restart.
7. When everything is stable, move `EFI-Tahoe/EFI` to the internal ESP (`nvme0n1p1`): add
   `EFI/OC` + `EFI/BOOT` alongside `EFI/fedora` and `EFI/Microsoft` (do not overwrite them).
   Chainloading OpenCore from GRUB is **not recommended** (NVRAM emulation issues).

### USB size warning

`createinstallmedia` failed on a 16 GB stick: *"not large enough … an additional 1.76 GB is
needed."* Use **≥32 GB** if you want a full `createinstallmedia` installer USB. The recovery
method above fits on 16 GB.

## Known Tahoe-specific notes (from upstream research)

- WhateverXe **0.8.6** + Graphics **0.4.5** is the tested pairing; README: "Tahoe 26.7 or newer".
- If the internal eDP goes dark when macOS takes over from the boot screen (upstream issue #261,
  0.8.6, Tiger Lake laptops), add boot-arg **`-wex-tgl-edp-keep`** (may retain a lower color depth).
- Pointer drawn "dotted" once acceleration is active (upstream issue #256 — **same i3-1115G4 /
  0x9A78 hardware on a Samsung NP550XDA**): open upstream; workaround: Zoom.
- For sleep on TGL (if you ever go there): upstream issue #199 documents hibernation
  (`hibernatemode 25`) + HibernationFixup 1.5.4 + `ReservedMemory` 0x8B000 + display-wake
  boot-args `-nodisplaysleepDC6 -noDC9 dc6config=0`.
- Recovery catalogs on Apple's servers stop at 26.6.2 for the board-ids tested — that is fine:
  the recovery is only a boot vehicle; the installed version is decided by the installer you run.
- Tahoe is the **last major macOS for Intel**.

## Credits

- [WhateverXe](https://github.com/b00t0x/WhateverXe) and
  [WhateverXe-Graphics](https://github.com/b00t0x/WhateverXe-Graphics) by b00t0x — the graphics
  stack used here. The PNLF `_UID 19` requirement was documented upstream in issue #211.
- [AMFIAnchor](https://github.com/b00t0x/AMFIAnchor) by b00t0x — anchor-based AMFI trust for
  the signed Graphics payloads.
- [AirportRTW](https://github.com/souissiak1-maker/AirportRTW) (senmiko lineage) and
  [AirPort_RTW88](https://github.com/xnoah222/Airport_RTW88) /
  [Realtek-AirPort-Family](https://github.com/xnoah222/Realtek-AirPort-Family) (xnoah222) —
  Realtek Wi-Fi options.
- OpenCorePkg, Lilu, VirtualSMC, AppleALC, VoodooPS2, BrightnessKeys, RestrictEvents, ECEnabler,
  CPUFriend, RTCMemoryFixup, BlueToolFixup by acidanthera and contributors; HoRNDIS by jwise.
- USB map made with USBToolBox; SMBIOS made with GenSMBIOS (identities removed in this repo).
- Hardware references: Samsung NP550XDA (identical i3-1115G4 / 9A78) and Dell Inspiron 3520
  (identical RTL8821CE / 0bda:c829) community EFIs.

## License

EFI configs are your own responsibility; each kext/driver keeps its upstream license
(GPL-2.0 for AirportRTW; WhateverXe BSD-3-Clause; see each project). No Apple software is
distributed in this repository. The release asset links point to Apple's own servers for
recovery; `InstallAssistant.pkg` installers must be fetched from Apple (see
[mrmacintosh.com](https://mrmacintosh.com/macos-tahoe-26-full-installer-database-download-directly-from-apple/)).

Dokumentasi Bahasa Indonesia: [`README.id.md`](README.id.md)
