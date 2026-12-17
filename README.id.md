# macOS Sequoia 15.8.3 / Tahoe 26.7.x untuk Dell Inspiron 15 3511

EFI OpenCore untuk Dell Inspiron 15 3511 dengan Intel Core i3-1115G4 dan Intel UHD
Graphics `8086:9A78`.

## Status (2026-12-18)

- macOS Sequoia 15.8.3 boot dan berjalan di mesin yang menjadi acuan repositori ini.
  `EFI-Sequoia/` adalah EFI yang sudah teruji.
- EFI saat ini memakai WhateverXe 0.9.0 (binary sha256 `3f5af800…`). Boot Sequoia
  dan Wi-Fi terverifikasi dengan WhateverXe 0.8.7; file 0.9.0 belum diuji boot di
  mesin ini. WhateverXe-Graphics 0.4.6 tetap menjadi paket grafis yang cocok.
- Wi-Fi terhubung lewat `AirportRTW.kext 2.3.3` (build Sequoia) dengan
  `IO80211Family 1.5.0` native dan `IOSkywalkFamily` native. Stack legacy
  `AirPort_RTW88` dan block `com.apple.iokit.IOSkywalkFamily` dimatikan.
- Tombol Fn brightness `Fn+F6` (turun) dan `Fn+F7` (naik) berfungsi di Sequoia
  15.8.3 setelah `ACPI/Patch[0]` (`_OSI -> XOSI`) `Count` diubah dari `0` menjadi
  `21`.
- Audio internal berfungsi dengan AppleALC `layout-id 13`.
- Bluetooth masih didiagnosis. Dengan stack `AirPort_RTW88` yang lama, Bluetooth
  berfungsi bila `BlueToolFixup` dimuat sebelum `RealtekBluetoothFirmware` ditambah
  dua key NVRAM. Setelah pindah ke AirportRTW, toggle menyala On tetapi Mac tidak
  menemukan perangkat. Penyebabnya belum diketahui. EFI sekarang tetap memakai
  resep Bluetooth lama dan menambahkan `BroadTek.kext 1.0.0`.
- AirDrop dan AWDL belum terverifikasi berfungsi. AirDrop membutuhkan BLE dan AWDL.
  BroadTek menangani sisi BLE; dukungan AWDL untuk RTL8821CE pada build AirportRTW
  ini belum terbukti.
- Tahoe 26.7.x belum diuji boot. `EFI-Tahoe/` disediakan untuk pengujian dan
  ditandai belum teruji.

Repositori ini hanya menyediakan folder EFI. Media recovery dan installer tidak
termasuk dalam arsip rilis; garis besar instalasi di bawah menunjukkan cara
membuatnya dari berkas Apple.

## Hardware (terverifikasi dari mesin)

| Komponen | Nilai |
|---|---|
| Laptop | Dell Inspiron 15 3511, BIOS 1.48.0 (UEFI, Secure Boot mati, Above 4G nyala) |
| CPU | Intel Core i3-1115G4 (Tiger Lake-UP3, 2C/4T) |
| iGPU | Intel UHD Graphics G4 `8086:9A78` (48 EU), `PciRoot(0x0)/Pci(0x2,0x0)`, ACPI `\_SB.PC00.GFX0` |
| Layar | AUO4199 eDP 1920x1080 (60 Hz) |
| Audio | Realtek ALC3204 `10EC:0236` (HDEF, AppleALC `layout-id 13`) |
| Wi-Fi | Realtek RTL8821CE `10EC:C821` (PCIe) |
| Bluetooth | Realtek `0BDA:C829` (USB, port internal lewat USBMap) |
| Input | Keyboard PS/2 (VoodooPS2), touchpad I2C HID `27C6:0D43` (fallback PS/2 jalan; I2C belum tuntas) |
| Penyimpanan | NVMe Lexar NM620 256 GB + SATA WDC WD5000LPCX |
| RAM | 4 GB single-channel (DIMM B); 8 GB disarankan untuk installer dan aplikasi berat |
| Catatan BIOS | Tidak ada toggle CFG Lock (perlu quirk), VT-d nyala (DisableIoMapper), tidak ada opsi Fastboot, mode AHCI/NVMe |

Laporan hardware lengkap: [`docs/hardware-report.json`](docs/hardware-report.json)

## Struktur repositori

