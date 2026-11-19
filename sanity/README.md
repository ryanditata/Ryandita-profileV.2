# 🗄️ Ryandita Portfolio - Sanity Studio CMS

<p align="center">
  <strong>Dashboard Pengelolaan Konten (Headless CMS) Berbasis Sanity Studio</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Sanity-Studio_v5-F03E2F?style=for-the-badge&logo=sanity" alt="Sanity" />
  <img src="https://img.shields.io/badge/Dataset-production-green?style=for-the-badge" alt="Dataset" />
  <img src="https://img.shields.io/badge/Deployed-Live-success?style=for-the-badge" alt="Status" />
</p>

---

Direktori ini berisi konfigurasi dan schema model untuk **Sanity Content Studio**, antarmuka grafis untuk mengelola konten portfolio, riwayat pengalaman, dan sertifikat yang terhubung langsung ke dataset cloud Sanity.

---

## ⚡ Quick Start

Pastikan Anda berada di direktori `sanity`:

```bash
cd sanity

# Pasang dependensi
npm install
# atau: bun install

# Jalankan Studio secara lokal
npm run dev
# atau: bun dev
```

Buka [**http://localhost:3333**](http://localhost:3333) pada browser Anda dan masuk menggunakan akun pengelola Sanity.

---

## 🛠️ Skrip NPM yang Tersedia

| Perintah | Deskripsi |
| :--- | :--- |
| `npm run dev` | Menjalankan Sanity Studio di lingkungan lokal (`localhost:3333`) |
| `npm run build` | Melakukan build bundle statis Sanity Studio |
| `npm run deploy` | Melakukan build dan mendeploy Studio ke Sanity Cloud Hosting |
| `npm run start` | Menjalankan preview dari hasil build lokal |

---

## 📋 Konfigurasi Studio

- **Project ID**: `qxirquti`
- **Dataset**: `production`
- **Tipe Schema**: `project` (Portfolio), `experience` (Pengalaman), `certificate` (Sertifikasi)
- **Live Deployed Studio**: [**https://cms-portfolio-ryandita.sanity.studio**](https://cms-portfolio-ryandita.sanity.studio)

---

## 📚 Dokumentasi Lebih Lanjut

Untuk panduan mendalam mengenai struktur schema, CORS security, dan kustomisasi tipe data:
👉 [**Dokumentasi Teknis Sanity (docs/sanity/README.md)**](file:///c:/laragon/www/Ryandita-profileV.2/docs/sanity/README.md)
