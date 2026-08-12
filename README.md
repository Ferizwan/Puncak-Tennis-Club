# Puncak Tennis Club

Sistem reservasi lapangan tenis berbasis web untuk memudahkan proses booking, pembayaran, pengelolaan jadwal, dan administrasi operasional klub.

Proyek ini dibangun dengan Laravel dan dirancang untuk menghadirkan pengalaman pemesanan yang sederhana bagi pengguna, sekaligus menyediakan panel admin untuk mengelola tim, jadwal, galeri, dan transaksi.

## Fitur Utama

- Reservasi lapangan berdasarkan jadwal yang tersedia
- Validasi kapasitas pemain per sesi
- Integrasi pembayaran online dengan Midtrans Snap
- Riwayat booking untuk pengguna yang sudah login
- Invoice dan ticket booking dalam format PDF
- QR code untuk kode publik booking
- Multi-language routing untuk `id` dan `en`
- Panel admin untuk:
  - Dashboard statistik
  - Manajemen booking dan pembayaran
  - Manajemen timetable
  - Manajemen coach
  - Manajemen galeri foto
  - Manajemen galeri video
- Otomatisasi status pembayaran dan booking
- Notifikasi pembayaran dari Midtrans webhook

## Teknologi yang Digunakan

- PHP 8.2+
- Laravel 12
- MySQL / database relasional
- Vite
- Tailwind CSS 4
- DaisyUI
- Midtrans Snap
- DomPDF
- QR Code generator

## Struktur Fitur

### Pengguna

- Melihat jadwal yang masih tersedia
- Memilih timetable sesuai coach, tanggal, dan level
- Melakukan booking
- Melanjutkan pembayaran melalui Midtrans
- Melihat invoice, ticket, dan status booking
- Mengelola profil serta riwayat booking

### Admin

- Melihat ringkasan performa di dashboard
- Mengelola timetable dan mencegah jadwal bentrok
- Mengelola data coach
- Mengelola galeri foto dan video
- Memantau order dan status pembayaran
- Menyesuaikan status pembayaran untuk kebutuhan testing

## Persyaratan Sistem

- PHP 8.2 atau lebih baru
- Composer
- Node.js dan npm
- Database MySQL atau MariaDB
- Akun Midtrans untuk payment gateway

## Instalasi

1. Clone repository ini.
2. Install dependensi PHP:

```bash
composer install
```

3. Install dependensi JavaScript:

```bash
npm install
```

4. Salin file environment:

```bash
cp .env.example .env
```

5. Generate application key:

```bash
php artisan key:generate
```

6. Atur koneksi database dan konfigurasi lain di file `.env`.

7. Jalankan migrasi database:

```bash
php artisan migrate
```

8. Build asset frontend:

```bash
npm run build
```

9. Jalankan aplikasi:

```bash
php artisan serve
```

## Konfigurasi Environment

Contoh variabel penting yang biasanya perlu disesuaikan:

```env
APP_NAME="Puncak Tennis Club"
APP_URL=http://localhost:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=your_database
DB_USERNAME=your_username
DB_PASSWORD=your_password

MIDTRANS_SERVER_KEY=your_midtrans_server_key
MIDTRANS_CLIENT_KEY=your_midtrans_client_key
MIDTRANS_IS_PRODUCTION=false
MIDTRANS_EXPIRY_MINUTES=1440
```

Jika kamu ingin menggunakan mode sandbox, pastikan `MIDTRANS_IS_PRODUCTION=false`.

## Menjalankan Development

Untuk menjalankan backend dan frontend secara bersamaan selama development:

```bash
composer run dev
```

Atau jalankan manual:

```bash
php artisan serve
npm run dev
php artisan queue:listen
```

## Endpoint Penting

- `/id` atau `/en` - landing page sesuai locale
- `/booking` - halaman booking
- `/history` - riwayat booking pengguna
- `/admin` - dashboard admin
- `/midtrans/notify` - webhook notifikasi pembayaran Midtrans

## Alur Singkat Booking

1. Pengguna memilih jadwal yang tersedia.
2. Sistem memvalidasi slot dan menghitung total pembayaran.
3. Booking dibuat dengan status `pending`.
4. Sistem membuat transaksi Midtrans Snap.
5. Status booking berubah sesuai hasil pembayaran.
6. Invoice dan ticket dapat diunduh setelah transaksi selesai.

## License

Proyek ini dibuat untuk kebutuhan pengembangan internal dan portofolio. Jika kamu ingin menambahkan lisensi open-source, sesuaikan bagian ini dengan lisensi yang dipilih.

