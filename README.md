# Sistem E-Register Rawat Jalan Puskesmas

Sistem ini adalah aplikasi web untuk **registrasi rawat jalan** di Puskesmas, dibangun menggunakan **Laravel 12** Dengan**React Starterkit**. Sistem ini memudahkan proses pendaftaran pasien, pengelolaan layanan, transaksi pembayaran, serta pelaporan harian, mingguan, dan bulanan.

## Fitur Utama

- **Registrasi Pasien Rawat Jalan**
- **Manajemen Data Pasien**
- **Manajemen Layanan Kesehatan**
- **Transaksi Pembayaran & Cetak Struk**
- **Laporan Harian, Mingguan, Bulanan**
- **Manajemen Pengguna (Kasir, Bendahara)**
- **UI Modern & Responsif**

## Preview Tampilan UI

Berikut beberapa tampilan antarmuka aplikasi:

![Dashboard](img/dashboard.png)
![Form Registrasi Pasien](img/registrasi_pasien.png)
![Manajemen Layanan](img/layanan.png)
![Transaksi Pembayaran](img/transaksi.png)

## Teknologi yang Digunakan

- **Backend:** Laravel 12
- **Frontend:** React Starterkit, Vite
- **Styling:** Tailwind CSS
- **Routing:** Inertia.js
- **Database:** MySQL/MariaDB

## Instalasi & Setup

### Prasyarat

- PHP >= 8.2
- Node.js & npm
- Composer
- MySQL/MariaDB

### Langkah Instalasi

1. **Clone Repository**
    ```sh
    git clone https://github.com/mahyudindev/your_project_name.git
    cd your_project_name
    ```

2. **Install Dependency PHP**
    ```sh
    composer install
    ```

3. **Install Dependency Node.js**
    ```sh
    npm install
    ```

4. **Copy File Environment**
    ```sh
    cp .env.example .env
    ```

5. **Generate App Key**
    ```sh
    php artisan key:generate
    ```

6. **Migrasi Database**
    ```sh
    php artisan migrate
    ```

7. **(Opsional) Seed Data Dummy**
    ```sh
    php artisan db:seed
    ```

8. **Jalankan Server Backend**
    ```sh
    php artisan serve
    ```

9. **Jalankan Server Frontend**
    ```sh
    npm run dev
    ```

10. **Akses Aplikasi**
    - Buka browser dan akses: [http://localhost:8000](http://localhost:8000)

