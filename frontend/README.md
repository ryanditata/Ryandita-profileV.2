# 🖥️ Ryandita Portfolio - Frontend

<p align="center">
  <strong>Antarmuka Web Portfolio Berbasis Next.js 16 App Router & Tailwind CSS v4</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-16.2.6-black?style=for-the-badge&logo=next.js" alt="Next.js" />
  <img src="https://img.shields.io/badge/React-19.0-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/Tailwind-v4-06B6D4?style=for-the-badge&logo=tailwindcss" alt="Tailwind CSS" />
</p>

---

Direktori ini berisi kode sumber untuk sisi klien (Frontend) dari website portfolio pribadi Ryandita. Dibangun menggunakan Next.js App Router dengan Server Components untuk performa rendering ultra-cepat, didukung animasi interaktif dari Framer Motion.

---

## ⚡ Quick Start

Pastikan Anda berada di direktori `frontend`:

```bash
cd frontend

# Pasang dependensi
npm install
# atau: bun install

# Jalankan server pengembangan lokal
npm run dev
# atau: bun dev
```

Buka [**http://localhost:3000**](http://localhost:3000) pada browser Anda.

---

## 🛠️ Skrip NPM yang Tersedia

| Perintah | Deskripsi |
| :--- | :--- |
| `npm run dev` | Menjalankan server development Next.js dengan Turbopack |
| `npm run build` | Melakukan kompilasi dan optimalisasi bundle untuk produksi |
| `npm run start` | Menjalankan server hasil build produksi |
| `npm run lint` | Menjalankan pengecekan ESLint untuk menjaga kualitas kode |

---

## ⚙️ Environment Variables

Aplikasi ini membutuhkan file `.env` di dalam folder ini dengan isi:

```env
NEXT_PUBLIC_SANITY_PROJECT_ID="qxirquti"
NEXT_PUBLIC_SANITY_DATASET="production"
NEXT_PUBLIC_SANITY_API_VERSION="2026-09-23"
```

---

## 📚 Dokumentasi Lebih Lanjut

Untuk rincian struktur komponen, query GROQ, dan arsitektur data fetching, silakan kunjungi:
👉 [**Dokumentasi Teknis Frontend (docs/frontend/README.md)**](file:///c:/laragon/www/Ryandita-profileV.2/docs/frontend/README.md)
