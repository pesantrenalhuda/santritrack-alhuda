# SantriTrack — PPTQ AL-HUDA Tasikmalaya (v2.1)

Aplikasi Monitoring Perkembangan Santri (Akademik, Kesantrian, & Tahfidz).

## Pembaruan Keamanan & RBAC v2.1
- Tidak ada kata sandi bawaan yang tertanam di `index.html` (aman untuk repositori GitHub publik).
- Validasi sesi token & peran (RBAC) dilakukan langsung di backend `Code.gs`.
- Mendukung penugasan ganda (multi-bidang) otomatis berdasarkan kolom `PERAN` dan `BIDANG_TUGAS`.
- Filter otomatis Kamar/Asrama untuk Musyrif Kesantrian dan filter Halaqah untuk Musyrif Tahfidz.

## Struktur File Repositori
- `index.html` : Aplikasi frontend utama SantriTrack
- `vercel.json` : Konfigurasi deployment statis Vercel
- `LOGO PONDOK LINE.jpg` : Logo resmi PPTQ AL-HUDA Tasikmalaya
- `photo_2025-08-22_10-06-53.jpg` : Foto latar kelas santri