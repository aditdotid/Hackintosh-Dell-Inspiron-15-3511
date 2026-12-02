# macOS Tahoe 26 / Sequoia 15 — Dell Inspiron 15 3511 (i3-1115G4, Intel UHD 8086:9A78)

EFI OpenCore + kit recovery untuk **Dell Inspiron 15 3511** (Tiger Lake-UP3 i3-1115G4, 2C/4T,
Intel UHD Graphics `8086:9A78` 48 EU, tanpa GPU diskrit), disusun sambil menjalani seluruh
prosesnya di mesin aslinya — Monterey → persiapan Sequoia → Tahoe.

> **Status (2026-12-02)**: **macOS Sequoia 15.8.3 sudah terpasang dan jalan di mesin ini** —
> WhateverXe 0.8.6 + Graphics 0.4.5 (Metal 2, VRAM 1536 MB), **Wi-Fi jalan**
> (`AirPort_RTW88 2.0.1` + `IO80211FamilyLegacy 1200.12.2b1` + `IOSkywalkFamily 1.0`) dan
> **Bluetooth jalan** (combo Realtek — resep dua langkahnya ada di bawah). Tahoe 26.7.3 **belum**
> terpasang. Sleep/Deep Idle masih eksperimental dan saat ini membuat Wi-Fi mati setelah wake.
> Laporkan hasil Anda di Issues.

## Riwayat proyek

Repositori ini dimulai sebagai EFI **Monterey 12.7.6** untuk laptop ini (lihat
[`docs/README-monterey.md`](docs/README-monterey.md) — panduan dwibahasa asli, folder
`EFI-Dell-3511-Monterey/` dan `efi-dell-3511-xe/`, plus `build-efi.py` dan `fix-exitbs.py`
yang terverifikasi). Monterey tetap terbukti jalan di mesin ini dengan stack WhateverXe
dan perbaikan PNLF `_UID 19`.

Fokus sekarang adalah **Tahoe 26.7.x**, dengan **Sequoia 15.8.3 terpasang di mesin asli pada
2026-12-02** sebagai bukti stack Darwin 24: WhateverXe 0.8.6 + Graphics 0.4.5 (pasangan yang diuji),
SMBIOS MacBookPro16,4, plus perbaikan Wi-Fi dan Bluetooth yang dijelaskan di bawah. Karena itu EFI
Sequoia di repositori ini memakai pasangan WEX 0.8.6 / Graphics 0.4.5, bukan lagi 0.8.3 / 0.4.4.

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
| [`EFI-Tahoe/`](EFI-Tahoe/) | EFI untuk **macOS Tahoe 26.7.x** — WhateverXe **0.8.6**, SMBIOS **MacBookPro16,4**; perbaikan Wi-Fi/BT diterapkan dengan analogi (belum diuji di Tahoe) |
| [`EFI-Sequoia/`](EFI-Sequoia/) | EFI untuk **macOS Sequoia 15.8.x** — WhateverXe **0.8.6**, SMBIOS **MacBookAir9,1** (identitas lama, stack sama) |
| [`EFI-Sequoia-MBP164/`](EFI-Sequoia-MBP164/) | **EFI Sequoia yang disarankan** — sama seperti di atas dengan SMBIOS **MacBookPro16,4**; folder inilah yang mem-boot Sequoia 15.8.3 di mesin asli |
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

## Wi-Fi dan Bluetooth: apa yang benar-benar membuatnya hidup (Sequoia 15.8.3)

Kedua kartu ini Realtek dan keduanya butuh lebih dari sekadar "tambahkan kext". Ini konfigurasi
persis yang hidup di mesin asli pada 2026-12-02, dan inilah isi folder EFI di repositori ini.

### Wi-Fi — RTL8821CE `10EC:C821`

Tiga kext, urutan ini di `Kernel → Add`, plus satu entri blocklist:

