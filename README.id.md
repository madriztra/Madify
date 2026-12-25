<p align="center"><img src="images/icon.png" width="128" alt="Ikon Madify"></p>

<h1 align="center">Madify</h1>

<p align="center"><b>Browser ringan untuk Windows 10 dan 11, ditulis dengan Rust.</b></p>

<p align="center">
  <a href="https://github.com/madriztra/Madify/releases/latest/download/Madify-Setup.exe"><b>Unduh untuk Windows</b></a>
  &nbsp;·&nbsp; <a href="https://getmadify.github.io/">Website</a>
  &nbsp;·&nbsp; <a href="https://getmadify.github.io/guide.html">Panduan</a>
  &nbsp;·&nbsp; <a href="README.md">English</a>
</p>

![Madify, browser ringan untuk Windows, dengan gunung api di beranda](images/home.png)

**Madify adalah browser gratis dan ringan untuk Windows 10 dan Windows 11.** Ada 12 tema warna, DNS terenkripsi, pemblokir iklan dan pelacak, pengelola unduhan, dan tab privat yang menutup sendiri.

## Dibangun dengan

- **Rust** — seluruh browser: jendela, tab, menu, pengaturan, beranda
- **Win32 API + GDI+** — jendela native dan antarmuka yang digambar sendiri
- **Microsoft WebView2 (Chromium)** — merender halaman web; sudah ada di Windows 11
- **WinHTTP** — cek pembaruan dan unduhan
- **Chrome Web Store (CRX3)** — memasang ekstensi

## Fitur khas

| | |
| --- | --- |
| **Kawah Hidup** | Gunung api di beranda. Lavanya membesar saat memori naik, dan langitnya mengikuti jam. |
| **Tab Bara** | Tab privat yang menutup sendiri beserta riwayat dan cookie-nya setelah 5 sampai 60 menit. Login di tab biasa tetap aman. |
| **Meter Api** | Pemakaian memori langsung di toolbar. Satu klik menidurkan semua tab lain tanpa menutupnya. |
| **Batas memori** | Tentukan batasnya. Kalau terlewati, tab yang tidak sedang dilihat langsung ditidurkan. |

## Fitur lainnya

- 12 tema, 6 wallpaper bawaan atau gambar sendiri, mode gelap, dan mode terang yang lembut
- Unduhan dengan kecepatan asli, sisa waktu, jeda, lanjutkan, dan folder pilihan sendiri
- Unduh media untuk berkas video dan audio langsung serta HLS (bukan YouTube atau media ber-DRM)
- DNS terenkripsi: Google, Cloudflare, Quad9, AdGuard, OpenDNS, CleanBrowsing, atau server sendiri
- Pemblokiran iklan dan pelacak yang umum, plus iklan YouTube dan Spotify
- Terjemahan halaman langsung di tempat, ke 22 bahasa (`Alt+T`)
- Ekstensi dari Chrome Web Store, berkas `.crx`, atau folder
- Zoom per situs, dan pilihan menggelapkan situs yang tidak punya mode gelap
- Mode warna AMOLED, tampilan ringkas, ukuran tampilan 90% sampai 150%, serta toolbar dan halaman awal yang bisa diatur
- Daftar situs yang tidak pernah ditidurkan
- Profil, grup tab, tab tersemat, dan tab vertikal dengan mode ringkas
- Impor kata sandi dari berkas CSV
- Folder bookmark, serta impor dan ekspor bookmark
- Bahasa Indonesia, English, Español, 中文, العربية (tampilan kanan ke kiri), dan Tiếng Việt
- Bookmark, riwayat, jendela privat, zoom, cetak, cari di halaman, dan pemulihan sesi

![Pengaturan tema Madify](images/themes.png)

## Pasang

1. Unduh **Madify-Setup.exe** dari [rilis terbaru](https://github.com/madriztra/Madify/releases/latest).
2. Buka, pilih **Indonesia**, lalu **Pasang sekarang**. Tidak perlu hak administrator.
3. Kalau Madify sudah terpasang, installer akan mendeteksinya dan menawarkan pembaruan.

Madify belum punya tanda tangan digital, jadi Windows SmartScreen bisa memunculkan peringatan. Cocokkan SHA-256 berkasnya dengan halaman rilis sebelum memilih **More info → Run anyway**.

Microsoft sudah memeriksa installer 1.2.1 dan memutuskan berkas itu bukan malware. Sejak 1.2.1 berkas rilis dibangun secara terbuka oleh GitHub Actions, jadi asalnya bisa dicek dengan [GitHub CLI](https://cli.github.com/):

```powershell
gh attestation verify Madify-Setup.exe --repo madriztra/Madify-Source
```

### Versi portable

Unduh **Madify-Portable.zip** dari [rilis terbaru](https://github.com/madriztra/Madify/releases/latest), ekstrak, lalu jalankan `Madify.exe`. Datamu tersimpan di folder `data` di sebelahnya.

### Pasang lewat PowerShell

Versi 1.0.1 ke atas bisa dipasang tanpa jendela:

```powershell
$f = "$env:TEMP\Madify-Setup.exe"
Invoke-WebRequest https://github.com/madriztra/Madify/releases/latest/download/Madify-Setup.exe -OutFile $f
Get-FileHash $f
Start-Process $f --silent -Wait
```

`Get-FileHash` menampilkan SHA-256, supaya bisa kamu cocokkan dengan halaman rilis. Perintah yang sama juga dipakai untuk memperbarui. Tutup Madify dulu.

**Kebutuhan:** Windows 10 atau 11 (64-bit) dan [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/), yang sudah ada di Windows 11.

## Segera hadir: Madify Engine

Kami sedang menjajaki perpindahan dari Microsoft WebView2 ke mesin web buatan sendiri, **Madify Engine**, di pembaruan mendatang. Masih tahap awal dan belum ada tanggal rilisnya.

## Linux dan macOS

Belum tersedia. Versi [Linux](https://github.com/madriztra/Madify/issues/1) direncanakan dan versi [macOS](https://github.com/madriztra/Madify/issues/2) masih dipertimbangkan, keduanya belum punya tanggal rilis. Beri 👍 di issue yang kamu inginkan.

## Privasi

Bookmark, riwayat, dan pengaturan tetap di komputermu. Madify tidak punya server sendiri dan tidak mengumpulkan data pemakaian. Saat kamu menerjemahkan halaman atau teks pilihan, teksnya dikirim ke Google Translate. Baca [kebijakan privasi](https://getmadify.github.io/privacy.html).

## Masukan

Ada masalah atau ide? [Buat issue](https://github.com/madriztra/Madify/issues/new/choose), boleh dalam bahasa Indonesia. Mau bantu kodenya? Madify kini open source di [madriztra/Madify-Source](https://github.com/madriztra/Madify-Source) — lihat [cara berkontribusi](CONTRIBUTING.md).

---

© 2026 madriztra. Madify open source di bawah [lisensi MIT](https://github.com/madriztra/Madify-Source/blob/main/LICENSE); kode sumbernya ada di [madriztra/Madify-Source](https://github.com/madriztra/Madify-Source). Repo ini berisi rilis, dokumentasi, dan pelacak issue.
