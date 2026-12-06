# Drama AI Studio — Build APK via GitHub Actions

Paket ini sudah disiapkan untuk diunggah ke **GitHub** dan di-build otomatis menjadi **APK Android (`app-debug.apk`)** menggunakan **GitHub Actions + Capacitor**.

## Struktur Folder
- `www/index.html` — Aplikasi web Drama AI Production Studio (90 episode, BG-01 s/d BG-06, galeri Shot OKE).
- `capacitor.config.json` — Konfigurasi paket Android (`com.dramaai.productionstudio`).
- `package.json` — Dependensi Capacitor.
- `.github/workflows/build-apk.yml` — Workflow otomatis untuk merakit APK debug di GitHub.

## Langkah Cepat di GitHub
1. Buat repository baru di GitHub (misalnya `drama-ai-studio`).
2. Upload seluruh isi folder ini ke branch `main`.
3. Buka tab **Actions** di repository GitHub, pilih workflow **Build Android APK**, lalu klik **Run workflow** (atau otomatis jalan saat *push*).
4. Setelah selesai (centang hijau), buka ringkasan *run* dan unduh **`drama-ai-studio-debug-apk`** yang berisi `app-debug.apk`.
