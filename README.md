# 🍪 Sweet Bakery — Sistem Informasi Pemesanan Kue Berbasis Web

**Sweet Bakery** adalah aplikasi *e-commerce* berbasis web yang dibangun menggunakan framework **Laravel** untuk mengelola operasional penjualan dan pemesanan kue secara daring. Sistem ini memisahkan hak akses antara **Pelanggan** (eksplorasi katalog produk, keranjang belanja, *checkout*, unggah bukti pembayaran, riwayat pesanan, dan cetak faktur) serta **Admin** (dasbor ringkasan, manajemen produk dan varian, manajemen kategori, pemrosesan pesanan, serta pengelolaan data pelanggan).

## ✨ Fitur Utama

### 🛍️ Modul Pelanggan (Customer)

* **Autentikasi & Profil Akun:** Registrasi pelanggan baru, *login*, lupa kata sandi, dan pengelolaan informasi profil pribadi.
* **Katalog & Detail Produk:** Penjelajahan daftar produk kue berdasarkan kategori beserta informasi detail dan pilihan varian produk.
* **Keranjang Belanja (*Shopping Cart*):** Penambahan produk ke keranjang, pembaruan kuantitas pesanan, dan penghapusan item.
* **Checkout & Pembayaran:** Pembuatan pesanan baru, pengunggahan bukti pembayaran, serta pemantauan status verifikasi pembayaran.
* **Riwayat Pesanan & Faktur:** Melihat daftar riwayat transaksi beserta detail pesanan yang dapat dicetak.

### 🛠️ Modul Administrator (Admin)

* **Dasbor Monitoring:** Ringkasan statistik penjualan, total pesanan, dan aktivitas toko secara menyeluruh.
* **Manajemen Produk & Varian:** Operasi CRUD (Tambah, Lihat, Ubah, Hapus) untuk data produk kue, kategori, stok, harga, foto produk, serta varian rasa/ukuran.
* **Manajemen Pesanan & Pembayaran:** Verifikasi bukti transfer pelanggan dan pembaruan status pemrosesan hingga pengiriman pesanan.
* **Manajemen Pelanggan & Admin:** Pengelolaan daftar akun pelanggan terdaftar dan hak akses administrator melalui *middleware* khusus (`AdminAuthMiddleware`).

## 🧰 Teknologi yang Digunakan

* **Backend:** PHP, Laravel Framework
* **Frontend:** Blade Templating Engine, HTML5, CSS3, Bootstrap 5, JavaScript
* **Database:** MySQL / MariaDB (dengan dukungan SQLite untuk pengujian lokal)
* **Tools Pendukung:** Composer, Vite / NPM, Git & GitHub

## 📁 Struktur Direktori Proyek

```text
sweet-bakery/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Admin/          # Controller pengelolaan dasbor, produk, pesanan, pelanggan
│   │   │   ├── User/           # Controller katalog, keranjang, checkout, pembayaran, riwayat
│   │   │   └── AuthController.php
│   │   └── Middleware/         # AdminAuthMiddleware untuk proteksi rute admin
│   └── Models/                 # Eloquent ORM (Admin, Kategori, Keranjang, Pelanggan, Pembayaran, Pesanan, PesananDetail, Produk, ProdukVarian, User)
├── config/                     # Konfigurasi aplikasi, autentikasi, database, dan filesystem
├── database/
│   ├── migrations/             # Skema migrasi tabel basis data
│   └── seeders/                # Data awal sistem (AdminSeeder & DatabaseSeeder)
├── docs/                       # Dokumentasi sistem dan tangkapan layar aplikasi
├── public/                     # Aset publik, logo, dan symbolic link storage
├── resources/
│   └── views/
│       ├── admin/              # Antarmuka halaman administrator
│       ├── customer/           # Antarmuka halaman pelanggan
│       └── layouts/            # Template tata letak utama
└── routes/
    └── web.php                 # Definisi rute web pelanggan dan admin
```

## 📸 Tangkapan Layar Aplikasi (Screenshots)

> *Simpan hasil tangkapan layar ke dalam folder `docs/screenshots/` di repositori agar tampil otomatis pada bagian ini.*

| Halaman Pelanggan | Halaman Admin | 
| :---: | :---: | 
| ![Beranda & Katalog](docs/screenshots/customer-catalog.png) | ![Dasbor Admin](docs/screenshots/admin-dashboard.png) | 
| *Tampilan Katalog Produk Sweet Bakery* | *Tampilan Dasbor Pengelolaan Admin* | 

## 👥 Tim Pengembang (Capstone Project)

Proyek ini disusun untuk memenuhi tugas **Capstone Project Pengembangan Sistem Informasi** — Program Studi Sistem Informasi, Universitas Teknologi Digital Indonesia (UTDI):

* **Claritsa Juana Agsatie** (NIM: `245610008`)
* **Faiz Rizkiawan** (NIM: `245610009`)
* **Octovia Ayu Pusparani** (NIM: `245610010`)

## 📄 Lisensi

Proyek ini dikembangkan untuk keperluan akademik dan pembelajaran mata kuliah Capstone Project Pengembangan Sistem Informasi.