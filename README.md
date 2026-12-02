<div align="center">

# Kasir Anjania

Aplikasi sistem kasir (Point of Sale) berbasis Laravel.

[![Laravel](https://img.shields.io/badge/Laravel-11.x-FF2D20?logo=laravel&logoColor=white)](https://laravel.com)
[![PHP](https://img.shields.io/badge/PHP-8.2%2B-777BB4?logo=php&logoColor=white)](https://www.php.net)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](kasir-anjania/README.md#lisensi)

</div>

---

Seluruh kode proyek berada di dalam folder [`kasir-anjania/`](kasir-anjania).

Dokumentasi lengkap, fitur, cara instalasi, akun default, dan struktur proyek tersedia di:

**[kasir-anjania/README.md](kasir-anjania/README.md)**

### Mulai Cepat

```bash
cd kasir-anjania
composer install
cp .env.example .env
php artisan key:generate
touch database/database.sqlite
php artisan migrate
php artisan db:seed --class=UserSeeder
php artisan storage:link
php artisan serve
```

Akun default:

| Role | Email | Password |
| --- | --- | --- |
| Admin | `admin@kasirpintar.test` | `password123` |
| Kasir | `kasir@kasirpintar.test` | `kasir123` |
