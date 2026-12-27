# APK Maker Mang Awi 🛠

Ubah website / kode HTML jadi aplikasi Android (APK) — langsung dari HP.

## Cara kerja (jujur)
HP tidak bisa compile APK langsung. APK Maker membuatkan **proyek Android lengkap (ZIP)**
berisi WebView app + workflow GitHub Actions. Upload ke GitHub, Actions yang build jadi APK.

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
