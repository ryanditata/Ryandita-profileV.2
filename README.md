# 🚀 Ryandita-profileV.2

<p align="center">
  <strong>Website Portfolio Modern & Berperforma Tinggi dengan Arsitektur Headless CMS</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-16.2-black?style=for-the-badge&logo=next.js" alt="Next.js" />
  <img src="https://img.shields.io/badge/React-19.0-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-v4.0-06B6D4?style=for-the-badge&logo=tailwindcss" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Sanity-Studio_v5-F03E2F?style=for-the-badge&logo=sanity" alt="Sanity" />
  <img src="https://img.shields.io/badge/TypeScript-5.8-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License" />
</p>

---

## 📌 Gambaran Umum

**Ryandita-profileV.2** adalah website portfolio personal berkinerja tinggi yang dirancang dengan estetika minimalis modern, tipografi presisi, dan animasi halus. Dibangun menggunakan arsitektur **Headless CMS (Decoupled)** yang memisahkan lapisan presentasi (**Next.js 16 App Router**) dari manajemen data (**Sanity Studio Cloud**), memberikan fleksibilitas penuh dalam memperbarui proyek, riwayat karier, dan sertifikasi tanpa perlu mengubah kode sumber.

> [!TIP]
> Dokumentasi teknis lengkap dan mendalam tersedia di folder [**`docs/`**](file:///c:/laragon/www/Ryandita-profileV.2/docs/README.md).

---

## ✨ Fitur Utama

- ⚡ **Next.js 16 App Router**: Server Components (RSC) untuk loading instan, SEO optimal, dan arsitektur modular.
- 🎨 **Desain & Tipografi Eksklusif**: Menggunakan font PP Mori, palet warna bertema modern, dan layout responsif dengan Tailwind CSS v4.
- 🎬 **Mikro-Animasi Halus**: Transisi antar halaman dan interaksi elemen didukung oleh Framer Motion.
- 🗄️ **Headless CMS Real-time**: Sanity Studio untuk mengelola konten secara dinamis dari cloud.
- 💼 **Showcase Portfolio Interaktif**: Filter dinamis berdasarkan kategori, pagination, galeri mockup berlapis, dan halaman detail berbasis *slug*.
- 📜 **Manajemen Sertifikat & Lisensi**: Filter kategori sertifikat, thumbnail modal preview, dan link verifikasi kredensial online.
- ⏱️ **Timeline Pengalaman Kerja**: Riwayat karier dan organisasi terstruktur rapi dengan urutan kustom (`order`).

---

## 🏗️ Diagram Arsitektur

```mermaid
flowchart LR
    subgraph ClientLayer ["🖥️ Frontend Layer (Next.js 16)"]
        UI["Komponen UI (Framer Motion)"]
        Pages["App Router (SSR & RSC)"]
        Client["Sanity Client (lib/sanity.ts)"]
    end

    subgraph CMSLayer ["☁️ Content Layer (Sanity Cloud)"]
        Studio["Sanity Studio UI (Port 3333)"]
        Dataset[("Dataset 'production'")]
    end

    Studio -->|Kelola Konten| Dataset
    Dataset -->|Query GROQ via CDN| Client
    Client --> Pages
    Pages --> UI
```

---

## 📂 Struktur Direktori

```text
Ryandita-profileV.2/
├── docs/                 # 📚 Dokumentasi Teknis Lengkap
│   ├── frontend/         # Detail implementasi & arsitektur Next.js
│   ├── sanity/           # Spesifikasi schema CMS, CORS & deploy
│   └── README.md         # Peta navigasi dokumentasi
├── frontend/             # 🖥️ Aplikasi Frontend (Next.js 16)
│   ├── app/              # App Router (pages, layouts, components)
│   │   ├── certificate/  # Halaman Sertifikat & lisensi
│   │   ├── portfolio/    # Halaman Arsip & Detail Project ([slug])
│   │   └── pages/        # Bagian Section Homepage (Hero, Stats, dll)
│   ├── lib/              # Integrasi Sanity & GROQ queries
│   ├── public/           # Aset statis & logo
│   └── package.json
├── sanity/               # 🗄️ Sanity Content Studio (Headless CMS)
│   ├── schemaTypes/      # Definisi schema (project, experience, certificate)
│   ├── sanity.config.ts  # Konfigurasi plugin & studio
│   ├── sanity.cli.ts     # Konfigurasi project & deployment CLI
│   └── package.json
└── README.md             # Dokumentasi utama proyek
```

---

## 🚀 Panduan Memulai (Local Setup)

> [!WARNING]
> **Penting untuk Diperhatikan:**
> Folder utama (`Ryandita-profileV.2/`) adalah folder root penampung repositori dan **tidak memiliki `package.json`**. Pastikan Anda masuk (`cd`) ke folder target (`frontend/` atau `sanity/`) sebelum menjalankan perintah `npm` atau `bun`.

### 1. Menjalankan Sanity Studio (CMS)
Buka terminal dan masuk ke folder `sanity`:
```bash
cd sanity

# Menggunakan npm:
npm install
npm run dev

# Atau menggunakan Bun:
bun install
bun dev
```
Buka browser di [**http://localhost:3333**](http://localhost:3333) untuk mengakses dashboard Sanity Studio.

---

### 2. Menjalankan Frontend (Next.js)
Buka terminal baru dan masuk ke folder `frontend`:
```bash
cd frontend

# Menggunakan npm:
npm install
npm run dev

# Atau menggunakan Bun:
bun install
bun dev
```
Buka browser di [**http://localhost:3000**](http://localhost:3000) untuk melihat portfolio Anda secara langsung.

---

## ⚙️ Konfigurasi Environment Variables

Buat atau pastikan file `.env` di dalam folder `frontend/` berisi konfigurasi berikut:

```env
NEXT_PUBLIC_SANITY_PROJECT_ID="qxirquti"
NEXT_PUBLIC_SANITY_DATASET="production"
NEXT_PUBLIC_SANITY_API_VERSION="2026-09-23"
```

| Variabel | Nilai Default | Keterangan |
| :--- | :--- | :--- |
| `NEXT_PUBLIC_SANITY_PROJECT_ID` | `qxirquti` | ID Project Sanity yang terdaftar di manage.sanity.io |
| `NEXT_PUBLIC_SANITY_DATASET` | `production` | Dataset utama untuk menyimpan konten live |
| `NEXT_PUBLIC_SANITY_API_VERSION` | `2026-09-23` | Tanggal snapshot API Sanity yang digunakan |

---

## 🗃️ Ringkasan Skema Konten Sanity

Studio memiliki 3 schema utama yang dapat dikelola di CMS:

| Tipe Dokumen | Schema File | Fungsi & Penggunaan |
| :--- | :--- | :--- |
| **Projects** | [`projectType.ts`](file:///c:/laragon/www/Ryandita-profileV.2/sanity/schemaTypes/projectType.ts) | Menampung karya portfolio, tech stack, link demo & github, serta galeri mockup. |
| **Experience** | [`experienceType.ts`](file:///c:/laragon/www/Ryandita-profileV.2/sanity/schemaTypes/experienceType.ts) | Riwayat karier, perusahaan, durasi, tipe pekerjaan, dan urutan tampilan (`order`). |
| **Certificates** | [`certificateType.ts`](file:///c:/laragon/www/Ryandita-profileV.2/sanity/schemaTypes/certificateType.ts) | Sertifikasi profesional, penerbit (*issuer*), tahun, gambar sertifikat, dan link verifikasi. |

---

## 🌐 Panduan Deployment

### 1. Deploy Sanity Studio ke Cloud
Sanity Studio dapat di-deploy secara mandiri ke infrastruktur cloud Sanity:
```bash
cd sanity
npm run deploy
# atau: bun run deploy
```
Studio Anda akan live di URL publik: **`https://cms-portfolio-ryandita.sanity.studio`**

> [!NOTE]
> Jangan lupa daftarkan domain website frontend Anda pada menu **API > CORS Origins** di [manage.sanity.io](https://manage.sanity.io) agar request data tidak ditolak browser.

### 2. Deploy Frontend ke Vercel / Netlify
1. Hubungkan repositori GitHub ini ke **Vercel** atau platform hosting pilihan Anda.
2. Atur **Root Directory** ke: `frontend`.
3. Masukkan 3 **Environment Variables** (`NEXT_PUBLIC_SANITY_PROJECT_ID`, `NEXT_PUBLIC_SANITY_DATASET`, `NEXT_PUBLIC_SANITY_API_VERSION`).
4. Klik **Deploy**.

---

<p align="center">
  Dibuat dengan ❤️ oleh <a href="https://github.com/ryanditata"><strong>Ryandita</strong></a>
</p>
