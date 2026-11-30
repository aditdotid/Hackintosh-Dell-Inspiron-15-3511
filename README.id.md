# macOS Tahoe 26 / Sequoia 15 — Dell Inspiron 15 3511 (i3-1115G4, Intel UHD 8086:9A78)

EFI OpenCore + kit recovery untuk **Dell Inspiron 15 3511** (Tiger Lake-UP3 i3-1115G4, 2C/4T,
Intel UHD Graphics `8086:9A78` 48 EU, tanpa GPU diskrit), disusun sambil menjalani seluruh
prosesnya di mesin aslinya — Monterey → persiapan Sequoia → Tahoe.

> **Status**: EFI sudah diuji boot di Monterey dengan stack grafis yang sama (WhateverXe +
> AMFIAnchor + perbaikan PNLF); **Tahoe 26.7.3 belum terpasang** — repositori ini titik awalnya.
> Laporkan hasil Anda di Issues.

## Riwayat proyek

Repositori ini dimulai sebagai EFI **Monterey 12.7.6** untuk laptop ini (lihat
[`docs/README-monterey.md`](docs/README-monterey.md) — panduan dwibahasa asli, folder
`EFI-Dell-3511-Monterey/` dan `efi-dell-3511-xe/`, plus `build-efi.py` dan `fix-exitbs.py`
yang terverifikasi). Monterey tetap terbukti jalan di mesin ini dengan stack WhateverXe
dan perbaikan PNLF `_UID 19`.

Fokus sekarang adalah **Tahoe 26.7.x** (dengan Sequoia 15.8.x sebagai fallback
terdokumentasi), memakai basis terbukti yang sama yang diperbarui untuk Darwin 25
(WhateverXe 0.8.6 + Graphics 0.4.5, SMBIOS MacBookPro16,4).

## Hardware (terverifikasi dari mesin)

| Komponen | Nilai |
|---|---|
| Laptop | Dell Inspiron 15 3511, BIOS 1.48.0 (UEFI, Secure Boot mati, Above 4G nyala) |
| CPU | Intel Core i3-1115G4 (Tiger Lake-UP3, 2C/4T) |
| iGPU | Intel UHD Graphics G4 `8086:9A78` (48 EU), `PciRoot(0x0)/Pci(0x2,0x0)`, ACPI `\_SB.PC00.GFX0` |
| Layar | AUO4199 eDP 1920×1080 (60 Hz) |
| Audio | Realtek ALC3204 `10EC:0236` (HDEF, AppleALC **layout-id 13**) |
| Wi-Fi | Realtek RTL8821CE `10EC:C821` (PCIe) |
| Bluetooth | Realtek `0BDA:C829` (USB, port internal via USBMap) |
| Input | Keyboard PS/2 (VoodooPS2), touchpad I2C HID `27C6:0D43` (fallback PS/2 jalan; I2C belum tuntas) |
| Penyimpanan | NVMe Lexar NM620 256 GB + SATA WDC WD5000LPCX |
| RAM | 4 GB single-channel (DIMM B) — installer lambat, 8 GB disarankan |
| Catatan BIOS | Tidak ada toggle CFG Lock (perlu quirk), VT-d nyala (DisableIoMapper), tidak ada opsi Fastboot, mode AHCI/NVMe |

Laporan hardware lengkap: [`docs/hardware-report.json`](docs/hardware-report.json)

## Struktur repositori

