# NewsPortal

NewsPortal adalah aplikasi portal berita berbasis PHP Native dan MySQL. Aplikasi ini menyediakan fitur pengelolaan artikel, kategori berita, komentar, serta dashboard administrator untuk mengelola konten website.

## 🚀 Demo Website

👉 [NewsPortal - Live Website](https://newsportal.gt.tc/)

## Fitur

- **Manajemen Artikel** — Membuat, mengedit, dan menghapus artikel berita dengan editor teks, upload thumbnail, dan embed video (YouTube/MP4).
- **Manajemen Kategori** — Mengelola kategori berita.
- **Manajemen Pengguna** — Mengelola akun pengguna dan hak akses (`super_admin`, `admin`, `user`).
- **Komentar dan Balasan** — Pengunjung dapat memberikan komentar dan membalas komentar.
- **Pencarian Berita** — Pencarian di beranda dan di dalam halaman kategori.
- **Dashboard Admin** — Halaman khusus administrator untuk mengelola konten.
- **Autentikasi** — Login dan pengelolaan hak akses pengguna.
- **Dark Mode** — Mode gelap yang dapat diaktifkan secara manual pada halaman publik, login, dan administrator.
- **URL Rewriting** — Menghilangkan ekstensi `.php` dari URL website menggunakan Apache mod_rewrite.
- **Optimasi Website** — Kompresi GZIP/DEFLATE dan browser caching untuk meningkatkan performa website.

## Teknologi

- PHP Native
- MySQL / MariaDB
- HTML5
- CSS3
- Bootstrap 5
- JavaScript
- Apache Web Server

## Persyaratan

Pastikan perangkat sudah memiliki:

- PHP 8.0 atau versi yang kompatibel dengan project.
- MySQL 8+ atau MariaDB 10.2+.
- Apache Web Server.
- Modul Apache `mod_rewrite`.
- Laragon atau XAMPP.
- Browser web.

## Instalasi Lokal

### 1. Clone Repository

Clone repository ke komputer lokal:

```bash
git clone https://github.com/adhx0/newsportal_adhingrh.git
```

Atau download repository dalam bentuk ZIP, kemudian ekstrak ke folder web server.

Untuk pengguna Laragon:

```text
C:\laragon\www\newsportal
```

Untuk pengguna XAMPP:

```text
C:\xampp\htdocs\newsportal
```

### 2. Jalankan Web Server dan Database

Buka Laragon atau XAMPP, kemudian jalankan:

- Apache
- MySQL

Pastikan modul Apache `mod_rewrite` sudah aktif dan konfigurasi `AllowOverride All` sudah diterapkan pada document root.

### 3. Konfigurasi .htaccess

NewsPortal menyediakan dua konfigurasi `.htaccess` untuk lingkungan yang berbeda.

| File | Penggunaan |
|---|---|
| `.htaccess` | Laragon / localhost |
| `.htaccess-hosting` | Your Hosting |

Untuk menjalankan project di Laragon, gunakan file `.htaccess` dengan konfigurasi:

```apache
RewriteBase /newsportal/
```

Pastikan file `.htaccess` berada di folder utama project, sejajar dengan `index.php`.

### 4. Buat Database

Buka phpMyAdmin melalui browser:

```text
http://localhost/phpmyadmin
```

Buat database baru dengan nama:

```text
newsportal_db
```

### 5. Import Database

File database tersedia di:

```text
database/newsportal_db.sql
```

Untuk mengimpor database:

1. Buka phpMyAdmin.
2. Pilih database `newsportal_db`.
3. Buka tab **Import**.
4. Pilih file `newsportal_db.sql`.
5. Klik **Import** atau **Go**.
6. Tunggu sampai proses import selesai.

Setelah berhasil, tabel-tabel yang dibutuhkan aplikasi akan dibuat secara otomatis.

### 6. Konfigurasi Koneksi Database

Buka file:

```text
config/koneksi.php
```

Sesuaikan konfigurasi database dengan pengaturan MySQL lokal.

Contoh konfigurasi:

```php
$host = 'localhost';
$port = '3306';
$db   = 'newsportal_db';
$user = 'root';
$pass = '';
```

Sesuaikan username dan password apabila konfigurasi MySQL di perangkat berbeda.

**Catatan:** Gunakan konfigurasi koneksi yang sesuai dengan struktur file `config/koneksi.php` pada repository. Cukup sesuaikan nilai konfigurasi database, jangan mengganti seluruh isi file.

### 7. Membuat Akun Administrator Pertama

Setelah database berhasil diimpor dan koneksi database sudah dikonfigurasi, buka alamat berikut:

```text
http://localhost/newsportal/buat_user.php
```

File `buat_user.php` digunakan untuk membuat akun administrator pertama agar pengguna dapat login ke dashboard.

Setelah akun berhasil dibuat, buka halaman login:

```text
http://localhost/newsportal/auth/login
```

Login menggunakan akun administrator yang telah dibuat.

**Penting:** Jalankan `buat_user.php` hanya satu kali untuk membuat akun awal. Setelah akun berhasil dibuat, hapus file tersebut dari folder project untuk mencegah orang lain membuat akun administrator melalui file ini.

### 8. Jalankan NewsPortal

Buka alamat berikut:

```text
http://localhost/newsportal/
```

Aplikasi NewsPortal sekarang sudah dapat digunakan.

## Deployment ke InfinityFree

NewsPortal dapat di-deploy menggunakan layanan hosting InfinityFree.

### 1. Upload File Project

Masuk ke File Manager InfinityFree dan buka folder:

```text
htdocs/
```

Upload seluruh file dan folder project NewsPortal ke dalam `htdocs`.

Pastikan struktur folder menjadi:

```text
htdocs/
├── .htaccess
├── index.php
├── kategori.php
├── detail.php
├── tentang.php
├── admin/
├── assets/
├── auth/
├── config/
├── database/
├── includes/
└── uploads/
```

Jangan mengunggah folder `newsportal` sebagai subfolder jika ingin menggunakan domain langsung tanpa tambahan `/newsportal/`.

### 2. Konfigurasi .htaccess Hosting

Gunakan file:

```text
.htaccess-hosting
```

Ganti nama file tersebut menjadi:

```text
.htaccess
```

Pastikan konfigurasi rewrite menggunakan:

```apache
RewriteBase /
```

Jangan menggunakan `RewriteBase /newsportal/` karena project berada langsung di dalam `htdocs`.

Simpan file `.htaccess` di root `htdocs`.

### 3. Buat Database Hosting

Buka panel kontrol InfinityFree, kemudian masuk ke bagian MySQL Databases.

Buat database baru dan catat informasi berikut:

- Database Hostname
- Database Name
- Database Username
- Database Password

Informasi tersebut diperlukan untuk konfigurasi koneksi database.

### 4. Import Database

Buka phpMyAdmin melalui panel InfinityFree.

Import file:

```text
database/newsportal_db.sql
```

Pastikan database yang dipilih sudah benar sebelum melakukan import.

### 5. Konfigurasi Koneksi Database Hosting

Buka file:

```text
config/koneksi.php
```

Sesuaikan konfigurasi dengan informasi database dari InfinityFree.

Jangan menggunakan konfigurasi database lokal Laragon pada hosting.

### 6. Konfigurasi BASE_URL

Buka file:

```text
config/base_url.php
```

Pastikan URL dasar website mengarah ke domain hosting:

```text
https://newsportal.gt.tc
```

Jangan menambahkan `/newsportal` jika file project berada langsung di dalam `htdocs`.

### 7. Pengujian Website

Setelah seluruh konfigurasi selesai, lakukan pengujian melalui browser:

```text
https://newsportal.gt.tc/
https://newsportal.gt.tc/kategori
https://newsportal.gt.tc/tentang
https://newsportal.gt.tc/auth/login
```

Pastikan halaman publik, login, dashboard administrator, upload gambar, komentar, dan fitur lainnya berjalan dengan normal.

**Catatan:** Jangan mengunggah file `buat_user.php` ke hosting setelah akun administrator pertama berhasil dibuat.

## URL Website

NewsPortal menggunakan URL tanpa ekstensi `.php` melalui Apache mod_rewrite.

| Halaman | URL |
|---|---|
| Beranda | `/` |
| Kategori | `/kategori` |
| Detail Artikel | `/detail?id=ID_ARTIKEL` |
| Tentang | `/tentang` |
| Login | `/auth/login` |
| Dashboard | `/admin/dashboard` |

File PHP asli tetap menggunakan ekstensi `.php`. Apache akan menangani pengalihan URL secara internal.

## Struktur Folder

Berikut gambaran struktur project beserta fungsi setiap file:

```text
newsportal/
│
├── admin/
│   ├── artikel/
│   │   ├── index.php
│   │   ├── tambah.php
│   │   ├── edit.php
│   │   └── hapus.php
│   │
│   ├── kategori/
│   │   ├── index.php
│   │   ├── tambah.php
│   │   ├── edit.php
│   │   └── hapus.php
│   │
│   ├── komentar/
│   │   ├── index.php
│   │   └── hapus.php
│   │
│   ├── calendar.php
│   ├── dashboard.php
│   ├── footer.php
│   ├── hapus.php
│   ├── header.php
│   ├── logout.php
│   ├── reset-password.php
│   ├── sidebar.php
│   ├── simpan.php
│   ├── ubah-password.php
│   ├── update.php
│   └── user.php
│
├── assets/
│   ├── css/
│   │   ├── dark-mode.css
│   │   └── style.css
│   │
│   ├── img/
│   │   └── favicon.png
│   │
│   └── js/
│       └── theme.js
│
├── auth/
│   └── login.php
│
├── config/
│   ├── base_url.php
│   └── koneksi.php
│
├── database/
│   └── newsportal_db.sql
│
├── includes/
│   ├── auth.php
│   ├── footer.php
│   ├── header.php
│   ├── helpers.php
│   ├── media.php
│   ├── navbar.php
│   └── upload.php
│
├── uploads/
│   └── artikel_<kode-acak>.jpg/png/webp
│
├── .htaccess
├── .htaccess-hosting
├── buat_user.php
├── detail.php
├── index.php
├── kategori.php
├── README.md
└── tentang.php
```

### Keterangan Folder dan File

| Folder / File | Fungsi |
|---|---|
| `admin/` | Panel administrator untuk mengelola konten dan pengguna |
| `admin/artikel/` | Pengelolaan artikel berita |
| `admin/kategori/` | Pengelolaan kategori berita |
| `admin/komentar/` | Moderasi komentar |
| `assets/css/` | Stylesheet utama dan dark mode |
| `assets/js/` | JavaScript untuk pengaturan tema |
| `assets/img/` | Gambar dan favicon website |
| `auth/` | Autentikasi pengguna |
| `config/` | Konfigurasi database dan URL |
| `database/` | File SQL untuk instalasi database |
| `includes/` | Komponen dan fungsi PHP yang digunakan bersama |
| `uploads/` | Penyimpanan thumbnail artikel |
| `.htaccess` | Konfigurasi Apache untuk localhost |
| `.htaccess-hosting` | Konfigurasi Apache untuk InfinityFree |
| `buat_user.php` | Membuat akun administrator pertama |
| `index.php` | Beranda dan pencarian berita |
| `detail.php` | Detail artikel, media, komentar, dan balasan |
| `kategori.php` | Halaman kategori dan daftar artikel |
| `tentang.php` | Halaman informasi NewsPortal |

## Catatan Penting

- Pastikan database berhasil diimpor sebelum menjalankan aplikasi.
- Pastikan konfigurasi koneksi database sudah benar.
- Pastikan folder `uploads` memiliki izin tulis untuk proses upload gambar.
- Pastikan Apache `mod_rewrite` aktif.
- Gunakan file `.htaccess` sesuai lingkungan yang digunakan.
- Jangan mengunggah konfigurasi database yang berisi password server produksi ke repository publik.
- Hapus `buat_user.php` setelah akun administrator pertama berhasil dibuat.
- Lakukan backup database dan file project secara berkala.

---

**Developer:** Adhi Nugroho

**Repository:** [github.com/adhx0/newsportal_adhingrh](https://github.com/adhx0/newsportal_adhingrh)

**Live Website:** [newsportal.gt.tc](https://newsportal.gt.tc/)