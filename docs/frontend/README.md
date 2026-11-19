# 🖥️ Dokumentasi Teknis Frontend (Next.js)

<p align="center">
  <strong>Panduan Lengkap Pengembangan, Arsitektur Komponen, dan Data Fetching Next.js 16</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-16.2.6-black?style=for-the-badge&logo=next.js" alt="Next.js" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=for-the-badge&logo=tailwindcss" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Framer_Motion-12-EA4C89?style=for-the-badge&logo=framer" alt="Framer Motion" />
  <img src="https://img.shields.io/badge/Lucide-React-F56565?style=for-the-badge" alt="Lucide React" />
</p>

---

## 📖 Daftar Isi
- [Gambaran Umum](#-gambaran-umum)
- [Tech Stack & Library](#-tech-stack--library)
- [Struktur Direktori](#-struktur-direktori)
- [Environment Variables](#-environment-variables)
- [Integrasi Sanity Client & Query GROQ](#-integrasi-sanity-client--query-groq)
- [Manajemen Halaman & Routing](#-manajemen-halaman--routing)
- [Panduan Deployment ke Vercel](#-panduan-deployment-ke-vercel)

---

## 🌟 Gambaran Umum

Bagian Frontend aplikasi **Ryandita-profileV.2** dibangun menggunakan **Next.js 16** dengan arsitektur App Router. Seluruh halaman utama memanfaatkan fitur **React Server Components (RSC)** untuk mengambil data secara langsung dari Sanity Cloud tanpa overhead JavaScript di sisi browser, menghasilkan performa *First Contentful Paint (FCP)* yang sangat cepat dan ramah SEO.

Interaktivitas tinggi seperti filter kategori, transisi animasi, pagination, dan lightbox modal ditangani secara efisien oleh **Client Components**.

---

## 🛠️ Tech Stack & Library

| Kategori | Teknologi / Pustaka | Fungsi |
| :--- | :--- | :--- |
| **Framework** | [Next.js 16](https://nextjs.org/) (React 19) | Server-side rendering, App Router, image optimization |
| **Styling** | [Tailwind CSS v4](https://tailwindcss.com/) | Styling utility berbasis CSS variables baru |
| **Animasi** | [Framer Motion](https://www.framer.com/motion/) | Transisi halaman, stagger cards, dan modal effects |
| **Iconography** | [Lucide React](https://lucide.dev/) | Kumpulan ikon minimalis dan modern |
| **CMS Client** | `next-sanity` & `@sanity/image-url` | GROQ fetching dan generator URL CDN gambar responsif |

---

## 📂 Struktur Direktori

Berikut adalah struktur lengkap folder `frontend/`:

```text
frontend/
├── app/
│   ├── certificate/             # 📜 Halaman Arsip Sertifikasi
│   │   ├── CertificateClient.tsx# Interaksi filter, list & modal preview
│   │   └── page.tsx             # Server Component: Fetch data sertifikat
│   ├── components/              # 🧩 Komponen Reusable
│   │   ├── layouts/             # Navbar, Footer
│   │   └── ui/                  # Button, BadgeSection, CardPortfolio, Container
│   ├── pages/                   # 🏠 Section modular Homepage
│   │   └── homepage/            # Hero, Statistik, Services, Experience, Portfolio
│   ├── portfolio/               # 💼 Halaman Portfolio
│   │   ├── [slug]/              # Dynamic route detail project
│   │   │   ├── ProjectDetailClient.tsx
│   │   │   └── page.tsx
│   │   ├── PortfolioClient.tsx  # Filter kategori & pagination
│   │   └── page.tsx             # Server Component: Fetch semua projects
│   ├── favicon.ico / icon.png   # Favicon situs
│   ├── globals.css              # Setup font & custom styling
│   ├── layout.tsx               # Root Layout (Navbar & Footer wrapper)
│   └── page.tsx                 # Halaman Utama (Homepage)
├── data/                        # Mock data lokal (fallback/pengembangan)
├── lib/
│   ├── queries/                 # Definisi Query GROQ
│   │   ├── certificates.ts      # Query data sertifikasi
│   │   ├── experience.ts        # Query timeline pengalaman
│   │   └── projects.ts          # Query daftar & detail proyek
│   ├── sanity.ts                # Client Next-Sanity & builder image url
│   └── utils.ts                 # Utilitas helper umum
├── public/                      # Aset statis (Logo, font, gambar)
├── .env                         # Konfigurasi variabel environment lokal
├── package.json                 # Dependensi & skrip build
└── tsconfig.json                # Konfigurasi TypeScript
```

---

## ⚙️ Environment Variables

Aplikasi Frontend membutuhkan variabel berikut pada file `.env` di folder `frontend/`:

```env
NEXT_PUBLIC_SANITY_PROJECT_ID="qxirquti"
NEXT_PUBLIC_SANITY_DATASET="production"
NEXT_PUBLIC_SANITY_API_VERSION="2026-09-23"
```

> [!WARNING]
> Pastikan variabel-variabel ini juga didaftarkan pada dashboard hosting production (misalnya Vercel) pada menu **Project Settings > Environment Variables**.

---

## 🔌 Integrasi Sanity Client & Query GROQ

### 1. Inisialisasi Sanity Client (`lib/sanity.ts`)
```typescript
import { createClient } from "next-sanity";
import { createImageUrlBuilder } from "@sanity/image-url";

export const client = createClient({
  projectId: process.env.NEXT_PUBLIC_SANITY_PROJECT_ID,
  dataset: process.env.NEXT_PUBLIC_SANITY_DATASET,
  apiVersion: process.env.NEXT_PUBLIC_SANITY_API_VERSION,
  useCdn: false, // false agar perubahan dari CMS langsung terefleksi
});

const builder = createImageUrlBuilder(client as any);

export function urlFor(source: any) {
  return builder.image(source);
}
```

### 2. Contoh Query GROQ
Daftar query dikelompokkan rapi di folder `lib/queries/`:

```typescript
// lib/queries/certificates.ts
import { defineQuery } from "next-sanity";

export const certificatesQuery = defineQuery(`
  *[_type == "certificate"] | order(year desc, _createdAt desc) {
    _id,
    title,
    "slug": slug.current,
    issuer,
    year,
    category,
    image,
    credentialUrl,
    description
  }
`);
```

### 3. Fetching di Server Component
Pengambilan data dilakukan secara paralel di Server Component untuk kecepatan optimal:

```typescript
// app/page.tsx
export const revalidate = 0; // Dynamic data loading

export default async function Home() {
  const [experiences, projects] = await Promise.all([
    client.fetch(experiencesQuery),
    client.fetch(projectsQuery),
  ]);

  return (
    <main>
      <Hero />
      <Stats projectCount={projects.length} />
      <Experience experiences={experiences} />
      <Portfolio projects={projects} />
    </main>
  );
}
```

---

## 📱 Manajemen Halaman & Routing

| Rute URL | Tipe | Komponen Terkait | Deskripsi |
| :--- | :---: | :--- | :--- |
| `/` | SSR | `app/page.tsx` | Halaman landing utama, ringkasan portfolio, riwayat pengalaman, dan layanan. |
| `/portfolio` | SSR + CSR | `app/portfolio/page.tsx` | Galeri lengkap karya dengan tab filter kategori dinamis dan navigasi halaman. |
| `/portfolio/[slug]` | SSR + CSR | `app/portfolio/[slug]/page.tsx` | Detail spesifik proyek: deskripsi mendalam, tech stack badges, tautan GitHub/Live, dan galeri frame mockup. |
| `/certificate` | SSR + CSR | `app/certificate/page.tsx` | Daftar sertifikasi keahlian terverifikasi dengan fitur modal viewer gambar dan link kredensial. |

---

## 🚀 Panduan Deployment ke Vercel

1. **Push Perubahan ke GitHub**:
   Pastikan seluruh commit sudah berada di branch utama (misal `main` atau `production`).
2. **Import Project di Vercel**:
   - Di dashboard Vercel, klik **Add New... > Project**.
   - Pilih repositori `Ryandita-profileV.2`.
3. **Konfigurasi Project Settings**:
   - **Framework Preset**: Next.js
   - **Root Directory**: `frontend` *(Sangat penting, jangan biarkan kosong!)*
4. **Environment Variables**:
   Tambahkan 3 kunci berikut:
   - `NEXT_PUBLIC_SANITY_PROJECT_ID` = `qxirquti`
   - `NEXT_PUBLIC_SANITY_DATASET` = `production`
   - `NEXT_PUBLIC_SANITY_API_VERSION` = `2026-09-23`
5. **Klik Deploy**:
   Vercel akan secara otomatis membangun aplikasi Next.js Anda dan menerbitkan URL live.
