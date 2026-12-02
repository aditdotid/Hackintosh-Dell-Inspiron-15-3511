# macOS Tahoe 26 / Sequoia 15 — Dell Inspiron 15 3511 (i3-1115G4, Intel UHD 8086:9A78)

OpenCore EFI and recovery kit for **Dell Inspiron 15 3511** (Tiger Lake-UP3 i3-1115G4, 2C/4T,
Intel UHD Graphics `8086:9A78` 48 EU, no dGPU), built and tested by walking through the
whole process on the actual machine — Monterey → Sequoia-prep → Tahoe.

> **Status (2026-12-02)**: **macOS Sequoia 15.8.3 is installed and running on this exact machine** —
> WhateverXe 0.8.6 + Graphics 0.4.5 (Metal 2, VRAM 1536 MB), **Wi-Fi works**
> (`AirPort_RTW88 2.0.1` + `IO80211FamilyLegacy 1200.12.2b1` + `IOSkywalkFamily 1.0`) and
> **Bluetooth works** (Realtek combo — the two-step fix is documented below). Tahoe 26.7.3 is
> **not** installed yet. Sleep/Deep Idle is experimental and currently costs you Wi-Fi after wake.
> Report your results in Issues.

## Project history

This repository started as a **Monterey 12.7.6** EFI for this laptop (see
[`docs/README-monterey.md`](docs/README-monterey.md) — the original bilingual guide,
`EFI-Dell-3511-Monterey/` and `efi-dell-3511-xe/` folders, plus `build-efi.py` and the
verified `fix-exitbs.py`). Monterey is still proven-working on this machine with the
WhateverXe stack and the PNLF `_UID 19` backlight fix.

The current focus is **Tahoe 26.7.x**, with **Sequoia 15.8.3 installed on the real machine on
2026-12-02** and used to prove the Darwin-24 stack: WhateverXe 0.8.6 + Graphics 0.4.5 (the
tested pairing), SMBIOS MacBookPro16,4, plus the Wi-Fi and Bluetooth fixes described below.
The Sequoia EFIs in this repository therefore ship the same WEX 0.8.6 / Graphics 0.4.5 pairing,
not the old 0.8.3 / 0.4.4 one.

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
| [`EFI-Tahoe/`](EFI-Tahoe/) | EFI for **macOS Tahoe 26.7.x** — WhateverXe **0.8.6**, SMBIOS **MacBookPro16,4**; Wi-Fi/BT fixes applied by analogy (untested on Tahoe) |
| [`EFI-Sequoia/`](EFI-Sequoia/) | EFI for **macOS Sequoia 15.8.x** — WhateverXe **0.8.6**, SMBIOS **MacBookAir9,1** (legacy identity, same stack) |
| [`EFI-Sequoia-MBP164/`](EFI-Sequoia-MBP164/) | **Recommended Sequoia EFI** — same as above with SMBIOS **MacBookPro16,4**; this is the folder that booted Sequoia 15.8.3 on the real machine |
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

## Wi-Fi and Bluetooth: what actually made them work (Sequoia 15.8.3)

Both cards are Realtek and both needed more than "add the kext". This is the exact configuration
that came up on the real machine on 2026-12-02, and it is what the EFI folders in this repository
already contain.

### Wi-Fi — RTL8821CE `10EC:C821`

Three kexts, in this order in `Kernel → Add`, plus one blocklist entry:

1. `IOSkywalkFamily.kext` (1.0)
2. `IO80211FamilyLegacy.kext` (1200.12.2b1)
3. `AirPort_RTW88.kext` (2.0.1, xnoah222 — personality `0xC82110EC`/`0xB82110EC` matches this card)
4. `Kernel → Block`: `com.apple.iokit.IOSkywalkFamily`, `Exclude`, MinKernel `23.0.0`,
   MaxKernel `25.99.99` — the native Skywalk must be blocked so the shipped one loads.

