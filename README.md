# FINSIGHT Business Analytics

Aplikasi analisis keuangan multi-pengguna yang terinspirasi dari fitur publik FINSIGHT. Setiap pengguna mendaftar dengan email dan kata sandi sendiri. Data keuangan disimpan di SQLite pada server dan setiap query dibatasi berdasarkan `user_id`.

## Fitur
- Registrasi, login, logout, dan sesi akun berbasis cookie HTTP-only.
- Workspace terpisah per akun; pengguna hanya dapat membaca/mengubah data miliknya.
- Profil usaha dan jenis usaha.
- Input, pembaruan per periode, dan penghapusan data keuangan.
- Impor CSV dan unduh template; ekspor data CSV.
- Dashboard pendapatan, beban, laba bersih, aset, kas, dan grafik.
- Rasio gross profit margin, net profit margin, ROA, ROE, current ratio, debt to asset ratio.
- Financial insight berbasis aturan yang dapat dijelaskan.
- Laporan laba rugi, posisi keuangan, arus kas, ekspor CSV, dan cetak/simpan PDF melalui browser.

## Menjalankan di komputer
Persyaratan: Node.js 20 atau lebih baru dan npm.

1. Ekstrak ZIP.
2. Buka terminal pada folder proyek.
3. Jalankan `npm install`.
4. Salin `.env.example` menjadi `.env`.
5. Ganti `JWT_SECRET` dengan string acak panjang (minimal 32 karakter).
6. Jalankan `npm start`.
7. Buka `http://localhost:3000`.

Database akan dibuat otomatis pada `data/finsight.sqlite`.

## Deploy agar dapat diakses siapa saja
ZIP ini adalah source code aplikasi, bukan hosting yang sudah aktif. Untuk akses publik, deploy ke server yang mendukung Node.js dan persistent disk/volume. Atur `NODE_ENV=production`, `JWT_SECRET` yang kuat, `PORT` sesuai platform, dan `DB_PATH` pada persistent volume. Gunakan HTTPS. Jangan letakkan database SQLite pada filesystem sementara/ephemeral karena data bisa hilang saat instance dibuat ulang. Untuk penggunaan skala besar atau banyak instance, migrasikan SQLite ke PostgreSQL dan gunakan penyimpanan sesi/revokasi token yang sesuai.

## Catatan keamanan dan batasan
- Kata sandi di-hash dengan bcrypt.
- Cookie sesi menggunakan HttpOnly dan SameSite=Strict; Secure aktif pada production.
- API data menerapkan filter kepemilikan berdasarkan user ID di sisi server.
- Helmet diaktifkan; Content Security Policy dinonaktifkan untuk kompatibilitas Chart.js CDN. Untuk deployment publik, konfigurasi CSP sesuai domain aset yang digunakan.
- Tambahkan HTTPS, backup database, pembatasan percobaan login, verifikasi email, reset kata sandi, kebijakan privasi, dan audit keamanan sebelum peluncuran produksi.
- Financial insight menggunakan aturan deterministik, bukan AI generatif. Rasio adalah indikator awal dan perlu ditafsirkan sesuai industri.
- Grafik memuat Chart.js dari CDN sehingga koneksi internet diperlukan untuk grafik.

## Format CSV
Header: `period,revenue,cogs,expenses,assets,liabilities,equity,cash,current_assets,current_liabilities,cash_in,cash_out`

`period` wajib menggunakan format `YYYY-MM`. Nilai angka menggunakan angka tanpa pemisah ribuan atau simbol mata uang.
