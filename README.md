# SantriTrack — PPTQ AL-HUDA Tasikmalaya (v2.3)

Aplikasi Monitoring Perkembangan Santri (Akademik, Kesantrian, & Tahfidz).

## Fitur Keamanan, RBAC & Mobile/Tablet PWA v2.3
- Login Orang Tua / Wali langsung menggunakan Nomor HP terdaftar + Kata Sandi (tanpa OTP).
- Pengaturan profil & hak akses modul SDI/Guru langsung dari Dasbor Admin Master.
- Validasi sesi token & peran (RBAC) langsung di backend `Code.gs`.
- Tidak ada kata sandi bawaan yang tertanam di `index.html` (aman untuk GitHub publik).
- Optimal untuk Mobile, Tablet & Desktop dengan dukungan Install App (PWA).
- Jurnal Mata Pelajaran (Akhlaq & Tahsin terpisah) dan Materi Harian KBM.

## Struktur File Repositori
- `index.html` : Aplikasi frontend utama SantriTrack
- `manifest.json` : Konfigurasi Install App (PWA) untuk Android & iOS
- `vercel.json` : Konfigurasi deployment statis Vercel
- `LOGO PONDOK LINE.jpg` : Logo resmi PPTQ AL-HUDA Tasikmalaya
- `photo_2025-08-22_10-06-53.jpg` : Foto latar kelas santri