| Path | Isi |
|---|---|
| [`EFI-Sequoia/`](EFI-Sequoia/) | EFI Sequoia 15.8.x yang teruji. `AirportRTW 2.3.3` build Sequoia, WhateverXe 0.9.0, BroadTek 1.0.0, fix tombol Fn brightness, model SMBIOS `MacBookPro16,2` dengan field identitas kosong. |
| [`EFI-Tahoe/`](EFI-Tahoe/) | EFI Tahoe 26.7.x, belum diuji boot. `AirportRTW 2.3.3` build Tahoe, WhateverXe 0.9.0, BroadTek 1.0.0, urutan Bluetooth dan key NVRAM disamakan dengan Sequoia, fix tombol Fn brightness, model SMBIOS `MacBookPro16,2` dengan field identitas kosong. `-v` dipertahankan untuk diagnosis boot pertama. |
| [`EFI-Dell-3511-Monterey/`](EFI-Dell-3511-Monterey/) | EFI Monterey 12.7.6 historis, tidak diperbarui di v1.4. |
| [`docs/`](docs/) | Laporan hardware dan panduan Monterey asli. Beberapa folder yang disebut panduan Monterey lama (`efi-dell-3511-xe/`, `installer/`) sudah dihapus dari repositori ini. |
| `build-efi.py`, `fix-exitbs.py` | Script build dan patch `EXITBS` Tiger Lake historis dari era Monterey. |