| Path | Isi |
|---|---|
| [`EFI-Tahoe/`](EFI-Tahoe/) | EFI untuk **macOS Tahoe 26.7.x** — WhateverXe **0.8.6** + AMFIAnchor 0.1.2 + AMFIPass 1.4.1, SMBIOS **MacBookPro16,4** |
| [`EFI-Sequoia/`](EFI-Sequoia/) | EFI untuk **macOS Sequoia 15.8.x** — WhateverXe **0.8.3**, SMBIOS **MacBookAir9,1** (terbukti di mesin ini) |
| [`EFI-Sequoia-MBP164/`](EFI-Sequoia-MBP164/) | Sama dengan EFI-Sequoia tetapi SMBIOS **MacBookPro16,4** — pakai bila ingin satu identitas Apple untuk Tahoe & Sequoia |
| `EFI-Tahoe.zip` (release asset) | EFI Tahoe only (no recovery) — SMBIOS blank |
| `EFI-Sequoia.zip` (release asset) | EFI Sequoia only (no recovery) — SMBIOS blank |
| `EFI-Sequoia-MBP164.zip` (release asset) | EFI Sequoia with MBP16,4 identity (no recovery) — SMBIOS blank |
| [`docs/hardware-report.json`](docs/hardware-report.json) | Dump hardware terverifikasi mesin ini |

## Kebijakan SMBIOS

Semua folder EFI di repositori ini dikirim dengan **serial/MLB kosong dan UUID/ROM nol**
(`SystemUUID = 00000000-…-000000000000`, `ROM = 00…00`). Model (`MacBookPro16,4` /
`MacBookAir9,1`) adalah bagian konfigurasi dan tetap dipertahankan.

**Anda wajib membuat identitas sendiri** dengan [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS)
lalu mengisi `PlatformInfo → Generic → SystemSerialNumber, MLB, SystemUUID, ROM` sebelum boot
dengan layanan Apple. Jangan pernah mempublikasikan config yang sudah terisi.

## Yang jalan / batasan (Monterey, stack sama)

| Fitur | Status |
|---|---|
| Akselerasi grafis (Metal) via WhateverXe | ✅ (Monterey; Tahoe belum) |
| Slider brightness | ✅ setelah **perbaikan PNLF `_UID = 0x13 (19)`** — WhateverXe hanya memasang profil backlight bila PNLF `_UID` 19 (`XeBacklightProfile::eligible()`); issue upstream #211 |
| Tombol Fn brightness | ❌ batasan mesin: Dell mengirimnya lewat ACPI `Notify(LCD, 0x86/0x87)` (EC → `NEVT → SMIE → SMEE → EV6 → BRT6`), macOS hanya mendengar scan code F14/F15; Fn volume/mute jalan (HID consumer key) |
| Audio (speaker internal) | ✅ AppleALC layout-id 13 (setting pilihan Anda) |
| Wi-Fi | AirportRTW — terbukti di Monterey; **Darwin 25 belum diuji**. Opsi ke depan yang disarankan: `AirPort_RTW88 2.0.1` (xnoah222, Ventura→Tahoe, menyertakan "Legacy Stack" `IO80211FamilyLegacy` + `IOSkywalkFamily` + AMFIPass) |
| Bluetooth | ❌ HCI naik tapi `bluetoothd` tidak pernah selesai On (Monterey); perlu investigasi |
| Tethering USB (HoRNDIS) | ✅ terbukti di recovery (era Monterey); **HoRNDIS di Tahoe belum diuji** — `kpi.unsupported=15.0` bisa ditolak di Darwin 25 |
| Sleep/wake | ❌ belum dicoba (sengaja: grafis dulu) |
| NVMeFix | ❌ sengaja dimatikan — menyebabkan hang `IONVMeController` di mesin ini |

## Roadmap

Pekerjaan yang masih terbuka, sesuai urutan pengerjaan. Tiap butir menyebut apa yang menahan hari ini,
langkah pertama yang konkret, dan definisi selesainya — tidak ada janji tanggal. Sebuah butir baru
pindah ke tabel *Yang jalan* setelah lolos uji yang bisa diulang di mesin ini.

