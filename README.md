# Islamic Store

## Deskripsi Proyek

Proyek ini merupakan implementasi dari tugas akhir dalam mata kuliah Pemrograman Web Dasar. Website ini dibuat untuk memenuhi kebutuhan toko online sederhana yang menjual produk-produk Islami seperti buku, pakaian, dan aksesori. Proyek ini bertujuan untuk memberikan pengalaman belanja online yang mudah dan nyaman bagi pengguna.

## Struktur Direktori

```
Islamic-Store/
├── admin/           # Folder untuk halaman administrasi
├── assets/          # File aset seperti gambar, script, dll
├── css/             # File CSS
├── database/        # File terkait database
├── image/           # Gambar produk dan lain-lain
├── user/            # Folder untuk fitur user/pengguna
├── index.php        # Halaman utama website
├── koneksi.php      # File koneksi ke database
├── login.php        # Halaman login
├── logout.php       # Proses logout
├── README.md        # Dokumentasi proyek
```

## Fitur Utama

- Menampilkan daftar produk Islami
- Fitur login dan logout
- Manajemen produk (admin)
- Fitur keranjang belanja (shopping cart)
- Pengelolaan data pengguna

## Teknologi yang Digunakan

- PHP (Backend)
- MySQL (Database, diasumsikan dari adanya `koneksi.php` dan `database/`)
- HTML, CSS (Frontend)
- Struktur folder modular (admin, user, assets)

## Cara Menjalankan

1. Clone repository:
   ```bash
   git clone https://github.com/dnrfaqh/Islamic-Store.git
   ```
2. Pastikan web server (misal: XAMPP, LAMPP, dsb) sudah berjalan.
3. Letakkan folder Islamic-Store di direktori public web server (misal: `htdocs` di XAMPP).
4. Buat database sesuai kebutuhan di folder `database/` (cek file dan sesuaikan dengan `koneksi.php`).
5. Akses `http://localhost/Islamic-Store/index.php` melalui browser.

## Catatan

- Semua konfigurasi database dapat diatur di file `koneksi.php`.
- Untuk akses admin dan user, pastikan sudah ada datanya di database.

## Lisensi

Proyek ini dibuat untuk keperluan pembelajaran dan tugas akhir kuliah.
