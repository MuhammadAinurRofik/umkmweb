# 🍼 LilBaby — Baby Essentials E-Commerce Web Application

Aplikasi web *e-commerce* perlengkapan bayi dan anak yang dibangun menggunakan **Laravel (MVC Architecture)**, **Blade Templating**, **Tailwind CSS**, dan **MySQL**[cite: 13]. Proyek ini dirancang untuk memudahkan pelanggan menjelajahi katalog produk kebutuhan bayi berdasarkan kategori, mengelola keranjang belanja berbasis *session*, serta melakukan pemesanan langsung terintegrasi dengan **WhatsApp**[cite: 13].

![LilBaby Banner](public/images/babyimg.png)

---

## 📋 Daftar Halaman & Fitur Utama

| No | Halaman / Modul | Fitur Utama | Controller / View |
| :--- | :--- | :--- | :--- |
| 1 | **Beranda (Home)** | *Hero banner* utama, ringkasan kategori unggulan (*Pakaian Bayi*, *Mainan Edukatif*, *Perlengkapan Tidur*), dan navigasi cepat ke katalog. | `resources/views/home/index.blade.php` |
| 2 | **Katalog Produk (Products)** | Menampilkan seluruh produk dari database, filter berdasarkan 4 kategori (`Baju`, `Mainan`, `Perlengkapan Tidur`, `Perlengkapan Lainnya`), serta panduan cara pemesanan (*popup modal*). | `ProductController.php` & `products/index.blade.php` |
| 3 | **Keranjang Belanja (Cart)** | Menyimpan item belanja ke dalam *Laravel Session*, mengubah kuantitas produk secara *real-time*, menghapus item, dan kalkulasi total harga otomatis. | `CartController.php` & `cart/index.blade.php` |
| 4 | **Checkout via WhatsApp** | Menghasilkan tautan `wa.me` otomatis berisi rincian daftar barang, jumlah pesanan, dan total harga untuk diteruskan langsung ke penjual. | `resources/views/cart/index.blade.php` |

---

## 📸 Tangkapan Layar (Screenshots)

| Halaman Utama (Home) | Katalog & Filter Produk | Keranjang Belanja & Checkout WA |
| :---: | :---: | :---: |
| ![Home Page](public/images/screenshot-home.png) | ![Products Page](public/images/screenshot-products.png) | ![Cart Page](public/images/screenshot-cart.png) |

---

## ✨ Fitur Unggulan

- **Katalog Dinamis & Filter Kategori:** Data produk dikelola melalui migrasi dan *seeder* database MySQL, memungkinkan pengunjung menyaring produk secara instan berdasarkan kategori kebutuhan bayi (`baju`, `mainan`, `perlengkapan_tidur`, dan `perlengkapan_lain`)[cite: 13].
- **Session-Based Shopping Cart:** Pengunjung dapat menambahkan produk ke keranjang, memperbarui jumlah beli, atau menghapus barang tanpa perlu registrasi akun yang rumit[cite: 13].
- **Direct WhatsApp Order Integration:** Sistem secara otomatis menyusun format pesan pesanan lengkap beserta rincian harga dan total belanja yang siap dikirimkan ke nomor WhatsApp penjual dalam satu klik[cite: 13].
- **Antarmuka Modern & Responsif:** Dibangun menggunakan **Tailwind CSS** dan **Font Awesome** dengan palet warna lembut yang ramah pengguna di berbagai ukuran layar[cite: 13].

---

## 📂 Struktur Direktori

```text
├── app/
│   ├── Http/
│   │   └── Controllers/
│   │       ├── CartController.php         # Logika tambah, update, hapus & hitung total keranjang
│   │       └── ProductController.php      # Logika tampilan katalog & filter kategori produk
│   └── Models/
│       └── Product.php                    # Model Eloquent untuk tabel products
├── database/
│   ├── migrations/
│   │   └── 2024_12_15_043535_create_products_table.php  # Skema tabel products
│   └── seeders/
│       ├── DatabaseSeeder.php             # Seeder utama aplikasi
│       └── ProductSeeder.php              # Data awal katalog perlengkapan bayi
└── resources/
    └── views/
        ├── layouts/
        │   └── app.blade.php              # Master layout utama
        ├── partials/
        │   ├── navbar.blade.php           # Navigasi atas & ikon keranjang
        │   └── footer.blade.php           # Footer & tautan media sosial
        ├── home/
        │   └── index.blade.php            # Tampilan halaman beranda
        ├── products/
        │   └── index.blade.php            # Tampilan daftar produk & filter
        └── cart/
            └── index.blade.php            # Tampilan keranjang belanja & tombol WhatsApp
