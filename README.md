# Tonggeret - Website Ulasan Film

![Demo Tonggeret](https://media1.giphy.com/media/v1.Y2lkPTc5MGI3NjExbHk3aDh0eDE4czRzMjN2aGpoa2RldmpyeGlzN3Z2ZWcwaG9sbDNyMiZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/9EWo7xLFa1tEYtu6yB/giphy.gif)

Tonggeret adalah sebuah website ulasan film yang memungkinkan pengguna untuk menemukan informasi mengenai film, membaca ulasan, dan memberikan rating. Proyek ini dibangun dengan framework CodeIgniter 4.

![alt text](image.png)

![alt text](image-1.png)

![alt text](image-2.png)

![alt text](image-3.png)
---

## 🚀 Fitur Utama

* **🎬 Katalog Film:** Menampilkan daftar film populer dan terbaru.
* **🔍 Pencarian Cepat:** Memungkinkan pengguna mencari film berdasarkan judul.
* **⭐ Halaman Detail:** Menampilkan informasi lengkap film seperti sinopsis, sutradara, aktor, dan rating.
* **✍️ Sistem Ulasan:** Pengguna (yang sudah login) dapat memberikan rating dan menulis ulasan untuk sebuah film.
* **👤 Manajemen Pengguna:** Fitur untuk register dan login pengguna.

---

## 🛠️ Teknologi yang Digunakan

* **Framework:** CodeIgniter 4
* **Bahasa:** PHP, JavaScript, HTML5, CSS3
* **Database:** MySQL
* **Server Lokal:** XAMPP

---

## 👨‍💻 Peran dan Tanggung Jawab Saya

Sebagai **Frontend dan Partial Backend Developer**, tanggung jawab utama saya dalam proyek ini meliputi:

* Membangun seluruh antarmuka pengguna (UI) dari awal menggunakan Blade Template Engine pada CodeIgniter 4.
* Merancang dan mengimplementasikan tampilan website agar intuitif, responsif, dan menarik bagi pengguna.
* Menangani sebagian logika backend, termasuk membuat skema database, mengelola proses CRUD (Create, Read, Update, Delete) untuk data film dan ulasan, serta mengimplementasikan sistem autentikasi pengguna.


---

## ## ⚙️ Cara Menjalankan Proyek Secara Lokal

Berikut adalah langkah-langkah untuk menginstal dan menjalankan proyek ini di lingkungan lokal Anda.

### ### ✅ Prasyarat
Sebelum memulai, pastikan Anda sudah memiliki perangkat lunak berikut terinstal di komputer Anda:
* **PHP** (versi 8.1 atau lebih baru)
* **Composer**
* **Server Lokal** (seperti XAMPP, MAMP, atau WAMP)
* **Git**

---
### ### 🚀 Instalasi
1.  **Clone Repository**
    Buka terminal atau Git Bash, lalu clone repository ini ke direktori lokal Anda.
    ```bash
    git clone [https://github.com/Atreus883/Tonggerett_final.git](https://github.com/Atreus883/Tonggerett_final.git)
    cd Tonggerett_final
    ```

2.  **Install Dependensi PHP**
    Jalankan Composer untuk mengunduh semua library yang dibutuhkan oleh proyek.
    ```bash
    composer install
    ```

3.  **Setup File `.env`**
    Salin file `env` menjadi `.env`. File ini digunakan untuk menyimpan semua konfigurasi environment Anda.
    ```bash
    cp env .env
    ```

4.  **Konfigurasi Database**
    * Buka file `.env` yang baru saja Anda buat dengan teks editor.
    * Pastikan server lokal Anda (XAMPP/MAMP) sudah berjalan.
    * Bisa gunakan file tonggeret.sql sebagai contoh database yang bisa di export
    * Buat database baru di **phpMyAdmin** dengan nama (contoh: `tonggeret`).
    * Sesuaikan konfigurasi database di dalam file `.env`:
        ```
        database.default.hostname = localhost
        database.default.database = tonggeret
        database.default.username = root
        database.default.password = 
        database.default.DBDriver = MySQLi
        ```
    * Pastikan Anda juga mengisi `TMDB_API_KEY` di dalam file `.env`.

5.  **Jalankan Migrasi Database**
    Perintah ini akan secara otomatis membuat semua tabel yang dibutuhkan di dalam database Anda.
    ```bash
    php spark migrate
    ```

6.  **Jalankan Server Development**
    Proyek Anda siap dijalankan! Gunakan perintah `spark` untuk memulai server.
    ```bash
    php spark serve
    ```
    Aplikasi sekarang berjalan dan bisa diakses di **http://localhost:8080**.

---