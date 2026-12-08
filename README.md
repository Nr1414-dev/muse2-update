# muse2-update

File versi untuk checker update di dalam Muse 2 (clone Muse).

- `version.json` — dibaca Muse 2 tiap dibuka (maks 1x/24 jam).
- `enabled: false` = kill switch: Muse 2 yang sudah dipatch menampilkan popup
  "Akses dihentikan" dan tidak bisa dipakai sampai `enabled` diaktifkan lagi.
- `version_code` di JSON > versionCode terinstall = popup "Update tersedia",
  tombol Download membuka `download_url` di browser.
- Jangan naikkan `version_code` sebelum APK Muse 2 baru terverifikasi
  install + login di HP.
