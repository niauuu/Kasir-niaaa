<div align="center">

# Kasir Anjania

**Aplikasi sistem kasir (Point of Sale) berbasis Laravel untuk mengelola produk, kategori, transaksi, dan laporan penjualan dalam satu dashboard.**

[![Laravel](https://img.shields.io/badge/Laravel-11.x-FF2D20?logo=laravel&logoColor=white)](https://laravel.com)
[![PHP](https://img.shields.io/badge/PHP-8.2%2B-777BB4?logo=php&logoColor=white)](https://www.php.net)
[![AdminLTE](https://img.shields.io/badge/AdminLTE-3.2-3C8DBC)](https://adminlte.io)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](#lisensi)

</div>

> Kode sumber lengkap berada di folder [`kasir-anjania/`](kasir-anjania). Seluruh dokumentasi di bawah ini ditampilkan langsung pada halaman utama repositori.

---

## Daftar Isi

- [Tentang Aplikasi](#tentang-aplikasi)
- [Fitur](#fitur)
- [Teknologi yang Digunakan](#teknologi-yang-digunakan)
- [Kebutuhan Sistem](#kebutuhan-sistem)
- [Instalasi](#instalasi)
- [Akun Default](#akun-default)
- [Menjalankan Aplikasi](#menjalankan-aplikasi)
- [Struktur Proyek](#struktur-proyek)
- [Alur Penggunaan](#alur-penggunaan)
- [Skema Database](#skema-database)
- [Daftar Route](#daftar-route)
- [Tema dan Tampilan](#tema-dan-tampilan)
- [Catatan Keamanan](#catatan-keamanan)
- [Lisensi](#lisensi)

---

## Tentang Aplikasi

**Kasir Anjania** adalah aplikasi kasir modern untuk kebutuhan toko, kafe, warung, maupun usaha ritel. Aplikasi ini dibangun dengan **Laravel 11** dan **AdminLTE 3** dengan tampilan bertema *Soft Glam Purple* yang mendukung **mode terang dan gelap**.

Aplikasi memiliki dua peran pengguna, yaitu **Admin** dan **Kasir**, sehingga hak akses dapat dipisahkan dengan jelas. Setiap transaksi otomatis mengurangi stok produk, menghasilkan struk yang dapat dicetak, dan menyimpan riwayat penjualan untuk kebutuhan laporan.

---

## Fitur

### Untuk Admin

| Fitur | Keterangan |
| --- | --- |
| Dashboard | Ringkasan total produk, pendapatan hari ini, transaksi hari ini, dan pendapatan bulan ini |
| Manajemen User | Tambah, ubah, dan hapus akun pengguna beserta role-nya |
| Manajemen Kategori | CRUD kategori produk |
| Manajemen Produk | CRUD produk, upload gambar, dan pantau stok |
| Tambah Stok | Penambahan stok produk tanpa mengubah data lain |
| Monitoring Stok | Peringatan produk stok menipis dan produk habis |
| Produk Terlaris | Daftar 5 produk terlaris berdasarkan jumlah terjual |
| Kelola Transaksi | Lihat, edit, cetak struk, dan hapus transaksi |

### Untuk Kasir

| Fitur | Keterangan |
| --- | --- |
| Dashboard | Ringkasan aktivitas penjualan harian dan bulanan |
| Buat Transaksi | Pencarian produk, keranjang belanja, hitung total otomatis |
| Pembayaran | Input uang bayar dan perhitungan kembalian otomatis |
| Cetak Struk | Struk transaksi siap cetak (optimasi `@media print`) |
| Riwayat Transaksi | Melihat detail transaksi yang pernah dibuat |

### Fitur Umum

- Autentikasi login dengan email dan password
- Otorisasi berbasis role (`admin` dan `kasir`)
- Mode gelap / terang yang tersimpan di `localStorage`
- Pagination pada data produk, kategori, dan transaksi
- Pengembalian stok otomatis saat transaksi dihapus
- Tampilan responsif berbasis AdminLTE 3

---

## Teknologi yang Digunakan

| Kategori | Teknologi |
| --- | --- |
| Framework | Laravel 11 |
| Bahasa | PHP 8.2+ |
| Database | SQLite (default), MySQL/MariaDB (opsional) |
| Frontend | Blade, AdminLTE 3, Bootstrap 4 |
| Ikon & Font | Font Awesome 5, Google Fonts (Inter) |
| Build Tool | Vite, NPM, Tailwind CSS |
| Library Tambahan | realrashid/sweet-alert |

---

## Kebutuhan Sistem

Pastikan perangkat sudah terpasang:

- **PHP** >= 8.2 dengan ekstensi umum Laravel (`pdo`, `mbstring`, `openssl`, `tokenizer`, `xml`, `ctype`, `json`, `bcmath`, `fileinfo`)
- **Composer** >= 2.x
- **Node.js** >= 18 dan **NPM** (opsional, untuk build asset)
- **Git**

---

## Instalasi

### 1. Clone repositori

```bash
git clone https://github.com/niauuu/Kasir.git
cd Kasir/kasir-anjania
```

### 2. Install dependency PHP

```bash
composer install
```

### 3. Salin file environment

```bash
cp .env.example .env
```

### 4. Generate application key

```bash
php artisan key:generate
```

### 5. Siapkan database

Aplikasi menggunakan **SQLite** secara default. Buat file database jika belum ada:

```bash
touch database/database.sqlite
```

Jika ingin memakai MySQL, ubah konfigurasi berikut pada `.env`:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=kasir_anjania
DB_USERNAME=root
DB_PASSWORD=
```

### 6. Jalankan migrasi

```bash
php artisan migrate
```

### 7. Isi data user default

```bash
php artisan db:seed --class=UserSeeder
```

### 8. Buat symbolic link storage (untuk gambar produk)

```bash
php artisan storage:link
```

### 9. Build asset (opsional)

Asset AdminLTE sudah tersedia di `public/vendor/admin`, sehingga langkah ini opsional:

```bash
npm install
npm run build
```

---

## Akun Default

Setelah menjalankan `UserSeeder`, tersedia akun berikut:

| Role | Email | Password |
| --- | --- | --- |
| Admin | `admin@kasirpintar.test` | `password123` |
| Kasir | `kasir@kasirpintar.test` | `kasir123` |

> **Penting:** Segera ubah password default melalui menu **Manajemen User** setelah aplikasi digunakan.

---

## Menjalankan Aplikasi

Jalankan development server Laravel:

```bash
php artisan serve
```

Buka browser pada alamat:

```text
http://127.0.0.1:8000
```

Halaman akan otomatis diarahkan ke halaman login, kemudian ke dashboard setelah berhasil masuk.

---

## Struktur Proyek

```text
kasir-anjania/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── AdminAuthController.php
│   │   │   ├── AdminDashboardController.php
│   │   │   ├── AdminKategoriController.php
│   │   │   ├── AdminProdukController.php
│   │   │   ├── AdminTransaksiController.php
│   │   │   ├── AdminUserController.php
│   │   │   └── Controller.php
│   │   └── Middleware/
│   │       └── EnsureRole.php
│   ├── Models/
│   │   ├── Kategori.php
│   │   ├── Produk.php
│   │   ├── Transaksi.php
│   │   ├── TransaksiDetail.php
│   │   └── User.php
│   └── Providers/
│       └── AppServiceProvider.php
├── bootstrap/
│   └── app.php
├── config/                  # Konfigurasi Laravel
├── database/
│   ├── factories/
│   ├── migrations/
│   └── seeders/
│       ├── DatabaseSeeder.php
│       └── UserSeeder.php
├── public/
│   ├── assets/
│   │   ├── css/theme.css    # Tema Soft Glam Purple
│   │   └── js/theme.js      # Toggle mode gelap/terang
│   ├── vendor/admin/        # Asset AdminLTE 3
│   └── index.php
├── resources/
│   ├── css/
│   ├── js/
│   └── views/
│       ├── admin/
│       │   ├── auth/login.blade.php
│       │   ├── dashboard/index.blade.php
│       │   ├── kategori/
│       │   ├── layouts/
│       │   ├── produk/
│       │   ├── transaksi/
│       │   └── user/
│       ├── template.blade.php
│       └── welcome.blade.php
├── routes/
│   ├── console.php
│   ├── web.php
│   └── index.blade.php
├── storage/
├── tests/
├── .env.example
├── artisan
├── composer.json
├── package.json
└── README.md
```

---

## Alur Penggunaan

### Admin

1. Login menggunakan akun admin.
2. Tambahkan **kategori** terlebih dahulu.
3. Tambahkan **produk** dan tentukan kategori, harga, stok, serta gambar.
4. Buat akun **kasir** melalui menu **Manajemen User** bila diperlukan.
5. Pantau penjualan dan stok melalui **Dashboard** dan **Manajemen Produk**.

### Kasir

1. Login menggunakan akun kasir.
2. Buka menu **Kelola Transaksi** lalu pilih **Buat Transaksi**.
3. Cari produk, masukkan jumlah, dan masukkan nama pembeli.
4. Isi uang bayar, lalu simpan transaksi.
5. Struk otomatis ditampilkan dan dapat dicetak melalui tombol **Cetak Struk**.

---

## Skema Database

### Tabel Utama

| Tabel | Deskripsi |
| --- | --- |
| `users` | Data pengguna beserta kolom `role` (`admin`/`kasir`) |
| `kategoris` | Data kategori produk |
| `produks` | Data produk, relasi ke `kategoris`, stok, harga, gambar |
| `transaksis` | Header transaksi (kasir, pembeli, total, uang bayar, kembalian) |
| `transaksi_details` | Detail item transaksi (produk, qty, harga, subtotal) |

### Relasi

```text
Kategori  1 ──── N  Produk
User      1 ──── N  Transaksi
Transaksi 1 ──── N  TransaksiDetail
Produk    1 ──── N  TransaksiDetail
```

- Menghapus transaksi akan mengembalikan stok produk secara otomatis.
- Harga dan subtotal pada detail transaksi disimpan sebagai *snapshot* saat transaksi terjadi.
- Perubahan stok produk hanya melalui transaksi atau fitur **Tambah Stok**.

---

## Daftar Route

### Autentikasi

| Method | URI | Nama | Keterangan |
| --- | --- | --- | --- |
| GET | `/` | - | Redirect ke dashboard |
| GET | `/login` | `login` | Halaman login |
| POST | `/login` | `login.action` | Proses login |
| POST | `/logout` | `logout` | Proses logout |

### Admin (butuh login)

| Method | URI | Keterangan |
| --- | --- | --- |
| GET | `/admin/dashboard` | Dashboard |
| Resource | `/admin/kategori` | CRUD kategori (khusus admin) |
| Resource | `/admin/produk` | CRUD produk (khusus admin) |
| POST | `/admin/produk/{produk}/tambah-stok` | Tambah stok produk |
| Resource | `/admin/user` | CRUD user (khusus admin) |
| GET | `/admin/transaksi` | Daftar transaksi |
| GET | `/admin/transaksi/create` | Form transaksi baru |
| POST | `/admin/transaksi` | Simpan transaksi |
| GET | `/admin/transaksi/{transaksi}/struk` | Cetak struk |
| GET | `/admin/transaksi/{transaksi}/edit` | Edit transaksi |
| PUT | `/admin/transaksi/{transaksi}` | Update transaksi |
| GET | `/admin/transaksi/{transaksi}` | Detail transaksi |
| DELETE | `/admin/transaksi/{transaksi}` | Hapus transaksi |

---

## Tema dan Tampilan

Aplikasi menggunakan dua lapisan tampilan:

1. **AdminLTE 3** sebagai kerangka utama (`public/vendor/admin`).
2. **`public/assets/css/theme.css`** sebagai *override layer* bertema **Soft Glam Purple**.

Fitur tema:

- Palet warna ungu lembut yang konsisten
- Dukungan **mode gelap** melalui class `dark` pada elemen `<html>`
- Preferensi tema disimpan pada `localStorage` dengan kunci `kp-theme`
- Ikon toggle berubah otomatis antara bulan dan matahari

---

## Catatan Keamanan

- Password disimpan menggunakan `Hash` bawaan Laravel.
- Semua form dilindungi CSRF token (`@csrf`).
- Middleware `role` membatasi akses menu admin hanya untuk role `admin`.
- Validasi input diterapkan pada seluruh controller (produk, kategori, user, dan transaksi).
- Segera ganti kredensial default sebelum digunakan di lingkungan produksi.
- Atur `APP_DEBUG=false` dan `APP_ENV=production` saat deploy.

---

## Lisensi

Proyek ini dirilis di bawah lisensi **MIT**. Anda bebas menggunakan, memodifikasi, dan mendistribusikan ulang dengan tetap mencantumkan lisensi aslinya.

---

<div align="center">

Dibuat untuk memudahkan pengelolaan kasir dan penjualan.

**Kasir Anjania** &middot; Sistem Kasir &amp; Point of Sale

</div>
