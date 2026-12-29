# 🌿 Nawasena — Web Aplikasi Konseling & Dukungan Kesehatan Mental

**Nawasena** adalah aplikasi web konseling interaktif yang dilengkapi dengan asisten AI cerdas untuk membantu pengguna mendapatkan ruang bercerita dan informasi dukungan kesehatan mental. Aplikasi ini dikembangkan menggunakan framework **Laravel** dengan integrasi model AI melalui **OpenRouter API** serta database **MySQL**.

🔗 **Live Demo:** [Buka Aplikasi Nawasena di Wasmer](https://nawasena-app.wasmer.app/)

---

## ✨ Fitur Utama
* **Asisten Konseling Berbasis AI:** Ruang obrolan interaktif yang didukung integrasi API AI (*OpenRouter*) untuk memberikan respons yang empatik dan informatif.
* **Manajemen Data & Autentikasi:** Sistem pengelolaan pengguna dan riwayat data berbasis database MySQL.
* **Antarmuka Web Modern:** Tampilan responsif yang nyaman diakses melalui perangkat desktop maupun mobile.

## 🛠️ Teknologi yang Digunakan
* **Backend & Framework:** PHP, Laravel
* **Database:** MySQL
* **AI Integration:** OpenRouter API
* **Frontend:** Blade Templates, HTML5, CSS3, JavaScript
* **Hosting & Deployment:** Wasmer

## 🚀 Cara Menjalankan Secara Lokal
1. *Clone* repository ini ke komputer Anda:
   ```bash
   https://github.com/FaniaFalita/nawasena-app.git
   ```
2. Masuk ke direktori proyek dan instal dependensi:
   ```bash
   cd nawasena-app
   composer install
   ```
3. Salin file `.env.example` menjadi `.env`, lalu atur koneksi database (`DB_*`) dan kunci API (`OPENROUTER_API_KEY`):
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```
4. Jalankan migrasi database dan nyalakan server lokal:
   ```bash
   php artisan migrate
   php artisan serve
   ```

---
*Dibuat dan dikembangkan oleh [Fania Falita](https://github.com/FaniaFalita) — Tugas Proyek Pengembangan Web.*
