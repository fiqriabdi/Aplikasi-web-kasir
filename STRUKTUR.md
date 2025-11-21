## Scan

<pre>   
proyek-kasir/
├── public/                 # Folder yang dapat diakses publik (file front-end statis)
│   ├── css/                # File CSS (style.css, bootstrap.min.css, dll)
│   ├── js/                 # File JavaScript (main.js, scanner.js, library Vue/React, dll)
│   ├── img/                # File gambar (foto produk, logo, ikon, dll)
│   └── index.php           # File masuk utama (entry point)
|
├── application/ # (atau 'app/' di beberapa framework) Logika utama aplikasi
│ ├── controllers/ # (atau 'http/controllers/') Menangani permintaan pengguna
│ │ ├── KasirController.php
│ │ ├── ProdukController.php
│ │ └── LaporanController.php
│ |
│ ├── models/ # (atau 'Models/') Berinteraksi dengan database
│ │ ├── ProdukModel.php
│ │ ├── TransaksiModel.php
│ │ └── UserModel.php
│ |
│ ├── views/ # Template tampilan (file HTML/Blade/Twig/JSX/Vue)
│ │ ├── layout/ # Tata letak utama (header, sidebar, footer)
│ │ ├── kasir/ # Tampilan khusus kasir (transaksi, menu)
│ │ ├── produk/ # Tampilan manajemen produk
│ │ └── laporan/ # Tampilan laporan
│ |
│ └── libraries/ # (atau 'Services/') Kelas atau layanan tambahan (misalnya, library scanner barcode)
|
├── system/ # (atau 'vendor/') File sistem framework atau pustaka pihak ketiga (dependency)
|
├── database/ # File terkait database
│ ├── migrations/ # Skrip pembuatan tabel database
│ └── seeds/ # Skrip data awal (dummy data)
|
├── routes/ # Definisi rute URL aplikasi
│ └── web.php
|
├── config/ # File konfigurasi aplikasi (database, session, dll)
|
└── .env # Variabel lingkungan (informasi sensitif seperti kredensial DB)
</pre>

Struktur ini membantu memisahkan logika bisnis, tampilan antarmuka, dan interaksi data, membuat aplikasi lebih mudah dikelola dan dikembangkan
