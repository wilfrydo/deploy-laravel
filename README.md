# Deployment `belajar-laravel` dengan Docker Compose

- **Nama:** Wilfrydo Nafesda Maran Pera
- **NIM:** 235314067
- **Program Studi:** Informatika, Universitas Sanata Dharma
- **Repositori Sumber:** https://github.com/iqbalroni/belajar-laravel

## Struktur Folder

```text
deploy-laravel/
├── belajar-laravel/        # Source code Laravel
│   └── .env.example        # Template konfigurasi (otomatis disalin menjadi .env)
├── Dockerfile              # Image PHP 8.2 + Apache + Composer
├── docker-compose.yml      # Orkestrasi container app & MySQL 8.0
└── README.md               # Panduan menjalankan project
```

## Kredensial Database

- **Database:** `belajar_laravel`
- **Username:** `wilfrydo_235314067`
- **Password:** `pass_wilfrydo_235314067`
- **Root Password:** `root_wilfrydo_235314067`

## Prasyarat

1. Git, serta Docker & Docker Compose (atau Docker Desktop) sudah terpasang dan aktif.
2. Port `8000` (web) dan `3306` (MySQL) sedang tidak digunakan layanan lain.

## Cara Menjalankan (Otomatis)

1. Clone repositori lalu masuk ke direktori project:
   ```bash
   git clone https://github.com/wilfrydo/deploy-laravel.git
   cd deploy-laravel
   ```
2. Build image dan jalankan container:
   ```bash
   docker compose up -d --build
   ```
   Perintah ini akan otomatis menunggu database `laravel_db` berstatus `healthy`, lalu menyalin `.env.example` menjadi `.env`, menjalankan `composer install`, `php artisan key:generate --force`, pengaturan permission `storage` & `bootstrap/cache`, `php artisan migrate --force`, dan menyalakan Apache.
3. Pantau proses inisialisasi (opsional):
   ```bash
   docker compose logs -f app
   ```
   Saat pertama kali dijalankan, `composer install` membutuhkan beberapa menit. Tunggu hingga migrasi selesai (`DONE`) dan Apache aktif, lalu tekan `Ctrl + C`.
4. Cek status container:
   ```bash
   docker compose ps
   ```
5. Buka aplikasi di browser:
   ```text
   http://localhost:8000
   ```

## Menghentikan Container

- Hentikan container (data database tetap tersimpan):
  ```bash
  docker compose down
  ```
- Hentikan container dan hapus volume database:
  ```bash
  docker compose down -v
  ```
