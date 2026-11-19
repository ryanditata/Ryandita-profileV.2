# 📚 Pusat Dokumentasi Proyek

<p align="center">
  <strong>Panduan Lengkap Arsitektur, Integrasi Konten, dan Pengembangan Ryandita-profileV.2</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Documentation-v2.0-blue?style=for-the-badge" alt="Docs Version" />
  <img src="https://img.shields.io/badge/Status-Up_to_Date-brightgreen?style=for-the-badge" alt="Status" />
</p>

---

Selamat datang di pusat dokumentasi resmi **Ryandita-profileV.2**. Repositori ini menerapkan konsep **Headless CMS**, memisahkan sepenuhnya antara antarmuka web interaktif berbasis Next.js dengan sistem manajemen konten berbasis Sanity Studio.

Dokumentasi ini disusun untuk memandu Anda memahami arsitektur data, integrasi API, struktur komponen, dan proses rilis ke lingkungan produksi.

---

## 🗺️ Peta Navigasi Dokumentasi

Pilih salah satu panduan di bawah ini untuk melihat dokumentasi teknis yang mendalam:

| Dokumen | Ruang Lingkup Materi | Tautan Akses |
| :--- | :--- | :---: |
| **🖥️ Frontend (Next.js)** | Setup Next.js 16, App Router, Tailwind CSS v4, Server Components, GROQ Data Fetching, halaman Portfolio & Certificate, dan deployment Vercel. | [**Buka Panduan Frontend ➡️**](./frontend/README.md) |
| **🗄️ Sanity CMS (Studio)** | Struktur Studio, definisi 3 schema utama (`project`, `experience`, `certificate`), konfigurasi CORS, dataset cloud, dan deployment Sanity Studio. | [**Buka Panduan Sanity ➡️**](./sanity/README.md) |

---

## 🏗️ Alur Data & Arsitektur Sistem

Berikut adalah gambaran menyeluruh bagaimana data mengalir dari Sanity Studio Cloud hingga ditampilkan di layar pengguna:

```mermaid
flowchart TD
    subgraph Admin ["👨‍💻 Pengelola Konten (Admin)"]
        User["Ryandita / Content Editor"]
    end

    subgraph StudioCloud ["☁️ Sanity Cloud Platform"]
        Studio["Sanity Studio (Dashboard)"]
        Dataset[("Sanity Dataset (production)")]
        CDN["Sanity CDN API & Asset Pipeline"]
    end

    subgraph FrontendApp ["🖥️ Next.js 16 (App Router)"]
        ServerComp["Server Component (RSC)<br/>app/page.tsx, /portfolio, /certificate"]
        ClientComp["Client Components<br/>PortfolioClient, CertificateClient"]
        SanityLib["Sanity Client & urlFor Helper<br/>lib/sanity.ts"]
    end

    subgraph EndUser ["🌐 Pengunjung Web"]
        Browser["Web Browser (Desktop / Mobile)"]
    end

    User -->|Input & Publish Data| Studio
    Studio -->|Simpan Dokumen| Dataset
    Dataset -->|Replikasi Cepat| CDN
    ServerComp -->|GROQ Fetch| SanityLib
    SanityLib -->|Permintaan API| CDN
    CDN -->|Response JSON & Asset URL| SanityLib
    SanityLib --> ServerComp
    ServerComp -->|Props & Hydration| ClientComp
    ClientComp -->|Tampilan UI Rendered| Browser
```

---

## ⚡ Ringkasan Setup Lokal Cepat

Sebelum memulai, pastikan perangkat Anda telah terpasang **Node.js 20+** atau **Bun 1.0+**.

> [!IMPORTANT]
> Pastikan menjalankan perintah terminal di dalam sub-folder masing-masing (`cd sanity` atau `cd frontend`), bukan di root folder proyek.

### 1. Terminal 1: Sanity Studio CMS
```bash
cd sanity
npm install
npm run dev
# Dashboard berjalan di: http://localhost:3333
```

### 2. Terminal 2: Next.js Frontend
```bash
cd frontend
npm install
npm run dev
# Website berjalan di: http://localhost:3000
```

---

## 💡 Standar & Konvensi Proyek

- **Styling**: Utamakan utility-first styling menggunakan Tailwind CSS v4. Gunakan token warna tema (`bg-bg-brand`, `text-text-primary`, `border-border-brand/40`).
- **Animasi**: Gunakan Framer Motion secara konsisten dengan transisi natural ber-kurva cubic-bezier `[0.16, 1, 0.3, 1]`.
- **Query GROQ**: Selalu definisikan query GROQ di dalam folder `frontend/lib/queries/` agar terpusat dan mudah diuji.
- **Tipografi**: Gunakan font PP Mori (`font-mori`) untuk heading dan sub-heading estetis.
