# 🗄️ Dokumentasi Teknis Sanity CMS (Studio)

<p align="center">
  <strong>Panduan Konfigurasi, Model Data Schema, dan Deployment Sanity Studio</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Sanity-Studio_v5-F03E2F?style=for-the-badge&logo=sanity" alt="Sanity Studio" />
  <img src="https://img.shields.io/badge/API_Version-2026--09--23-orange?style=for-the-badge" alt="API Version" />
  <img src="https://img.shields.io/badge/Dataset-production-green?style=for-the-badge" alt="Dataset" />
</p>

---

## 📖 Daftar Isi
- [Gambaran Umum](#-gambaran-umum)
- [Informasi Proyek Sanity](#-informasi-proyek-sanity)
- [Struktur Direktori](#-struktur-direktori)
- [Skema Model Konten (Schema Types)](#-skema-model-konten-schema-types)
- [Pengaturan Keamanan & CORS](#-pengaturan-keamanan--cors)
- [Panduan Deployment Studio](#-panduan-deployment-studio)

---

## 🏗️ Gambaran Umum

**Sanity Studio** bertindak sebagai *Content Management System (CMS)* berbasis *code-as-configuration*. Seluruh struktur data didefinisikan menggunakan TypeScript murni tanpa perlu mengelola database SQL/NoSQL secara manual. Konten yang diinput oleh admin akan disimpan di cloud infrastructure Sanity.io dan didistribusikan melalui jaringan global CDN Sanity.

---

## 📋 Informasi Proyek Sanity

| Parameter | Nilai Konfigurasi | Keterangan |
| :--- | :--- | :--- |
| **Project Name** | `Ryandita-Profile CMS` | Nama tampilan di dashboard Sanity |
| **Project ID** | `qxirquti` | Kunci unik pengenal proyek di Sanity |
| **Dataset** | `production` | Database penampung konten utama |
| **App ID Deployment** | `det7yr4u8hmsswqih7vg1rnr` | ID aplikasi untuk deployment otomatis Studio |
| **Studio URL (Live)** | [https://cms-portfolio-ryandita.sanity.studio](https://cms-portfolio-ryandita.sanity.studio) | Alamat akses dashboard CMS secara publik |
| **Cloud Dashboard** | [https://manage.sanity.io](https://manage.sanity.io) | Manajemen member, token API, dan CORS |

---

## 📂 Struktur Direktori

```text
sanity/
├── schemaTypes/             # 🗂️ Definisi Model Data (Schema)
│   ├── certificateType.ts   # Model data Sertifikat & Lisensi
│   ├── experienceType.ts    # Model data Riwayat Karier & Pengalaman
│   ├── index.ts             # Registry penggabung seluruh schema
│   └── projectType.ts       # Model data Proyek Portfolio
├── static/                  # Aset statis & branding Studio
├── sanity.cli.ts            # Konfigurasi Sanity CLI & auto-update
├── sanity.config.ts         # Konfigurasi plugin, judul, dan schema
├── package.json             # Dependensi Sanity Studio
└── tsconfig.json            # Konfigurasi TypeScript
```

---

## 🗃️ Skema Model Konten (Schema Types)

Proyek ini memiliki **3 tipe dokumen utama** yang didaftarkan di `schemaTypes/index.ts`:

### 1. `project` (Proyek Portfolio)
Digunakan untuk mengelola daftar karya yang tampil di galeri portfolio dan halaman detail proyek.

| Nama Field | Label UI | Tipe Data | Keterangan / Penggunaan |
| :--- | :--- | :---: | :--- |
| `title` | Project Title | `string` | Judul proyek (misal: *AI Chat Assistant*) |
| `slug` | Slug | `slug` | Slug URL otomatis dari judul (misal: `/portfolio/ai-chat-assistant`) |
| `description` | Description | `text` | Narasi lengkap konsep dan solusi proyek |
| `thumbnail` | Thumbnail | `image` | Gambar cover kartu portfolio |
| `techStack` | Tech Stack | `array[string]` | Daftar badge teknologi (e.g. *Next.js*, *Python*, *Tailwind*) |
| `github` | Github | `url` | Link tautan repository GitHub proyek |
| `demo` | Live Demo | `url` | Link website live proyek |
| `gallery` | Gallery Images | `array[image]` | **Gambar Galeri Detail**:<br>• *Item 1*: Concept Frame 1 (Kiri)<br>• *Item 2*: Concept Frame 2 (Kanan)<br>• *Item 3*: Showcase Banner Canvas (Bawah) |
| `featured` | Featured | `boolean` | Aktifkan untuk menampilkan proyek di beranda utama |
| `category` | Category | `string` | Kategori filter (e.g. *Fullstack*, *Machine Learning*) |
| `year` | Year | `string` | Tahun pengerjaan (e.g. *2026*) |

---

### 2. `experience` (Riwayat Pengalaman)
Digunakan untuk mengelola linimasa pengalaman karier, organisasi, dan riwayat profesional.

| Nama Field | Label UI | Tipe Data | Keterangan / Penggunaan |
| :--- | :--- | :---: | :--- |
| `title` | Title | `string` | Posisi / jabatan (e.g. *Fullstack Developer*) |
| `company` | Company / Organization | `string` | Nama tempat kerja atau instansi |
| `employmentType` | Employment Type | `string` | Dropdown: *Full-time, Part-time, Self-employed, Freelance, Contract, Internship, Apprenticeship, Seasonal* |
| `duration` | Duration | `string` | Durasi detail (e.g. *Jan 2025 - Present*) |
| `description` | Description | `text` | Rincian tanggung jawab dan pencapaian kerja |
| `years` | Years | `string` | Label periode (e.g. *2025 - 2026*) |
| `order` | Order | `number` | **Urutan tampil**: Frontend mengurutkan data ascending (`order asc`). Angka terkecil tampil paling atas. |

---

### 3. `certificate` (Sertifikat & Lisensi)
Digunakan untuk mengelola sertifikasi keahlian terverifikasi.

| Nama Field | Label UI | Tipe Data | Keterangan / Penggunaan |
| :--- | :--- | :---: | :--- |
| `title` *(Wajib)* | Certificate Title | `string` | Nama sertifikat yang diraih |
| `slug` | Slug | `slug` | Pengenal unik sertifikat |
| `issuer` | Issuer / Organization | `string` | Lembaga penerbit (e.g. *Google*, *Dicoding*, *AWS*, *Coursera*) |
| `year` | Year / Date | `string` | Tahun kelulusan / penerbitan (e.g. *2026*) |
| `category` | Category | `string` | Kategori sertifikat (e.g. *Cloud Computing*, *AI / ML*) |
| `image` *(Wajib)* | Certificate Image | `image` | Foto / scan sertifikat resolusi tinggi (mendukung focal point hotspot) |
| `credentialUrl` | Credential / Verification URL | `url` | Link verifikasi online kredensial atau Google Drive |
| `description` | Description | `text` | Ringkasan materi yang dipelajari |

---

## 🔒 Pengaturan Keamanan & CORS

Secara bawaan, Sanity memblokir permintaan data dari domain luar untuk mencegah penyalahgunaan API.

### Cara Menambahkan Domain yang Diizinkan:
1. **Menggunakan CLI**:
   ```bash
   cd sanity
   npx sanity cors add http://localhost:3000 --credentials
   ```
2. **Menggunakan Dashboard Sanity**:
   - Buka [manage.sanity.io](https://manage.sanity.io) lalu pilih project **`qxirquti`**.
   - Buka tab **API** > sub-menu **CORS origins**.
   - Klik **Add CORS origin**, masukkan URL website production Anda (misal: `https://ryandita.vercel.app`), centang opsi **Allow credentials**, lalu simpan.

---

## 🚀 Panduan Deployment Studio

Sanity Studio dapat di-deploy langsung ke domain gratis bawaan Sanity:

1. Buka terminal di folder `sanity`:
   ```bash
   cd sanity
   ```
2. Jalankan perintah build & deploy:
   ```bash
   npm run deploy
   # atau: bun run deploy
   ```
3. CLI akan mengompilasi Studio dan mempublikasikan versi terbaru ke:
   👉 **[https://cms-portfolio-ryandita.sanity.studio](https://cms-portfolio-ryandita.sanity.studio)**