`AMFIPass.kext` only needs Lilu and can sit anywhere after it; `SecureBootModel = Disabled` and
`csr-active-config = 03080000` are required as usual. `AirportRTW.kext` (senmiko lineage) ships
**disabled** as a fallback — never enable both Wi-Fi drivers at once.

> Why the earlier EFIs had no Wi-Fi at all: they blocked native `IOSkywalkFamily` **without**
> shipping a replacement, and `AirportRTW 2.3.3` had no legacy stack. Blocking without replacing is
> a dead end on Sequoia.

Limits that remain: AWDL/AirDrop is not there yet (upstream AWDL/P2P is still experimental — see
roadmap #3), WPA3 only partial, and after a Deep-Idle sleep the driver does not re-initialise the
radio (see roadmap #4).

### Bluetooth — RTL8821C combo `0BDA:C829`

Two things, both mandatory. With only one of them the controller rises on USB/HCI but the
Bluetooth pane never finishes turning On:

1. **Kext order** — `BlueToolFixup.kext` must be loaded **before** `RealtekBluetoothFirmware.kext`
   in `Kernel → Add`.
2. **NVRAM keys** in `NVRAM → 7C436110-AB2A-4BBB-A880-FE41995C9F82 → Add`:
   - `bluetoothExternalDongleFailed` = `00` (data, 1 byte)
   - `bluetoothInternalControllerInfo` = `0000000000000000000000000000` (data, 14 bytes)

   Deleting those keys (`NVRAM → Delete`) without writing values is **not** enough — the controller
   is never marked OK and `bluetoothd` stalls.

What is *not* the problem (verified): the firmware and config blobs for the 8821C are already
embedded in `RealtekBluetoothFirmware 1.0.2` (`rtl8821c_fw.bin`, `rtl8821c_config.bin`), the USB
port is already mapped as *Internal* (255, port `0x0A` / HS10) and the device ID `0bda:c829` has a
personality. Check with `system_profiler SPBluetoothDataType`; if it is on, pairing works.

Caveat for the future: `BlueToolFixup 2.7.2` is old and has an open upstream report about certain
chipsets on Ventura and newer — if Bluetooth breaks again after a macOS update, look there first.

## What works / known limits

Tested on **Sequoia 15.8.3** on this machine (2026-12-02) unless stated otherwise; Monterey rows are
historical.

| Feature | State |
|---|---|
| Graphics acceleration (Metal) via WhateverXe | ✅ Sequoia 15.8.3 — WhateverXe **0.8.6** + Graphics **0.4.5**, `Metal 2`, VRAM 1536 MB, 1920×1080@60. Tahoe pending |
| Brightness slider | ✅ after the **PNLF `_UID = 0x13 (19)` fix** — WhateverXe only installs a backlight profile when PNLF `_UID` is 19 (`XeBacklightProfile::eligible()`); upstream issue #211 |
| Fn brightness keys | ⚠️ **untested after a correction**: `BrightnessKeys 1.0.4` is enabled in these EFIs and its source shows it *does* handle the ACPI video-extension notifications `Notify(LCD, 0x86/0x87)` — the earlier "scan codes only" claim was wrong. Dell sends those notifications through `_Q66 → NEVT → SMIE → SMEE → EV6 → BRT6`. Worth one test before declaring it impossible. Fn volume/mute work (HID consumer keys) |
| Audio (internal speakers) | ✅ AppleALC layout-id 13 (user-confirmed setting) |
| Wi-Fi | ✅ Sequoia 15.8.3 — `AirPort_RTW88 2.0.1` (xnoah222) + `IO80211FamilyLegacy 1200.12.2b1` + `IOSkywalkFamily 1.0`, native AirPort interface, WPA2 fine, WPA3 partial. **AWDL/AirDrop: not yet** — the driver's AWDL/P2P code is still experimental upstream (some Realtek cards are reported working on **Tahoe only**; not this one yet, see roadmap #3). `AirportRTW 2.3.3` ships disabled as a fallback |
| Bluetooth | ✅ Sequoia 15.8.3 — Realtek `0BDA:C829` combo. Needs **two** things: `BlueToolFixup` loaded **before** `RealtekBluetoothFirmware`, and the NVRAM keys below. Controller turns On, scans and pairs |
| USB tethering (HoRNDIS) | ✅ proven in recovery (Monterey era); **HoRNDIS on Tahoe untested** — `kpi.unsupported=15.0` may be rejected on Darwin 25 |
| Sleep / Deep Idle | ⚠️ experimental — `SSDT-DEEPIDLE` + `S0ixStandby 0.6.7` make macOS enter *Deep Idle* sleep (type 7) and wake in ~0.5 s, but the package likely never reaches S0ix (fan keeps spinning, SLP_S0 not yet measured) and **Wi-Fi does not come back after wake** (interface On, zero networks — needs a reboot). Not shipped in these EFIs |
| NVMeFix | ❌ deliberately disabled — caused `IONVMeController` hang on this machine |

## Roadmap

Open work, in the order it will be tackled. Each item states what blocks it today, the concrete
first step, and the definition of done — no dates are promised. Items move to
*What works* only after a reproducible test on this exact hardware.

| # | Goal | Today | Blocker | Effort |
|---|---|---|---|---|
| 1 | Bluetooth on | ✅ **done** (Sequoia 15.8.3, 2026-12-02) | was: kext order + missing NVRAM keys | — |
| 2 | Fn brightness keys | Slider works; keys untested with the corrected `BrightnessKeys` understanding | needs one real test (see below) | S |
| 3 | AirDrop / Handoff | Not yet — AWDL/P2P in the driver is still experimental upstream | AWDL not implemented in released builds; some Realtek cards already do it on Tahoe only | M |
| 4 | Sleep / wake | Deep Idle enters/wakes, but Wi-Fi dies after wake | TGL package never reaches S0ix; RTW88 driver does not re-init | L |

### 1. Bluetooth (Realtek `0BDA:C829`) — solved ✅

- **Was:** the USB device enumerated on its internal port and HCI came up, but `bluetoothd` spun and
  never finished powering the controller On. Nothing paired, no BLE.
- **Root cause (found 2026-12-02):** two configuration details, not a missing kext —
  `BlueToolFixup` was loaded *after* `RealtekBluetoothFirmware`, and the two NVRAM keys were only
  deleted, never written. Full recipe: see
  [Wi-Fi and Bluetooth](#wi-fi-and-bluetooth-what-actually-made-them-work-sequoia-1583).
- **Verified:** controller turns On in `system_profiler SPBluetoothDataType`, devices are found.
- **Still open:** AirDrop needs BLE *and* AWDL; the Wi-Fi driver has no AWDL, so #3 still needs a
  card swap.

### 2. Fn brightness keys

- **Today:** the menu-bar/Control-Center slider works (PNLF `_UID 19` fix). The Fn keys are
  **untested**, not proven impossible.
- **Correction (2026-12-02):** the earlier note here was wrong. `BrightnessKeys` does **not** only
  react to F14/F15 — its source registers an ACPI device-notification handler on the panel device
  (found by `_ADR 0x0400`) and turns `Notify(LCD, 0x86/0x87)` into a brightness key event. This
  machine's DSDT matches that pattern exactly: `Device (LCD)` under `\_SB.PC00.GFX0` with
  `_ADR 0x0400`, `_BCL`/`_BCM`, and `BRT6` emitting `Notify(LCD, 0x86)` / `Notify(LCD, 0x87)`,
  reached via `_Q66 → NEVT → SMIE → SMEE → EV6 → BRT6`. `BrightnessKeys 1.0.4` is already enabled
  in all EFIs here.
- **Next step (cheap):** boot Sequoia, press Fn+F11/F12 (this Dell maps brightness there; Fn+F1/F2
  may also work) and watch the slider/OSD. Then
  `log show --last 2m --predicate 'eventMessage CONTAINS "brkeys"'` with a DEBUG
  `BrightnessKeys` build to see whether the handler fires.
- **Important:** the DSDT has **no** `PNLF` device of its own (only an unrelated 16-bit field named
  `PNLF`), so "use the Dell PNLF" is not an option — the injected ACDT `SSDT-PNLF` with
  `_UID 0x13` stays, it is what makes the slider work under WhateverXe.
- **Done when:** Fn+F11/F12 change brightness and the slider stays in sync.
- **Fallback:** current state; the slider and `brightness` CLI cover daily use.

### 3. AirDrop / Handoff / Continuity

- **Today:** not working yet — but this is **not a dead end on this card**. AWDL is not implemented
  in the released driver builds; the AWDL/P2P code in `AirPort_RTW88` is still experimental and
  under active development by the driver author. Some Realtek cards are already reported to do
  **AWDL/AirDrop on Tahoe only**, and the plan for this machine is to add AWDL/AirDrop here once a
  build supports it (the driver already supports Tahoe 26.x).
- **Root cause of the current gap:** AirDrop needs **AWDL** (Wi-Fi peer-to-peer) plus **BLE**
  (Bluetooth). Bluetooth on this machine is solved (#1); the missing half is AWDL in the Realtek
  driver — plain 802.11 data connections are not enough.
- **Plan:** track upstream `AirPort_RTW88` releases (and the Realtek-AirPort-Family releases), test
  new builds on Tahoe when available, and report results. Keep Bluetooth working so the BLE half is
  ready.
- **Alternative today:** a card swap — M.2 2230 with a natively supported Broadcom (e.g. BCM94360NG /
  DW1560) gives AirDrop, Handoff, Continuity and Apple Watch unlock with no kext at all; check first
  that BIOS/Secure Boot does not whitelist the slot.
- **Interim:** USB tethering / SMB for file transfer; `AirPort_RTW88 2.0.1` for internet.
- **Done when:** AirDrop works laptop ↔ iPhone and Handoff clipboard works.

### 4. Sleep / wake

- **Today (tested 2026-12-02 on Sequoia 15.8.3):** with `SSDT-DEEPIDLE` + `S0ixStandby 0.6.7`
  (labrouss) and `pmset -a hibernatemode 0 standby 0 powernap 0 tcpkeepalive 0`, macOS **does**
  enter Deep Idle sleep: `IOPMDeepIdleSupported = Yes`, `IOPMSystemSleepType = 7`, and
  `pmset -g log` shows `Wake … from Deep Idle` with `WakeTime: 0.508 sec`.
- **But it is not a real sleep yet:** the fan keeps running (the package likely never reaches
  S0ix — SLP_S0 has not been measured yet), and **Wi-Fi does not come back after wake**: the
  interface stays On but scans return zero networks until a reboot. `AirPort_RTW88` does not
  re-initialise the radio after the power transition (upstream only documents Intel
  `AirportItlwm` reconnecting after wake).
- **Diagnosis on this machine:** no sleep assertions block it (`PreventUserIdleSystemSleep = 0`)
  and the DSDT has a real `PDS0`-style `LPS0` device (`_CID PNP0D80`), so the missing piece was
  exactly the Darwin-side `\_SB.LPS0` / `\_GPE.LXEN` methods that `SSDT-DEEPIDLE` provides
  (they are methods, not a second device — no conflict with the firmware's PEPD).
- **Next steps:** measure `S0ix (SLP_S0)` (`s0ix-status.sh` / `s0ix-test.sh sleep 120`) and read
  `Last SLP_S0 blockers at halt`; the usual Tiger Lake blockers are the ISH (`-s0ixishpm`), the
  HD Audio controller (`-s0ixhdapm`) and driver-less PCI devices (`-s0ixd3`). Then attack the
  Wi-Fi-after-wake problem (reload the driver, or accept reboot).
- **Shipping note:** the EFIs released here do **not** include `SSDT-DEEPIDLE`/`S0ixStandby` —
  sleep is opt-in and experimental.
- **Risk:** on 4 GB a truncated hibernation image can corrupt the APFS volume; `hibernatemode 0`
  (no hibernation image) avoids that and is what S0ixStandby expects.

### How to help

Open an Issue with the `log show` excerpt and the exact EFI variant you booted. Reports from the twin
hardware (Samsung NP550XDA, same i3-1115G4 / `0x9A78`) are welcome too.

## Install outline (recovery method, 16 GB stick)

1. Format a USB (≥16 GB) **FAT32** (GPT).
2. Copy the unzipped EFI folder (`EFI-Sequoia-MBP164/EFI` for Sequoia, `EFI-Tahoe/EFI` for Tahoe)
   to the USB root — the release ZIPs have the folder name as their top level, so do not extract
   one level too deep.
3. Get the recovery folder `com.apple.recovery.boot/` (BaseSystem.dmg + chunklist) — download with
   [macrecovery](https://github.com/acidanthera/OpenCorePkg/tree/master/Utilities/macrecovery)
   (`python3 macrecovery.py -b Mac-7BA5B2D9E42DDD94 -m 00000000000000000 -os latest download` for
   Sequoia, `Mac-CFF7D910A743CAAF` for Tahoe) or build it from the full `InstallAssistant.pkg`,
   and copy the folder to the USB root next to `EFI/`.
4. Keep `WhateverXe-Graphics-*.pkg` somewhere reachable (second USB / HDD) for post-install —
   **0.4.5 for WhateverXe 0.8.6**, 0.4.4 for 0.8.3. They must match.

**Install**

5. Boot → **F12** → USB → OpenCore picker → `com.apple.recovery.boot` (macOS Base System).
6. In recovery: connect **USB tethering** (HoRNDIS) or Wi-Fi if it comes up → Utilities → Terminal.
7. Identify disks: `diskutil list` (internal NVMe = 238 GB; the Linux `nvme0n1p4` is the APFS
   container on that disk). Erase that container from Disk Utility, or
   `diskutil apfs deleteContainer` + re-create — **never touch the Windows/Fedora slices**.
8. Run the installer you have (recommended: install `InstallAssistant.pkg` on an existing macOS with
   `installer -pkg … -target /`, get `/Applications/Install macOS Sequoia.app`, then
   `startosinstall --volume /Volumes/<target> --agreetolicense`), **or** use *Reinstall macOS*
   online (the version served depends on Apple's recovery catalog: 15.6.1 for Sequoia, 26.6.2 for
   Tahoe on the tested board-ids).
9. After first boot → install `WhateverXe-Graphics-0.4.5.pkg` → restart. Verify with
   `system_profiler SPDisplaysDataType` (VRAM, `Metal 2`).
10. Wi-Fi and Bluetooth are already configured in the EFI; verify with
    `system_profiler SPAirPortDataType` and `system_profiler SPBluetoothDataType`. If Bluetooth is
    still Off, re-check the two-step recipe above.
11. When everything is stable, move the EFI to the internal ESP (`nvme0n1p1`): add `EFI/OC` +
    `EFI/BOOT` alongside `EFI/fedora` and `EFI/Microsoft` (do not overwrite them; back up the
    existing `BOOTx64.efi`). Chainloading OpenCore from GRUB is **not recommended** (NVRAM
    emulation issues). Booting from the USB stick is fine if you prefer — that is what this
    machine does today.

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
- [AirPort_RTW88](https://github.com/xnoah222/AirPort_RTW88) /
  [Realtek-AirPort-Family](https://github.com/xnoah222/Realtek-AirPort-Family) (xnoah222) — the
  Realtek Wi-Fi driver + legacy stack that works on Sequoia here, and
  [AirportRTW](https://github.com/souissiak1-maker/AirportRTW) (senmiko lineage) — kept as the
  disabled fallback.
- [S0ixStandby](https://github.com/labrouss/S0ixStandby) by labrouss — Deep Idle (S0ix) sleep on
  Intel laptops; used to find out where sleep stops on this machine (not shipped in the EFIs).
- [RealtekBluetoothFirmware](https://github.com/thegwchr/RealtekBluetoothFirmware) by thegwchr —
  firmware upload for the Realtek BT combo; the working configuration (order + NVRAM) is documented
  above.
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
