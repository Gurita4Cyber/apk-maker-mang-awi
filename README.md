# APK Maker Mang Awi 🛠

Ubah website / kode HTML jadi aplikasi Android (APK), atau ekstrak APK dari aplikasi yang sudah terinstal — langsung dari HP.

## Cara kerja (jujur)
HP tidak bisa compile APK langsung. APK Maker membuatkan **proyek Android lengkap (ZIP)**
berisi WebView app + workflow GitHub Actions. Upload ke GitHub, Actions yang build jadi APK.

## Fitur v1.3 (baru)
- 🔍 **Perbaikan daftar aplikasi terinstal** — aplikasi yang sebelumnya tidak muncul
  (mis. X-plore) sekarang terdeteksi: daftar diambil dari `getInstalledPackages`
  dengan semua flag (termasuk aplikasi **nonaktif/disabled**), ditambah aplikasi
  launcher, aplikasi **kloning/dual apps & work profile**, dan `<queries>` di manifest
- 👁 **Default semua aplikasi ditampilkan** (termasuk sistem) — centang
  "Tampilkan aplikasi sistem" sekarang aktif dari awal; aplikasi sistem yang
  sudah di-update user tidak lagi ikut tersembunyi
- 🔎 **Pencarian longgar** — tanda baca/spasi diabaikan, jadi `xplore`, `x-plore`,
  atau `explore` tetap menemukan X-plore
- Badge di daftar: `(sistem)`, `(sistem • update user)`, `(nonaktif)`,
  `(kloning/profil lain)`; judul daftar menampilkan total semua aplikasi

## Fitur v1.2
- 🔔 **Notifikasi update** — pas aplikasi dibuka, cek GitHub Releases di background;
  kalau ada versi baru, muncul **notifikasi** (minta izin notifikasi di Android 13+)
- ⬇️ **Download langsung di aplikasi** — tap notifikasi / tombol **Download & Install**
  di dialog update: APK di-download pakai DownloadManager (progres di notifikasi,
  tersimpan di folder Download), selesai download layar **install muncul otomatis**
- Dialog update juga ada opsi **Lihat di GitHub** kalau mau manual

## Fitur v1.1
- 📱 **Pilih Aplikasi Terinstal** — daftar aplikasi di HP (ikon, nama, package, versi, ukuran),
  ada pencarian 🔍 + opsi tampilkan aplikasi sistem
- 💾 **Ekstrak APK ke Download** atau 📤 **bagikan langsung** (WA, Telegram, dll)
- ⚠️ **Peringatan split APK** — aplikasi split ditandai; bisa **Ekstrak Semua Bagian (ZIP)**
  (base + semua split) karena base.apk saja biasanya nggak bisa diinstall sendiri.
  Install hasil split pakai installer split (SAI/APKPure) atau `adb install-multiple`
- Buat backup / pindah HP aplikasi punya sendiri

## Fitur v1.0
- Input nama aplikasi, package name, versi
- Sumber: 🌐 URL website atau 📄 kode HTML (ditanam sebagai `assets/index.html`)
- 👁 Preview langsung di dalam aplikasi (WebView)
- 📦 Generate proyek ZIP → tersimpan di folder Download + tombol bagikan
- Proyek hasil generate: Gradle (AGP 8.5.2, compileSdk 34, minSdk 24), MainActivity WebView
  (JavaScript + DOM storage, back button navigasi web), `.github/workflows/build.yml`
- 🔄 Cek update otomatis dari GitHub Releases `Gurita4Cyber/apk-maker-mang-awi`
- ☕ Saweria: https://saweria.co/mangawi
- UI clean ala WhatsApp, input tersimpan otomatis

## Cara jadi APK
1. Isi nama/package/URL atau HTML → tap **📦 Buatkan Proyek APK (ZIP)**
2. Buat repo baru di GitHub, upload **isi** ZIP-nya
3. Tab **Actions** → workflow **Build APK** jalan otomatis
4. Download artifact **app-debug** → extract → install APK-nya

## Download
APK rilis terbaru ada di [Releases](https://github.com/Gurita4Cyber/apk-maker-mang-awi/releases).
Package `id.mangawi.apkmaker`, minSdk 24 (Android 7+), targetSdk 34.

☕ Dukung Mang Awi: https://saweria.co/mangawi
