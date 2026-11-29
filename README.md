# Simbara Coffee — Point of Sales & Cashier System

Aplikasi Point of Sales (POS) dan kasir berbasis web yang dibangun sebagai proyek akhir (Final Project) program **Fullstack Web Development Bootcamp Aksademy**. Dirancang untuk membantu operasional kedai kopi mulai dari transaksi kasir, pemantauan stok *real-time*, hingga pengelolaan sistem oleh admin.

## Live Demo
- **Frontend**: [https://cashier-simbara.vercel.app](https://cashier-simbara.vercel.app)

## Demo Credentials
> Gunakan kredensial berikut untuk mencoba aplikasi secara langsung (atau gunakan fitur **Demo Access** di halaman login).

| Role | Username / Email | Password | Akses |
| :--- | :--- | :--- | :--- |
| **Admin** | `admin` | `admin123` | Kontrol penuh (kelola menu, stok, laporan, pengguna, dan fitur sistem) |
| **Kasir** | `kasir1` | `kasir123` | Operasional POS (transaksi penjualan, cek stok & notifikasi shift) |

## Fitur Utama
- **Autentikasi & Role-Based Access**: Pemisahan hak akses antara *Admin* (manajemen sistem penuh) dan *Kasir* (operasional transaksi).
- **Quick Demo Access**: Fitur isi otomatis akun demo (*Admin* & *Kasir*) pada halaman login untuk mempermudah pengujian.
- **Pencarian & Katalog Menu**: Pencarian item menu cepat dan alur transaksi kasir yang responsif.
- **Notifikasi Stok Real-Time**: Peringatan otomatis untuk stok menipis atau habis beserta info shift aktif.
- **Manajemen Operasional (Admin)**: Pengelolaan data produk, stok, dan kontrol sistem secara menyeluruh.

## Tech Stack
- **Frontend**: React, Vite, Tailwind CSS, React Icons
- **Backend & Database**: REST API terpisah (Node.js / Express.js & Relational Database)

## Menjalankan Frontend Secara Lokal

Repositori ini berisi kode **frontend** (React + Vite) dan membutuhkan **backend API** yang berjalan terpisah untuk autentikasi dan data transaksi.

1. **Clone repositori**

    git clone https://github.com/imrand8/web_cashier.git
    cd web_cashier

2. **Install dependensi**

    npm install

3. **Konfigurasi Environment Variable** 

    Buat file `.env` di root proyek dan isi dengan:
        VITE_API_URL=http://localhost:5000

4. **Jalankan server pengembangan**

    npm run dev
    