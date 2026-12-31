# Pocket Parrot OS (Android PRoot Launcher)

Aplikasi Android berbasis **Kotlin + PRoot** untuk mengunduh dan menjalankan **Parrot OS ARM64** di HP Android tanpa root.

## Cara Build APK Otomatis di GitHub
1. Upload semua file dan folder di proyek ini ke repositori GitHub Anda (branch `main`).
2. Pastikan file `.github/workflows/build-apk.yml` ikut terunggah.
3. Buka tab **Actions** → tunggu workflow **Build Pocket Parrot APK** selesai.
4. Unduh file **`pocket-parrot-debug`** pada bagian **Artifacts**, ekstrak, lalu install `app-debug.apk`.

## Catatan Teknis
- Untuk mengeksekusi lingkungan PRoot di perangkat Android 10+, tambahkan binary `libproot.so` (ARM64) ke `app/src/main/jniLibs/arm64-v8a/libproot.so` sebelum build.
- Jika `tar` bawaan perangkat Android tidak mendukung dekompresi `.tar.xz` (`-J`), sertakan binary `busybox`/`xz` atau gunakan environment Termux (`proot-distro`).
- Alternatif konversi resmi dari Debian ke Parrot OS: https://gitlab.com/parrotsec/project/debian-conversion-script
