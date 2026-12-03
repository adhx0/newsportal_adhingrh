## Instalasi

### 1. Clone Repository

Clone repository ke komputer lokal:

```bash
git clone https://github.com/adhx0/newsportal_adhingrh.git
```

Atau download repository dalam bentuk ZIP, kemudian ekstrak ke folder web server.

Untuk pengguna Laragon, letakkan folder project di:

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

### 3. Konfigurasi .htaccess

NewsPortal menyediakan dua konfigurasi `.htaccess` untuk lingkungan yang berbeda.

| **File** | **Penggunaan** |
|---|---|
| `.htaccess` | Laragon / localhost |
| `.htaccess-hosting` | Web Hosting |

**Keterangan file `.htaccess`:**

- `.htaccess` digunakan untuk konfigurasi Laragon/localhost dengan `RewriteBase /newsportal/`.
- `.htaccess-hosting` digunakan sebagai konfigurasi untuk web hosting dengan `RewriteBase /`.
- Saat melakukan deployment ke hosting, gunakan konfigurasi `.htaccess-hosting` dan ubah menjadi `.htaccess` kemudian upload di folder /htdocs/.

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

Di dalam repository terdapat file database:

```text
database/newsportal_db.sql
```

Untuk mengimpor database:

1. Buka phpMyAdmin.
2. Pilih database `newsportal_db`.
3. Buka tab **Import**.
4. Pilih file `newsportal_db.sql` dari folder `database`.
5. Klik **Import** atau **Go**.
6. Tunggu sampai proses import selesai.

Setelah berhasil, tabel-tabel yang dibutuhkan aplikasi akan dibuat secara otomatis.

### 6. Konfigurasi Koneksi Database

Buka file:

```text
config/koneksi.php
```

Sesuaikan konfigurasi database dengan pengaturan MySQL lokal:

```php
<?php

$host = 'localhost';
$port = '3306';
$db   = 'newsportal_db';
$user = 'root';
$pass = '';
```

Sesuaikan username dan password apabila konfigurasi MySQL di perangkat berbeda.

**Catatan:** Gunakan konfigurasi koneksi yang sesuai dengan struktur file `config/koneksi.php` pada repository. Cukup ubah nilai variabel di atas, jangan mengganti seluruh isi file.

### 7. Membuat Akun Administrator Pertama

Setelah database berhasil diimpor dan koneksi database sudah dikonfigurasi, buka alamat berikut melalui browser:

```text
http://localhost/newsportal/buat_user.php
```

File `buat_user.php` digunakan untuk membuat akun administrator pertama agar pengguna dapat login ke dashboard.

Setelah akun berhasil dibuat, buka halaman login:

```text
http://localhost/newsportal/auth/login.php
```

Login menggunakan akun administrator yang telah dibuat.

**Penting:** Jalankan `buat_user.php` hanya satu kali untuk membuat akun awal. Setelah berhasil, hapus file tersebut dari folder project untuk mencegah orang lain membuat akun administrator melalui file ini.

### 8. Jalankan NewsPortal

Buka alamat berikut:

```text
http://localhost/newsportal/
```

Aplikasi NewsPortal sekarang sudah dapat digunakan.

## Struktur Folder

Gambaran struktur project beserta fungsi setiap file:

```text
newsportal/
│
├── .htaccess                       # Konfigurasi URL rewriting, kompresi GZIP, dan browser caching (Laragon)
├── .htaccess-hosting               # Konfigurasi .htaccess khusus web hosting
├── buat_user.php                   # Membuat akun administrator pertama (hapus setelah dipakai)
├── detail.php                      # Detail artikel, video, komentar, dan balasan
├── index.php                       # Beranda: berita utama, terbaru, per kategori, dan pencarian
├── kategori.php                    # Daftar kategori dan daftar artikel per kategori (pagination)
├── README.md                       # Dokumentasi project
├── tentang.php                     # Halaman profil NewsPortal, redaksi, dan kebijakan pemberitaan
│
├── admin/                          # Panel administrator (wajib login)
│   ├── calendar.php                # Kalender popup yang tampil di dashboard
│   ├── dashboard.php               # Ringkasan statistik (artikel, kategori, komentar, user)
│   ├── footer.php                  # Footer admin, memuat Bootstrap JS dan CKEditor
│   ├── hapus.php                   # Proses hapus pengguna
│   ├── header.php                  # Header admin, memuat Bootstrap, ikon, font, dan CSS
│   ├── logout.php                  # Mengakhiri session lalu kembali ke halaman login
│   ├── reset-password.php          # Reset password pengguna oleh Super Admin
│   ├── sidebar.php                 # Menu navigasi samping sesuai role
│   ├── simpan.php                  # Proses tambah pengguna baru
│   ├── ubah-password.php           # Ubah password akun yang sedang login
│   ├── update.php                  # Proses edit data pengguna
│   ├── user.php                    # Kelola pengguna (khusus Super Admin)
│   │
│   ├── artikel/
│   │   ├── edit.php                # Form dan proses edit artikel
│   │   ├── hapus.php               # Proses hapus artikel beserta file thumbnail
│   │   ├── index.php               # Daftar artikel
│   │   └── tambah.php              # Form dan proses tambah artikel + upload thumbnail
│   │
│   ├── kategori/
│   │   ├── edit.php                # Form dan proses edit kategori
│   │   ├── hapus.php               # Proses hapus kategori
│   │   ├── index.php               # Daftar kategori berita
│   │   └── tambah.php              # Form dan proses tambah kategori
│   │
│   └── komentar/
│       ├── hapus.php               # Proses hapus komentar
│       └── index.php               # Daftar komentar untuk dimoderasi
│
├── assets/
│   ├── css/
│   │   ├── dark-mode.css           # Styling untuk tampilan dark mode
│   │   └── style.css               # Stylesheet utama halaman publik dan admin
│   │
│   ├── img/
│   │   └── favicon.png             # Ikon website
│   │
│   └── js/
│       └── theme.js                # Pengaturan tema dan dark mode
│
├── auth/
│   └── login.php                   # Halaman dan proses login
│
├── config/
│   ├── base_url.php                # Menentukan BASE_URL otomatis dari lokasi folder project
│   └── koneksi.php                 # Koneksi database (PDO)
│
├── database/
│   └── newsportal_db.sql           # File database untuk di-import ke phpMyAdmin
│
├── includes/                       # Bagian yang dipakai bersama oleh banyak halaman
│   ├── auth.php                    # Pemeriksaan login dan role pengguna
│   ├── footer.php                  # Footer halaman publik dan Bootstrap JS
│   ├── header.php                  # Header halaman publik (meta, CSS, favicon)
│   ├── helpers.php                 # Fungsi bantu: e(), assetUrl(), redirect(), waktu_lalu(), renderNewsCard(), dll.
│   ├── media.php                   # Mengubah URL YouTube dan MP4 menjadi pemutar video
│   ├── navbar.php                  # Navbar halaman publik dan kolom pencarian
│   └── upload.php                  # Validasi, resize, simpan, dan hapus file thumbnail
│
└── uploads/                        # Thumbnail artikel (artikel_<kode-acak>.jpg/png/webp)
```

## Catatan

- Pastikan database berhasil diimpor sebelum menjalankan aplikasi.
- Pastikan konfigurasi koneksi database sudah benar.
- Pastikan folder `uploads` memiliki izin tulis jika aplikasi digunakan untuk mengunggah gambar.
- Hapus `buat_user.php` setelah akun administrator pertama berhasil dibuat.
- Jangan mengunggah konfigurasi database yang berisi password server produksi ke repository publik.