Aset rilis v1.4 di
[halaman Releases](https://github.com/aditdotid/Hackintosh-Dell-Inspiron-15-3511/releases/latest):

| Aset | Isi |
|---|---|
| `EFI-Sequoia.zip` | Hanya `EFI-Sequoia/EFI/`, 486 file, SMBIOS kosong |
| `EFI-Tahoe.zip` | Hanya `EFI-Tahoe/EFI/`, 475 file, SMBIOS kosong |

## Kebijakan SMBIOS

Semua folder EFI di repositori ini dikirim dengan field identitas SMBIOS kosong:
`SystemSerialNumber` dan `MLB` berisi string kosong, `SystemUUID` bernilai
`00000000-0000-0000-0000-000000000000`, dan `ROM` berisi enam byte nol. Model
(`MacBookPro16,2`) tetap karena merupakan bagian konfigurasi.

Buat identitas sendiri dengan
[GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) lalu isi
`PlatformInfo -> Generic -> SystemSerialNumber, MLB, SystemUUID, ROM` sebelum login
ke layanan Apple. Jangan mempublikasikan config yang identitasnya sudah terisi.

## Wi-Fi

EFI Sequoia yang teruji memakai stack AirportRTW native:

- `AMFIPass.kext 1.4.1` aktif dan `AirportRTW.kext 2.3.3` (senmiko) dimuat tepat
  setelahnya. AirportRTW memakai `IO80211Family 1.5.0` native dan `IOSkywalkFamily`
  native.
- Entri `Kernel -> Block` `com.apple.iokit.IOSkywalkFamily` dimatikan.
- File legacy `IOSkywalkFamily.kext`, `IO80211FamilyLegacy.kext`, dan
  `AirPort_RTW88.kext` tetap ada di `EFI-Sequoia/` sebagai cadangan yang dimatikan.
  Jangan mengaktifkan stack legacy dan AirportRTW bersamaan.
- `SecureBootModel = Disabled`, `csr-active-config = 03080000`, dan boot-arg
  `-amfipassbeta` sudah disertakan.

Sequoia 15.8.3 berhasil terhubung dengan konfigurasi ini pada 2026-12-18. EFI Tahoe
memakai build Tahoe dari AirportRTW 2.3.3 dengan susunan stack native yang sama,
tetapi belum diuji boot.

AWDL dan AirDrop belum terverifikasi. Cek `ifconfig awdl0` di macOS untuk melihat
apakah interface AWDL ada pada build driver ini.

## Bluetooth dan AirDrop

Resep Bluetooth yang bekerja dengan stack Wi-Fi `AirPort_RTW88` sebelumnya di
Sequoia 15.8.3 (2026-12-02) punya dua bagian:

1. `BlueToolFixup.kext 2.7.2` harus dimuat sebelum `RealtekBluetoothFirmware.kext
   1.0.2` di `Kernel -> Add`.
2. Di `NVRAM -> 7C436110-AB2A-4BBB-A880-FE41995C9F82 -> Add`:
   - `bluetoothExternalDongleFailed` = `00` (data, 1 byte)
   - `bluetoothInternalControllerInfo` = `0000000000000000000000000000` (data, 14 byte)

Menghapus key tersebut di `NVRAM -> Delete` tanpa menulis nilainya tidak cukup.
Controller tidak pernah ditandai OK dan `bluetoothd` berhenti di tengah.

EFI saat ini mempertahankan kedua bagian itu. Keduanya juga menyertakan
`BroadTek.kext 1.0.0` tepat setelah `Lilu.kext`, dengan boot-arg `-broadtekdbg` dan
`-broadtekadvaddr`. BroadTek mem-patch jalur BLE advertising `bluetoothd` dan
perintah advertising HCI untuk controller Realtek.

Masalah saat ini: setelah driver Wi-Fi diganti ke AirportRTW, toggle Bluetooth
menyala On tetapi Mac tidak menemukan perangkat. Penyebabnya belum didiagnosis.
Output diagnostik dari macOS (properti BroadTek di `ioreg` dan log `bluetoothd`)
masih diperlukan sebelum Bluetooth bisa disebut berfungsi di EFI ini.
`BlueToolFixup 2.7.2` juga sudah tua; perlu diperhatikan bila Bluetooth rusak
setelah update macOS.

AirDrop membutuhkan BLE untuk penemuan dan AWDL untuk jalur data. BroadTek
menangani BLE advertising; ia tidak menambahkan AWDL ke driver Wi-Fi. Jika `awdl0`
tidak ada atau mati, Bluetooth yang berfungsi saja tidak cukup agar transfer
AirDrop berhasil.

## Tombol Fn brightness

`Fn+F6` (kecerahan turun) dan `Fn+F7` (kecerahan naik) terkonfirmasi berfungsi di
Sequoia 15.8.3 pada 2026-12-18.

Penyebab kegagalan sebelumnya adalah `ACPI/Patch[0]` (`_OSI -> XOSI`) dengan
`Count = 0`. Patch itu juga mengenai batas nama `\_SB_` + `OSID` di dalam `SMEE`,
sehingga `\_SB.OSID` berubah menjadi `\_SBX.OSID` dan mengembalikan `AE_NOT_FOUND`.
Rantai notifikasi brightness `ECDV._Q66 -> NEVT -> SMIE -> SMEE -> EV6 -> BRT6 ->
Notify(LCD, 0x86/0x87)` berhenti sebelum mencapai notify LCD.

Perbaikannya adalah `Count` diubah menjadi `21`. DSDT ini punya 22 match: 21
panggilan `_OSI` asli ditambah satu batas yang harus tetap utuh. Pertahankan
`Count = 21` selama DSDT tidak berubah.

Slider brightness berfungsi lewat `SSDT-PNLF` dengan `_UID = 0x13 (19)`, yang
dibutuhkan WhateverXe untuk profil backlight-nya (`XeBacklightProfile::eligible()`).

## Yang berfungsi dan yang masih terbuka

Diuji di Sequoia 15.8.3 kecuali disebut lain.

| Item | Status |
|---|---|
| Boot ke Sequoia 15.8.3 | Berfungsi dengan `EFI-Sequoia/` (terverifikasi dengan WhateverXe 0.8.7; 0.9.0 belum diuji boot). |
| Akselerasi grafis | Terverifikasi sebelumnya dengan WhateverXe 0.8.6 + WhateverXe-Graphics 0.4.5 (`Metal 2`, VRAM 1536 MB, 1920x1080@60). EFI saat ini memakai WhateverXe 0.9.0; pasang paket WhateverXe-Graphics 0.4.6 yang cocok. |
| Slider brightness | Berfungsi dengan `SSDT-PNLF` `_UID 19`. |
| Tombol Fn brightness | Berfungsi: `Fn+F6` turun, `Fn+F7` naik. |
| Audio | Berfungsi: AppleALC `layout-id 13`. |
| Wi-Fi | Berfungsi: build Sequoia `AirportRTW 2.3.3` terhubung. |
| Bluetooth | Masih didiagnosis setelah pindah ke AirportRTW: toggle On, perangkat tidak ditemukan. Resep urutan `BlueToolFixup` + `RealtekBluetoothFirmware` dan NVRAM sebelumnya bekerja pada stack Wi-Fi legacy. |
| AirDrop / Handoff | Belum terverifikasi; butuh BLE dan AWDL. AWDL pada build driver Wi-Fi ini belum terbukti. |
| Tethering USB (HoRNDIS) | Terbukti di recovery pada Monterey. Belum diuji di Tahoe; `kpi.unsupported=15.0` bisa ditolak di Darwin 25. |
| Touchpad I2C | Belum tuntas. Fallback PS/2 berfungsi; entri `VoodooI2C` dimatikan. |
| Sleep / Deep Idle | Eksperimental, tidak disertakan di EFI ini. Lihat di bawah. |
| NVMeFix | Sengaja dimatikan; pernah menyebabkan hang `IONVMeController` di mesin ini. |
| Tahoe 26.7.x | EFI tersedia di `EFI-Tahoe/`, belum diuji boot. |

## Sleep dan wake (tidak disertakan)

Pada 2026-12-02, Sequoia 15.8.3 dengan `SSDT-DEEPIDLE` dan `S0ixStandby 0.6.7`
masuk Deep Idle (`IOPMSystemSleepType = 7`) dan bangun dalam sekitar 0,5 detik
(`WakeTime: 0.508 sec`). Fan tetap berputar, jadi paket kemungkinan belum mencapai
S0ix (`SLP_S0` belum diukur). Wi-Fi tidak kembali setelah wake: interface tetap On
tetapi scan mengembalikan nol jaringan sampai reboot.

File tersebut tidak termasuk dalam `EFI-Sequoia/` atau `EFI-Tahoe/`. Anggap sleep
dan wake masih eksperimental di mesin ini.

## Garis besar instalasi

Gunakan flashdisk USB dengan FAT32 (GPT).

1. Sediakan minimal 16 GB untuk metode recovery. USB `createinstallmedia` penuh
   membutuhkan minimal 32 GB; flashdisk 16 GB gagal dengan pesan kekurangan
   1,76 GB saat pengujian.
2. Unduh ZIP rilis lalu ekstrak. Salin `EFI-Sequoia/EFI` atau `EFI-Tahoe/EFI` ke root
   USB menjadi `EFI/`. Arsip ZIP menaruh nama folder EFI di level teratas.
3. Buat `com.apple.recovery.boot/` di samping `EFI/` memakai
   [macrecovery](https://github.com/acidanthera/OpenCorePkg/tree/master/Utilities/macrecovery),
   atau bangun dari `InstallAssistant.pkg` penuh.
   - Sequoia: `python3 macrecovery.py -b Mac-7BA5B2D9E42DDD94 -m 00000000000000000 -os latest download`
   - Tahoe: `python3 macrecovery.py -b Mac-CFF7D910A743CAAF -m 00000000000000000 -os latest download`
4. Simpan `WhateverXe-Graphics-0.4.6.pkg` yang cocok di USB atau drive lain untuk
   dipasang setelah instalasi.
5. Boot dengan F12, pilih flashdisk USB, lalu pilih `com.apple.recovery.boot`
   (macOS Base System) di picker OpenCore.
6. Di recovery, sambungkan tethering USB (HoRNDIS) atau Wi-Fi bila tersedia lalu
   buka Utilities -> Terminal.
7. Kenali container APFS tujuan dengan `diskutil list`. Jangan menyentuh partisi
   Windows atau Fedora maupun folder EFI keduanya.
8. Pasang macOS dari installer yang sudah disiapkan, atau pakai Reinstall macOS.
   Pada board ID yang diuji, katalog recovery Apple berhenti di 15.6.1 untuk Sequoia
   dan 26.6.2 untuk Tahoe; recovery hanya kendaraan boot dan installer yang
   menentukan versi terpasang.
9. Setelah boot pertama, pasang `WhateverXe-Graphics-0.4.6.pkg` lalu restart.
   Verifikasi dengan `system_profiler SPDisplaysDataType`.
10. Cek `system_profiler SPAirPortDataType` dan
    `system_profiler SPBluetoothDataType`. Tombol Fn brightness sudah dikonfigurasi
    di EFI.
11. Pindahkan EFI ke ESP internal setelah setup USB stabil. Biarkan `EFI/fedora` dan
    `EFI/Microsoft` utuh serta backup `BOOTx64.efi` yang ada. Boot OpenCore dari GRUB
    tidak disarankan karena masalah emulasi NVRAM.

## Verifikasi checksum

Setiap folder EFI punya `EFI/SHA256SUMS.txt` dengan path relatif terhadap `EFI/`.
Manifest tidak mencantumkan dirinya sendiri.

```sh
cd EFI-Sequoia/EFI && sha256sum -c SHA256SUMS.txt
cd EFI-Tahoe/EFI && sha256sum -c SHA256SUMS.txt
```

Hasil yang diharapkan: 485 baris `OK` untuk Sequoia dan 474 baris `OK` untuk Tahoe.

## Catatan Tahoe

- `EFI-Tahoe/` belum diuji boot. `-v` dipertahankan di boot-args untuk pengujian
  pertama.
- Jika panel eDP internal tetap gelap saat macOS mengambil alih layar boot (issue
  upstream #261), coba boot-arg `-wex-tgl-edp-keep`. Opsi ini bisa menurunkan color
  depth.
- Masalah pointer dotted pada konfigurasi grafis Intel ini (issue upstream #256,
  dilaporkan pada hardware i3-1115G4 / `0x9A78` yang identik) masih terbuka di
  upstream. Zoom adalah workaround yang diketahui.
- Tahoe adalah rilis macOS besar terakhir untuk Mac Intel.

## Riwayat proyek

Repositori ini dimulai sebagai EFI Monterey 12.7.6 untuk laptop yang sama. Panduan
aslinya disimpan di [`docs/README-monterey.md`](docs/README-monterey.md) bersama
folder `EFI-Dell-3511-Monterey/`. Versi v1.2 mendokumentasikan Sequoia 15.8.3 dengan
stack Wi-Fi legacy `AirPort_RTW88`. Versi v1.3 memperbarui EFI Sequoia ke stack
AirportRTW native, menambahkan BroadTek, memperbaiki patch tombol Fn brightness,
menyertakan WhateverXe 0.8.7, dan menyelaraskan EFI Tahoe. Versi v1.4 memperbarui
WhateverXe dari 0.8.7 ke 0.9.0 dan tetap memakai WhateverXe-Graphics 0.4.6.

## Kredit

- [WhateverXe](https://github.com/b00t0x/WhateverXe) dan
  [WhateverXe-Graphics](https://github.com/b00t0x/WhateverXe-Graphics) oleh b00t0x.
  Keharusan PNLF `_UID 19` didokumentasikan upstream di issue #211.
- [AMFIAnchor](https://github.com/b00t0x/AMFIAnchor) oleh b00t0x.
- [AirportRTW](https://github.com/souissiak1-maker/AirportRTW) (lineage senmiko)
  untuk driver AirportRTW native.
- [AirPort_RTW88](https://github.com/xnoah222/AirPort_RTW88) /
  [Realtek-AirPort-Family](https://github.com/xnoah222/Realtek-AirPort-Family) oleh
  xnoah222 untuk stack Wi-Fi Realtek legacy yang disimpan sebagai cadangan mati.
- BroadTek oleh FranciumOS (`org.franciumos.BroadTek`), diturunkan dari
  [FranciumOS-org/BroadTek](https://github.com/FranciumOS-org/BroadTek).
- [RealtekBluetoothFirmware](https://github.com/thegwchr/RealtekBluetoothFirmware)
  oleh thegwchr untuk upload firmware Bluetooth Realtek.
- [S0ixStandby](https://github.com/labrouss/S0ixStandby) oleh labrouss, dipakai untuk
  eksperimen sleep dan tidak disertakan di sini.
- OpenCorePkg, Lilu, VirtualSMC, AppleALC, VoodooPS2, BrightnessKeys,
  RestrictEvents, ECEnabler, CPUFriend, RTCMemoryFixup, BlueToolFixup oleh
  acidanthera dan kontributor; HoRNDIS oleh jwise.
- USB map dibuat dengan USBToolBox; SMBIOS dibuat dengan GenSMBIOS.

## Lisensi

Konfigurasi EFI dipakai dengan risiko sendiri. Setiap kext dan driver mengikuti
lisensi upstream masing-masing. Tidak ada perangkat lunak Apple yang
didistribusikan di repositori ini. Paket installer harus didapat dari Apple.

English documentation: [`README.md`](README.md)