1. `IOSkywalkFamily.kext` (1.0)
2. `IO80211FamilyLegacy.kext` (1200.12.2b1)
3. `AirPort_RTW88.kext` (2.0.1, xnoah222 — personality `0xC82110EC`/`0xB82110EC` cocok dengan kartu ini)
4. `Kernel → Block`: `com.apple.iokit.IOSkywalkFamily`, `Exclude`, MinKernel `23.0.0`,
   MaxKernel `25.99.99` — Skywalk bawaan macOS harus diblok agar versi yang disertakan yang dimuat.

`AMFIPass.kext` hanya butuh Lilu dan boleh di mana saja setelahnya; `SecureBootModel = Disabled`
dan `csr-active-config = 03080000` wajib seperti biasa. `AirportRTW.kext` (lineage senmiko) dikirim
**mati** sebagai cadangan — jangan pernah mengaktifkan dua driver Wi-Fi sekaligus.

> Kenapa EFI sebelumnya tidak punya Wi-Fi sama sekali: `IOSkywalkFamily` bawaan **diblok tanpa
> menyertakan penggantinya**, dan `AirportRTW 2.3.3` tidak membawa legacy stack. Memblok tanpa
> mengganti = jalan buntu di Sequoia.

Batasan yang tersisa: AWDL/AirDrop belum ada (AWDL/P2P di upstream masih eksperimental — lihat
roadmap #3), WPA3 baru parsial, dan setelah sleep Deep Idle driver tidak meng-inisialisasi ulang
radio (lihat roadmap #4).

### Bluetooth — combo RTL8821C `0BDA:C829`

Dua hal, keduanya wajib. Dengan hanya satu, controller naik di USB/HCI tapi panel Bluetooth tidak
pernah selesai On:

1. **Urutan kext** — `BlueToolFixup.kext` harus dimuat **sebelum** `RealtekBluetoothFirmware.kext`
   di `Kernel → Add`.
2. **Key NVRAM** di `NVRAM → 7C436110-AB2A-4BBB-A880-FE41995C9F82 → Add`:
   - `bluetoothExternalDongleFailed` = `00` (data, 1 byte)
   - `bluetoothInternalControllerInfo` = `0000000000000000000000000000` (data, 14 byte)

   Hanya menghapus kedua key itu (`NVRAM → Delete`) **tidak cukup** — controller tidak pernah
   ditandai OK dan `bluetoothd` berhenti di tengah.

Yang **bukan** penyebab (sudah diperiksa): firmware dan config 8821C sudah tertanam di
`RealtekBluetoothFirmware 1.0.2` (`rtl8821c_fw.bin`, `rtl8821c_config.bin`), port USB sudah
dipetakan sebagai *Internal* (255, port `0x0A` / HS10), dan device `0bda:c829` punya personality.
Cek dengan `system_profiler SPBluetoothDataType`; kalau sudah On, pairing jalan.

Catatan untuk nanti: `BlueToolFixup 2.7.2` sudah tua dan ada laporan upstream terbuka soal
chipset tertentu di Ventura ke atas — kalau Bluetooth rusak lagi setelah update macOS, cek itu dulu.

## Yang jalan / batasan

Diuji di **Sequoia 15.8.3** pada mesin ini (2026-12-02) kecuali disebut lain; baris Monterey bersifat
historis.

| Fitur | Status |
|---|---|
| Akselerasi grafis (Metal) via WhateverXe | ✅ Sequoia 15.8.3 — WhateverXe **0.8.6** + Graphics **0.4.5**, `Metal 2`, VRAM 1536 MB, 1920×1080@60. Tahoe belum |
| Slider brightness | ✅ setelah **perbaikan PNLF `_UID = 0x13 (19)`** — WhateverXe hanya memasang profil backlight bila PNLF `_UID` 19 (`XeBacklightProfile::eligible()`); issue upstream #211 |
| Tombol Fn brightness | ⚠️ **belum diuji setelah koreksi**: `BrightnessKeys 1.0.4` aktif di EFI ini dan sumbernya menunjukkan ia *memang* menangani notifikasi ACPI video-extension `Notify(LCD, 0x86/0x87)` — klaim lama "hanya scan code" ternyata salah. Dell mengirim notifikasi itu lewat `_Q66 → NEVT → SMIE → SMEE → EV6 → BRT6`. Layak satu kali uji sebelum dinyatakan mustahil. Fn volume/mute jalan (HID consumer key) |
| Audio (speaker internal) | ✅ AppleALC layout-id 13 (setting pilihan Anda) |
| Wi-Fi | ✅ Sequoia 15.8.3 — `AirPort_RTW88 2.0.1` (xnoah222) + `IO80211FamilyLegacy 1200.12.2b1` + `IOSkywalkFamily 1.0`, interface AirPort native, WPA2 lancar, WPA3 parsial. **AWDL/AirDrop: belum** — kode AWDL/P2P di driver masih eksperimental di upstream (sebagian kartu Realtek dilaporkan sudah bisa, **hanya di Tahoe**; kartu ini belum, lihat roadmap #3). `AirportRTW 2.3.3` dikirim mati sebagai cadangan |
| Bluetooth | ✅ Sequoia 15.8.3 — combo Realtek `0BDA:C829`. Butuh **dua** hal: `BlueToolFixup` dimuat **sebelum** `RealtekBluetoothFirmware`, dan key NVRAM di atas. Controller bisa On, scan dan pairing jalan |
| Tethering USB (HoRNDIS) | ✅ terbukti di recovery (era Monterey); **HoRNDIS di Tahoe belum diuji** — `kpi.unsupported=15.0` bisa ditolak di Darwin 25 |
| Sleep / Deep Idle | ⚠️ eksperimental — `SSDT-DEEPIDLE` + `S0ixStandby 0.6.7` membuat macOS masuk *Deep Idle* (tipe 7) dan bangun ~0,5 detik, tetapi paket SoC kemungkinan belum benar-benar S0ix (fan tetap muter, SLP_S0 belum diukur) dan **Wi-Fi tidak kembali setelah wake** (interface On, nol jaringan — perlu reboot). Tidak disertakan di EFI rilis |
| NVMeFix | ❌ sengaja dimatikan — menyebabkan hang `IONVMeController` di mesin ini |

## Roadmap

Pekerjaan yang masih terbuka, sesuai urutan pengerjaan. Tiap butir menyebut apa yang menahan hari ini,
langkah pertama yang konkret, dan definisi selesainya — tidak ada janji tanggal. Sebuah butir baru
pindah ke tabel *Yang jalan* setelah lolos uji yang bisa diulang di mesin ini.

| # | Target | Hari ini | Penahan | Bobot |
|---|---|---|---|---|
| 1 | Bluetooth nyala | ✅ **selesai** (Sequoia 15.8.3, 2026-12-02) | dulu: urutan kext + key NVRAM yang hilang | — |
| 2 | Tombol Fn brightness | Slider jalan; tombol belum diuji dengan pemahaman `BrightnessKeys` yang sudah dikoreksi | butuh satu uji nyata (lihat bawah) | S |
| 3 | AirDrop / Handoff | Belum — AWDL/P2P di driver masih eksperimental di upstream | AWDL belum ada di build rilis; sebagian kartu Realtek sudah bisa, hanya di Tahoe | M |
| 4 | Sleep / wake | Deep Idle masuk/bangun, tapi Wi-Fi mati setelah wake | Paket TGL belum mencapai S0ix; driver RTW88 tidak re-init | L |

### 1. Bluetooth (`0BDA:C829` Realtek) — selesai ✅

- **Dulu:** device USB terdeteksi di port internal dan HCI naik, tetapi `bluetoothd` berputar dan
  tidak pernah menyelesaikan power-on controller. Tidak ada pairing, tidak ada BLE.
- **Akar masalah (ketemu 2026-12-02):** dua detail konfigurasi, bukan kext yang kurang —
  `BlueToolFixup` dimuat *setelah* `RealtekBluetoothFirmware`, dan dua key NVRAM hanya dihapus,
  tidak pernah ditulis. Resep lengkap: lihat
  [Wi-Fi dan Bluetooth](#wi-fi-dan-bluetooth-apa-yang-benar-benar-membuatnya-hidup-sequoia-1583).
- **Terbukti:** controller On di `system_profiler SPBluetoothDataType`, device ditemukan.
- **Masih terbuka:** AirDrop butuh BLE *dan* AWDL; driver Wi-Fi ini tidak punya AWDL, jadi #3 tetap
  butuh ganti kartu.

### 2. Tombol Fn brightness

- **Hari ini:** slider menu bar/Control Center jalan (fix PNLF `_UID 19`). Tombol Fn **belum diuji**,
  bukan terbukti mustahil.
- **Koreksi (2026-12-02):** catatan lama di sini salah. `BrightnessKeys` **bukan** hanya bereaksi
  pada F14/F15 — sumbernya mendaftarkan handler notifikasi device ACPI pada device panel (dicari
  lewat `_ADR 0x0400`) dan mengubah `Notify(LCD, 0x86/0x87)` menjadi event tombol kecerahan. DSDT
  mesin ini persis berpola begitu: `Device (LCD)` di `\_SB.PC00.GFX0` dengan `_ADR 0x0400`,
  `_BCL`/`_BCM`, dan `BRT6` yang memancarkan `Notify(LCD, 0x86)` / `Notify(LCD, 0x87)`, dicapai lewat
  `_Q66 → NEVT → SMIE → SMEE → EV6 → BRT6`. `BrightnessKeys 1.0.4` sudah aktif di semua EFI di sini.
- **Langkah berikut (murah):** boot Sequoia, tekan Fn+F11/F12 (Dell ini memetakan kecerahan di situ;
  Fn+F1/F2 mungkin juga), lihat slider/OSD. Lalu
  `log show --last 2m --predicate 'eventMessage CONTAINS "brkeys"'` dengan build DEBUG
  `BrightnessKeys` untuk melihat apakah handler-nya terpanggil.
- **Penting:** DSDT **tidak punya** device `PNLF` sendiri (hanya field 16-bit bernama `PNLF` yang tak
  terkait), jadi "pakai PNLF bawaan Dell" bukan opsi — `SSDT-PNLF` ACDT dengan `_UID 0x13` tetap
  dipakai karena itulah yang membuat slider jalan di bawah WhateverXe.
- **Selesai bila:** Fn+F11/F12 mengubah brightness dan slider tetap sinkron.
- **Cadangan:** kondisi sekarang; slider dan CLI `brightness` cukup untuk pemakaian harian.

### 3. AirDrop / Handoff / Continuity

- **Hari ini:** belum jalan — tetapi ini **bukan jalan buntu di kartu ini**. AWDL belum ada di build
  driver yang dirilis; kode AWDL/P2P di `AirPort_RTW88` masih **eksperimental dan sedang dikembangkan**
  oleh penulis driver. Sebagian kartu Realtek dilaporkan sudah bisa **AWDL/AirDrop hanya di Tahoe**,
  dan rencananya fitur ini ditambahkan di mesin ini begitu ada build yang mendukung (driver-nya sudah
  mendukung Tahoe 26.x).
- **Akar masalah sekarang:** AirDrop butuh **AWDL** (Wi-Fi peer-to-peer) plus **BLE** (Bluetooth).
  Bluetooth di mesin ini sudah selesai (#1); yang kurang tingginya AWDL di driver Realtek — koneksi
  802.11 data biasa tidak cukup.
- **Rencana:** pantau rilis upstream `AirPort_RTW88` (dan Realtek-AirPort-Family), uji build baru di
  Tahoe saat tersedia, dan laporkan hasilnya. Jaga Bluetooth tetap jalan supaya sisi BLE siap.
- **Alternatif hari ini:** ganti kartu — slot M.2 2230 dengan Broadcom yang didukung native
  (mis. BCM94360NG / DW1560) memberi AirDrop, Handoff, Continuity, dan unlock Apple Watch tanpa kext
  sama sekali; cek dulu BIOS/Secure Boot tidak memakai whitelist slot.
- **Sementara:** tethering USB / SMB untuk pindah berkas; `AirPort_RTW88 2.0.1` untuk internet.
- **Selesai bila:** AirDrop laptop ↔ iPhone jalan dan clipboard Handoff jalan.

### 4. Sleep / wake

- **Hari ini (diuji 2026-12-02 di Sequoia 15.8.3):** dengan `SSDT-DEEPIDLE` + `S0ixStandby 0.6.7`
  (labrouss) dan `pmset -a hibernatemode 0 standby 0 powernap 0 tcpkeepalive 0`, macOS **memang**
  masuk Deep Idle: `IOPMDeepIdleSupported = Yes`, `IOPMSystemSleepType = 7`, dan `pmset -g log`
  mencatat `Wake … from Deep Idle` dengan `WakeTime: 0.508 sec`.
- **Tapi belum tidur sungguhan:** fan tetap muter (paket SoC kemungkinan belum mencapai S0ix —
  SLP_S0 belum diukur), dan **Wi-Fi tidak kembali setelah wake**: interface tetap On tapi scan
  menghasilkan nol jaringan sampai reboot. `AirPort_RTW88` tidak meng-inisialisasi ulang radio
  setelah transisi daya (upstream hanya mendokumentasikan `AirportItlwm` Intel yang reconnect).
- **Diagnosa di mesin ini:** tidak ada sleep assertion yang menahan (`PreventUserIdleSystemSleep = 0`)
  dan DSDT punya device `LPS0` asli (`_CID PNP0D80`), jadi yang kurang memang method sisi Darwin
  `\_SB.LPS0` / `\_GPE.LXEN` yang disediakan `SSDT-DEEPIDLE` (bentuknya method, bukan device kedua —
  tidak bentrok dengan PEPD firmware).
- **Langkah berikut:** ukur `S0ix (SLP_S0)` (`s0ix-status.sh` / `s0ix-test.sh sleep 120`) dan baca
  `Last SLP_S0 blockers at halt`; penghalang khas Tiger Lake adalah ISH (`-s0ixishpm`), HD Audio
  (`-s0ixhdapm`), dan device PCI tanpa driver (`-s0ixd3`). Setelah itu baru masalah Wi-Fi setelah wake.
- **Catatan rilis:** EFI di repositori ini **tidak** menyertakan `SSDT-DEEPIDLE`/`S0ixStandby` —
  sleep bersifat opt-in dan eksperimental.
- **Risiko:** di RAM 4 GB, image hibernasi yang terpotong bisa merusak volume APFS; `hibernatemode 0`
  (tanpa image hibernasi) menghindari itu dan itulah yang diharapkan S0ixStandby.

### Cara membantu

Buka Issue berisi kutipan `log show` dan varian EFI yang Anda boot. Laporan dari hardware kembar
(Samsung NP550XDA, i3-1115G4 / `0x9A78` sama) juga diterima.

## Garis besar instalasi (metode recovery, flashdisk 16 GB)

1. Format USB (≥16 GB) **FAT32** (GPT).
2. Salin folder EFI hasil ekstrak (`EFI-Sequoia-MBP164/EFI` untuk Sequoia, `EFI-Tahoe/EFI` untuk
   Tahoe) ke root USB — ZIP rilis memakai nama folder sebagai level teratas, jadi jangan ekstrak
   terlalu dalam.
3. Siapkan folder recovery `com.apple.recovery.boot/` (BaseSystem.dmg + chunklist) — unduh dengan
   [macrecovery](https://github.com/acidanthera/OpenCorePkg/tree/master/Utilities/macrecovery)
   (`python3 macrecovery.py -b Mac-7BA5B2D9E42DDD94 -m 00000000000000000 -os latest download` untuk
   Sequoia, `Mac-CFF7D910A743CAAF` untuk Tahoe) atau bangun dari `InstallAssistant.pkg` penuh, lalu
   salin foldernya ke root USB di samping `EFI/`.
4. Simpan `WhateverXe-Graphics-*.pkg` di tempat yang terjangkau (USB kedua / HDD) untuk dipasang
   setelah instalasi — **0.4.5 untuk WhateverXe 0.8.6**, 0.4.4 untuk 0.8.3. Keduanya harus cocok.

**Instalasi**

5. Boot → **F12** → USB → picker OpenCore → `com.apple.recovery.boot` (macOS Base System).
6. Di recovery: sambungkan **tethering USB** (HoRNDIS) atau Wi-Fi kalau muncul → Utilities → Terminal.
7. Identifikasi disk: `diskutil list` (NVMe internal = 238 GB; `nvme0n1p4` di Linux = container APFS
   di disk itu). Hapus container itu dari Disk Utility, atau `diskutil apfs deleteContainer` lalu
   buat ulang — **jangan sentuh slice Windows/Fedora**.
8. Jalankan installer yang Anda miliki (disarankan: pasang `InstallAssistant.pkg` di macOS yang ada
   dengan `installer -pkg … -target /`, dapatkan `/Applications/Install macOS Sequoia.app`, lalu
   `startosinstall --volume /Volumes/<target> --agreetolicense`), **atau** pakai *Reinstall macOS*
   online (versi tergantung katalog recovery Apple: 15.6.1 untuk Sequoia, 26.6.2 untuk Tahoe pada
   board-id yang diuji).
9. Setelah boot pertama → pasang `WhateverXe-Graphics-0.4.5.pkg` → restart. Verifikasi dengan
   `system_profiler SPDisplaysDataType` (VRAM, `Metal 2`).
10. Wi-Fi dan Bluetooth sudah dikonfigurasi di EFI; verifikasi dengan
    `system_profiler SPAirPortDataType` dan `system_profiler SPBluetoothDataType`. Kalau Bluetooth
    masih Off, periksa lagi resep dua langkah di atas.
11. Saat semua stabil, pindahkan EFI ke ESP internal (`nvme0n1p1`): tambahkan `EFI/OC` + `EFI/BOOT`
    di samping `EFI/fedora` dan `EFI/Microsoft` (jangan menimpa; backup `BOOTx64.efi` yang ada).
    Chainload OpenCore dari GRUB **tidak disarankan** (masalah emulasi NVRAM). Tetap boot dari
    flashdisk juga sah — itulah yang dilakukan mesin ini sekarang.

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
- [AirPort_RTW88](https://github.com/xnoah222/AirPort_RTW88) /
  [Realtek-AirPort-Family](https://github.com/xnoah222/Realtek-AirPort-Family) (xnoah222) — driver
  Wi-Fi Realtek + legacy stack yang jalan di Sequoia di mesin ini, dan
  [AirportRTW](https://github.com/souissiak1-maker/AirportRTW) (lineage senmiko) — disimpan sebagai
  cadangan yang dimatikan.
- [S0ixStandby](https://github.com/labrouss/S0ixStandby) oleh labrouss — sleep Deep Idle (S0ix) di
  laptop Intel; dipakai untuk mencari tahu di mana sleep berhenti di mesin ini (tidak disertakan
  di EFI rilis).
- [RealtekBluetoothFirmware](https://github.com/thegwchr/RealtekBluetoothFirmware) oleh thegwchr —
  upload firmware untuk combo BT Realtek; konfigurasi yang bekerja (urutan + NVRAM) ada di atas.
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