| # | Target | Hari ini | Penahan | Bobot |
|---|---|---|---|---|
| 1 | Bluetooth nyala | HCI naik, `bluetoothd` tidak pernah selesai On | Firmware combo Realtek / cakupan `BlueToolFixup` di Darwin 25 | M |
| 2 | Tombol Fn brightness | Mati (slider jalan) | Dell memakai ACPI notify, bukan scan code | L |
| 3 | AirDrop / Handoff | Tidak mungkin dengan kartu ini | Tidak ada AWDL di AirportRTW/RTW88, Bluetooth mati | ganti hardware |
| 4 | Sleep / wake | Belum pernah dicoba | Tiger Lake + stack Xe + 4 GB; resep upstream belum diuji di sini | M |

### 1. Bluetooth (`0BDA:C829` Realtek)

- **Hari ini:** device USB terdeteksi di port internal dan HCI naik, tetapi `bluetoothd` berputar dan
  tidak pernah menyelesaikan power-on controller. Tidak ada pairing, tidak ada BLE.
- **Akar masalah:** belum terbukti. Kandidat: upload firmware combo 8821C
  (`RealtekBluetoothFirmware 1.0.2`), `BlueToolFixup 2.7.2` belum mencakup Darwin 25, atau tipe port
  di `USBMap.kext` (harus *Internal*, 255).
- **Langkah pertama:** `log show --last 5m --predicate 'process == "bluetoothd" OR subsystem == "com.apple.bluetooth"'`
  dan `system_profiler SPBluetoothDataType` — cari baris firmware-download atau HCI timeout.
- **Selesai bila:** menu Bluetooth bisa On, mouse/keyboard BT terpasang dan tetap jalan setelah reboot.
- **Catatan:** Bluetooth juga syarat penemuan BLE untuk AirDrop, jadi #1 menahan #3.

### 2. Tombol Fn brightness

- **Hari ini:** Fn+F11/F12 tidak berefek; slider menu bar/Control Center jalan (fix PNLF `_UID 19`).
- **Akar masalah (terverifikasi):** EC Dell mengirim `Notify(LCD, 0x86/0x87)` lewat
  `_Q66 → NEVT → SMIE → SMEE → EV6 → BRT6` — notifikasi ACPI, bukan scan code keyboard.
  `BrightnessKeys` hanya bereaksi pada F14/F15, dan alat remap tidak pernah melihat tekanannya.
- **Rencana:** dua jalur berurutan — (a) cek apakah event EC bisa diamati dari userspace
  (observer `IOService` kecil) lalu atur brightness lewat `IODisplaySetFloatParameter`;
  (b) bila tidak bisa diamati, SSDT yang mencegat `_Q66` adalah satu-satunya jalan tersisa dan
  kemungkinan besar buntu — kalau begitu, ini tetap tercatat sebagai batasan mesin.
- **Selesai bila:** Fn+F11/F12 mengubah brightness dan slider tetap sinkron.
- **Cadangan:** kondisi sekarang; slider dan CLI `brightness` cukup untuk pemakaian harian.

### 3. AirDrop / Handoff / Continuity

