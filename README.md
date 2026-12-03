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

Untuk menjalankan project di Laragon atau XAMPP, gunakan file `.htaccess` dengan konfigurasi:

```apache
RewriteBase /newsportal/
```

Pastikan file `.htaccess` berada di folder utama project, sejajar dengan `index.php`.

Untuk penggunaan di web hosting, gunakan konfigurasi dari file `.htaccess-hosting`. Sesuaikan `RewriteBase` menjadi `/`, kemudian ubah nama file menjadi `.htaccess` saat mengunggah project ke hosting.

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

## Catatan

- Pastikan database berhasil diimpor sebelum menjalankan aplikasi.
- Pastikan konfigurasi koneksi database sudah benar.
- Pastikan folder `uploads` memiliki izin tulis jika aplikasi digunakan untuk mengunggah gambar.
- Hapus `buat_user.php` setelah akun administrator pertama berhasil dibuat.
- Jangan mengunggah konfigurasi database yang berisi password server produksi ke repository publik.
