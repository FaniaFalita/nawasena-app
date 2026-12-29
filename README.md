# 🌿 Nawasena — Student Peer Counseling & Mental Health Support Web App

**Nawasena** (*Ruang Curhat Mahasiswa*) is an interactive web-based peer counseling platform equipped with an intelligent AI assistant to provide students with a safe space to share and receive mental health support. Built using the **Laravel** framework, integrated with **OpenRouter API** for AI responses, and powered by a **MySQL** database.

🔗 **Live Demo:** [Open Nawasena App on Wasmer](https://nawasena-app.wasmer.app/)

---

## ✨ Key Features
* **AI-Powered Counseling Assistant:** Interactive chat space integrated with **OpenRouter API** to deliver empathetic, supportive, and informative responses.
* **Customizable Themes & Bilingual Support:** Supports **Light, Dark, and Pastel** visual modes along with **Indonesian (ID) & English (EN)** language options for user comfort.
* **Data Management & Authentication:** Secure user management and counseling session history powered by a MySQL database.
* **Responsive Modern Interface:** Clean, accessible UI designed for both desktop and mobile devices.

## 🛠️ Tech Stack
* **Backend & Framework:** PHP, Laravel
* **Database:** MySQL
* **AI Integration:** OpenRouter API
* **Frontend:** Blade Templates, HTML5, CSS3, JavaScript
* **Hosting & Deployment:** Wasmer

## 🚀 Running Locally
1. Clone this repository to your local machine:
   ```bash
   https://github.com/FaniaFalita/nawasena-app.git
   ```
2. Navigate to the project directory and install dependencies:
   ```bash
   cd nawasena-app
   composer install
   ```
3. Copy `.env.example` to `.env`, then configure your database credentials (`DB_*`) and API key (`OPENROUTER_API_KEY`):
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```
4. Run database migrations and start the local development server:
   ```bash
   php artisan migrate
   php artisan serve
   ```

---
*Designed and developed by [Efania Falita Miyarhadi](https://github.com/FaniaFalita) — Final Project for the Desain Interaksi Pengguna (User Interaction Design) Course.*
