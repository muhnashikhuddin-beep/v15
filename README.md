# Kalender Falak v87

Proyek Android *Kalender Falak* siap build otomatis melalui **GitHub Actions** (tanpa perlu install Android Studio).

## Pembaruan Utama (v87)
- **Widget Tunggal Anti Gagal Muat dengan 3 Gaya Tampilan:** Seluruh 3 gaya tampilan widget (**1. Lengkap**, **2. Jam Tengah**, **3. Jam Ringkas**) kini digabung langsung di dalam **1 widget utama `Kalender Falak`** yang sudah terbukti stabil di Android 15. Cukup pasang 1 widget di layar utama lalu pilih gayanya kapan saja dari **Pengaturan → 8. Edit Widget** (langsung berubah tanpa perlu pasang ulang widget).
- **Default Adzan Subuh Baru:** Audio Adzan Subuh (*Ash-shalatu khairum minan-naum*) ditanam langsung di `res/raw/adzan_subuh_default.mp3` sebagai nada default khusus waktu Subuh, sementara waktu sholat lainnya default memakai nada dering sederhana (saklar aktif/nonaktif utama & per waktu tetap tersedia).
- **Menu Gerhana 3 Metode:** Ephemeris (Versi Markaz toposentris & Versi Global), Qath'i Al Anwar (Hal. 48–64), dan Taqribi Al Anwar.

## Cara Build APK di GitHub Actions
1. Hapus file `.zip` lama (jika ada) dan ekstrak/unggah seluruh isi **v87** ke repositori GitHub Anda.
2. Push ke branch `main` atau jalankan workflow **Build Kalender Falak APK** di tab **Actions**.
3. Unduh artefak **`Kalender-Falak-v87.apk`** setelah build selesai.