- **Hari ini:** tidak tersedia, dan tidak ada kext yang bisa menambahkannya di kartu ini.
- **Akar masalah:** AirDrop butuh **AWDL** (Wi-Fi peer-to-peer) plus **BLE** (Bluetooth). AirportRTW
  dan AirPort_RTW88 adalah driver data 802.11 biasa — tanpa AWDL, tanpa AirDrop, tanpa AirPlay ke Mac.
  Ditambah Bluetooth masih mati (#1).
- **Rencana:** jalan yang bisa diandalkan adalah ganti kartu — slot M.2 2230 dengan Broadcom yang
  didukung native (mis. BCM94360NG / DW1560) memberi AirDrop, Handoff, Continuity, dan unlock Apple
  Watch tanpa kext sama sekali. Cek dulu BIOS/Secure Boot tidak memakai whitelist slot.
- **Sementara:** tethering USB / SMB untuk pindah berkas; `AirPort_RTW88 2.0.1` kalau hanya butuh internet.
- **Selesai bila:** AirDrop laptop ↔ iPhone jalan dan clipboard Handoff jalan.

### 4. Sleep / wake

- **Hari ini:** sengaja belum dicoba — grafis dulu. Belum ada uji sleep di Sequoia maupun Tahoe.
- **Akar masalah:** Tiger Lake + WhateverXe + 4 GB. Sleep di TGL butuh jalur display-wake dibenahi
  atau panel kembali hitam; hibernasi juga butuh image memori yang muat di RAM 4 GB.
- **Rencana (issue upstream WhateverXe #199):** HibernationFixup 1.5.4, `ReservedMemory 0x8B000`,
  `hibernatemode 25`, boot-args `-nodisplaysleepDC6 -noDC9 dc6config=0`,
  `PowerTimeoutKernelPanic=false`, patch GPRW→XPRW aktif, cek RTC (`RTCMemoryFixup` sudah ada di EFI).
- **Selesai bila:** 10 kali `pmset sleepnow` manual — layar kembali, tanpa panic, USB dan Wi-Fi pulih,
  `pmset -g log` menunjukkan pasangan Sleep/Wake yang bersih.
- **Risiko:** di RAM 4 GB, image hibernasi yang terpotong bisa merusak volume APFS — siapkan USB
  Sequoia yang bootable dan backup baru sebelum mulai.

### Cara membantu

Buka Issue berisi kutipan `log show` dan varian EFI yang Anda boot. Laporan dari hardware kembar
(Samsung NP550XDA, i3-1115G4 / `0x9A78` sama) juga diterima.

## Garis besar instalasi (Tahoe, metode recovery)

1. Format USB (≥16 GB) **FAT32**.
2. Salin isi `EFI-Tahoe.zip` yang sudah diekstrak (folder `EFI/`) ke root USB.
3. Siapkan folder recovery Tahoe `com.apple.recovery.boot/` (BaseSystem.dmg + chunklist) —
   unduh dengan [macrecovery](https://github.com/acidanthera/OpenCorePkg/tree/master/Utilities/macrecovery)
   (`python3 macrecovery.py -b Mac-CFF7D910A743CAAF -m 00000000000000000 -os latest download`,
   memberi Tahoe 26.6.2) atau bangun dari `InstallAssistant.pkg` penuh, lalu salin foldernya
   ke root USB di samping `EFI/`.
4. Simpan `WhateverXe-Graphics-0.4.5.pkg` di tempat yang terjangkau (USB kedua / HDD) untuk
   dipasang setelah instalasi.
2. Boot → **F12** → USB → picker OpenCore → `com.apple.recovery.boot` (macOS Base System).
3. Di recovery: sambungkan **tethering USB** (HoRNDIS) atau Wi-Fi kalau kext Anda jalan → Utilities → Terminal.
4. Identifikasi disk: `diskutil list` (NVMe internal = 238 GB; target `nvme0n1p4` di Linux =
   volume APFS di disk itu).
5. Jalankan installer Tahoe yang sudah Anda miliki (disarankan: pasang `InstallAssistant.pkg`
   dengan `installer -pkg … -target /` di macOS yang ada, dapatkan
   `/Applications/Install macOS Tahoe.app`, lalu
   `startosinstall --volume /Volumes/<target> --agreetolicense`), **atau** pakai Reinstall macOS
   online (versi mengikuti katalog recovery Apple — untuk board-id ini **26.6.2**, bukan 26.7.x).
6. Setelah instalasi selesai dan boot pertama ke Tahoe → buka `WhateverXe-Graphics-0.4.5.pkg` → restart.
7. Saat semua stabil, pindahkan `EFI-Tahoe/EFI` ke ESP internal (`nvme0n1p1`): tambahkan
   `EFI/OC` + `EFI/BOOT` di samping `EFI/fedora` dan `EFI/Microsoft` (jangan menimpa keduanya).
   Chainload OpenCore dari GRUB **tidak disarankan** (masalah emulasi NVRAM).

### Peringatan ukuran USB

`createinstallmedia` gagal pada flashdisk 16 GB: *"not large enough … an additional 1.76 GB is
needed."* Pakai **≥32 GB** bila ingin USB installer `createinstallmedia` penuh. Metode recovery
di atas cukup dengan 16 GB.

## Catatan khusus Tahoe (dari riset upstream)

- WhateverXe **0.8.6** + Graphics **0.4.5** adalah pasangan yang diuji; README: "Tahoe 26.7 or newer".
- Bila eDP internal gelap saat macOS mengambil alih dari boot screen (issue upstream #261,
  0.8.6, laptop Tiger Lake), tambahkan boot-arg **`-wex-tgl-edp-keep`** (bisa menurunkan color depth).
- Pointer tergambar "dotted" saat akselerasi aktif (issue upstream #256 — **perangkat keras
  i3-1115G4 / 0x9A78 yang sama di Samsung NP550XDA**): masih terbuka upstream; workaround: Zoom.
- Untuk sleep di TGL (bila nanti mau): issue upstream #199 mendokumentasikan hibernasi
  (`hibernatemode 25`) + HibernationFixup 1.5.4 + `ReservedMemory` 0x8B000 + boot-args display-wake
  `-nodisplaysleepDC6 -noDC9 dc6config=0`.
- Katalog recovery di server Apple berhenti di 26.6.2 untuk board-id yang diuji — itu tidak
  masalah: recovery hanya kendaraan boot; versi terpasang ditentukan installer yang dijalankan.
- Tahoe adalah **macOS besar terakhir untuk Intel**.

## Kredit

- [WhateverXe](https://github.com/b00t0x/WhateverXe) dan
  [WhateverXe-Graphics](https://github.com/b00t0x/WhateverXe-Graphics) oleh b00t0x — stack grafis
  yang dipakai. Keharusan PNLF `_UID 19` didokumentasikan upstream di issue #211.
- [AMFIAnchor](https://github.com/b00t0x/AMFIAnchor) oleh b00t0x — trust AMFI berbasis anchor untuk
  payload Graphics yang ditandatangani.
- [AirportRTW](https://github.com/souissiak1-maker/AirportRTW) (lineage senmiko) dan
  [AirPort_RTW88](https://github.com/xnoah222/Airport_RTW88) /
  [Realtek-AirPort-Family](https://github.com/xnoah222/Realtek-AirPort-Family) (xnoah222) —
  opsi Wi-Fi Realtek.
- OpenCorePkg, Lilu, VirtualSMC, AppleALC, VoodooPS2, BrightnessKeys, RestrictEvents, ECEnabler,
  CPUFriend, RTCMemoryFixup, BlueToolFixup oleh acidanthera dan kontributor; HoRNDIS oleh jwise.
- USB map dibuat dengan USBToolBox; SMBIOS dibuat dengan GenSMBIOS (identitas dihapus di repo ini).
- Referensi hardware: Samsung NP550XDA (i3-1115G4 / 9A78 identik) dan Dell Inspiron 3520
  (RTL8821CE / 0bda:c829 identik) dari EFI komunitas.

## Lisensi

Konfigurasi EFI menjadi tanggung jawab Anda; setiap kext/driver mempertahankan lisensi upstream
(GPL-2.0 untuk AirportRTW; WhateverXe BSD-3-Clause; lihat masing-masing proyek). Tidak ada
perangkat lunak Apple yang didistribusikan di repositori ini. Aset rilis menunjuk ke server Apple
sendiri untuk recovery; installer `InstallAssistant.pkg` harus diambil dari Apple (lihat
[mrmacintosh.com](https://mrmacintosh.com/macos-tahoe-26-full-installer-database-download-directly-from-apple/)).

English documentation: [`README.md`](README.md)
