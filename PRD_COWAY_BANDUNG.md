# Product Requirements Document (PRD): Coway Bandung Official Web Platform

**Document Version:** 1.0.0  
**Project Name:** Coway Bandung Web Platform  
**Target Environment:** AI Studio / Modern Web Stack (HTML5 + Tailwind CSS + Vanilla JS)  
**Status:** Ready for AI Studio & Development Handover  

---

## 1. Executive Summary & Vision

### 1.1 Project Overview
**Coway Bandung** adalah platform web resmi untuk representasi brand, katalog produk, edukasi layanan kesehatan (air & udara), edukasi purna jual (Heart Service™), portofolio proyek korporasi (B2B), serta rekrutmen kemitraan (Health Planner & Cody) untuk area Bandung dan sekitarnya.

### 1.2 Objectives
1. **Brand Authority:** Membangun kehadiran digital premium berstandar internasional sesuai *brand identity* Coway Global/Korea.
2. **Lead Generation & Conversion:** Memudahkan calon pelanggan (B2C & B2B) berkonsultasi langsung melalui WhatsApp Official (`+62 812-3123-9088`) dan Customer Center (`1500-269`).
3. **Product Catalog Clarity:** Menampilkan katalog lengkap produk *Water Purifier*, *Air Purifier*, dan *Water Filter* beserta detail spesifikasi & fitur.
4. **Service Transparency:** Mengedukasi pelanggan tentang keunggulan *Heart Service™* (layanan berkala gratis, pergantian filter steril) dan *After Service*.
5. **Partner Recruitment:** Mendorong pendaftaran calon Health Planner (HP) dan Coway Lady (Cody).

---

## 2. Target Audience & Personas

| Persona | Profil | Kebutuhan Utama | Touchpoint / Halaman Kunci |
|---|---|---|---|
| **B2C Homeowner / Family** | Pasangan muda / keluarga peduli kesehatan di Bandung & sekitarnya | Air minum higienis tanpa galon, udara ruangan bersih & bebas alergen, kemudahan cicilan & perawatan berkala | `dashboard.html`, `catalog_water_purif.html`, `catalog_air_purif.html`, `heart-service.html` |
| **B2B Corporate & Commercial** | Pemilik kafe, hotel, perkantoran, klinik, gym, sekolah | Kebutuhan air minum kapasitas tinggi, udara steril area kerja, invoice & skema sewa korporasi | `projects.html`, `about-us.html`, CTA WhatsApp Corporate |
| **Calon Mitra (HP / Cody)** | Individu mencari penghasilan tambahan / jenjang karir fleksibel | Informasi sistem komisi, fleksibilitas kerja, program pelatihan | `mitra.html` |
| **Existing Customer** | Pengguna produk Coway yang ingin mengajukan perbaikan / relokasi | Jadwal kunjungan Cody, klaim garansi, suku cadang original | `after-service.html`, Customer Care hotline |

---

## 3. Information Architecture (Sitemap)

```
Root (/)
├── dashboard.html (Beranda Utama)
├── Products (Katalog Produk)
│   ├── catalog_water_purif.html (Katalog Water Purifier: Ombak, Villaem II, Neo Plus, Cinnamon, Kristal Ice, dll.)
│   ├── catalog_air_purif.html (Katalog Air Purifier: Storm, Next Storm, Cartridge, Noble 2, Squarefit, Squarebig)
│   ├── catalog_water_filter.html (Katalog Water Filter: POE-23A)
│   └── master-product-detail.html (Halaman Detail Produk Interaktif)
├── Service (Layanan)
│   ├── heart-service.html (Layanan Perawatan Berkala & Sterilisasi Cody)
│   └── after-service.html (Layanan Purna Jual, Servis Teknis, Garansi, Relokasi)
├── Tentang Kami (Brand & Stories)
│   ├── about-us.html (Profil Perusahaan, Visi Misi, Teknologi R&D)
│   └── projects.html (Portofolio Proyek B2B & Komersial)
├── lokasi.html (Showroom Buah Batu Bandung & Peta Google Maps)
└── mitra.html (Program Kemitraan Health Planner & Cody)
```

---

## 4. UI/UX Design System & Global Standards

### 4.1 Color Palette (Design Tokens)
- **Primary Blue:** `#0077c8` / `hsl(204, 100%, 39%)` (Coway Signature Water Blue)
- **Primary Container / Light:** `#e0f2fe`
- **Surface / Background:** `#f8fafc` / `#ffffff`
- **Dark / Inverse Surface (Footer & Contrast):** `#0f172a` / `#1e293b`
- **Text On Surface:** `#0f172a` (Headings) / `#334155` (Body)
- **Text On Surface Variant:** `#64748b` (Subtext)
- **Accent Teal / Secondary:** `#0d9488`
- **Border / Outline Variant:** `#e2e8f0`

### 4.2 Typography & Icons
- **Primary Font Family:** `'Plus Jakarta Sans'`, `'Public Sans'`, sans-serif
- **Icon Set:** Google Material Symbols Outlined (`data-icon` / `class="material-symbols-outlined"`)

### 4.3 Standardized Header Navigation
- **Behavior:** Fixed `top-0`, sticky with subtle drop-shadow and border-bottom on scroll.
- **Desktop Navigation:**
  - **Logo:** `coway` (Bold tracking-tighter) link ke `dashboard.html`.
  - **Mega Menu (Products):** Dropdown hover 3 kolom (*Water Purifier*, *Air Purifier*, *Water Filter*).
  - **Dropdown Menu (Service):** 2 card visual (*Heart Service™*, *After Service*).
  - **Dropdown Menu (Tentang Kami):** Grid card links (*About Us*, *Our Projects*, *Inspiring Stories*, *Media*, *Coway Run*).
  - **Direct Links:** *Lokasi* (`lokasi.html`), *Mitra Coway* (`mitra.html`).
  - **Action Button:** "Hubungi Kami" (`https://wa.me/6281231239088`).
- **Mobile Navigation:**
  - Hamburger toggle button (`md:hidden`).
  - Side Drawer (`#mobile-drawer`) with smooth slide-in transform (`-translate-x-full`).
  - Modal Backdrop (`#drawer-backdrop`) with blur and auto-close trigger.

### 4.4 Standardized Footer
- **Theme:** Rich Slate Dark (`bg-inverse-surface text-surface-variant`).
- **Layout (4 Columns Grid on Desktop, 1 Column on Mobile):**
  1. **Brand & Social:** Logo, deskripsi layanan Coway Bandung, icon shortcut sosial.
  2. **Quick Links:** Tautan Tentang Kami, Projects, Heart Service™, Layanan Purna Jual.
  3. **Contact Us:** Alamat fisik (Jl. Buah Batu Bandung), No Telp, Email official.
  4. **Working Hours & Customer Center:** Jam operasional + Badge Customer Center `1500-269`.
- **Bottom Bar:** Hak Cipta © 2024 Coway Bandung + link Sitemap, Career, Policy.

---

## 5. Detailed Page Specifications

### 5.1 `dashboard.html` (Home Page)
- **Hero Banner:** Visual produk utama, value proposition ("Solusi Air & Udara Murni"), CTA konsultasi.
- **Product Highlights:** Tab selector kategori produk unggulan (Water & Air Purifier).
- **Technology & Science Section:** Penjelasan filtrasi Reverse Osmosis (RO) dan True HEPA.
- **Heart Service™ Highlight:** Alasan memilih Coway (Perawatan berkala setiap 2 bulan gratis).
- **Testimonial & Social Proof:** Review pelanggan Bandung & instalasi klien B2B.

### 5.2 `catalog_water_purif.html` & `catalog_air_purif.html` & `catalog_water_filter.html`
- **Category Filter:** Filter berdasarkan kapasitas tangki, tipe daya, atau kegunaan (Rumah / Kantor).
- **Product Cards:** Foto produk, fitur utama (indikator temperatur, UV sterilisation, eco mode), perkiraan biaya sewa bulanan / pembelian tunai.
- **Interactive Action:** Tombol "Lihat Detail" (mengarahkan ke `master-product-detail.html`) dan "Tanya Sales via WA".

### 5.3 `master-product-detail.html`
- **Product Gallery:** Thumbnail selector foto produk dari berbagai sudut.
- **Key Specs Table:** Dimensi, kapasitas tangki, konsumsi daya listrik, sistem filtrasi.
- **Pricing & Rental Plans:** Perbandingan paket langganan (36 bulan / 60 bulan / Cash Outright) yang sudah include Heart Service gratis.
- **FAQ Accordion:** Pertanyaan umum seputar instalasi air dan masa penggantian filter.

### 5.4 `heart-service.html` & `after-service.html`
- **Heart Service:** Visualisasi 5 langkah perawatan rutin Cody (Pembersihan, Sterilisasi UV/Steam, Ganti Filter, Cek Kinerja Mesin, Garansi Higienis).
- **After Service:** Panduan bantuan teknis, permohonan relokasi mesin (pindah rumah/kantor), dan perbaikan jika terjadi kendala.

### 5.5 `projects.html` & `about-us.html`
- **Projects:** Studi kasus instalasi Coway di co-working spaces, universitas, rumah sakit, dan kafe di Jawa Barat.
- **About Us:** Profil R&D Coway di Seoul National University, sertifikasi NSF International, WQA Gold Seal, dan Halal MUI.

### 5.6 `lokasi.html`
- **Interactive Map Placeholder / Embed:** Lokasi fisik Showroom Coway Buah Batu, Bandung.
- **Contact Details:** Jam buka showroom, fasilitas demo produk langsung (*free water tasting*).

### 5.7 `mitra.html`
- **Career Pathways:** Penjelasan peran Health Planner (Konsultan Penjualan) & Cody (Spesialis Layanan).
- **Formulir Pendaftaran:** Form registrasi calon mitra terhubung langsung ke WhatsApp recruiter.

---

## 6. Technical Stack & Implementation Architecture

```
Frontend Architecture:
├── Markup: Semantic HTML5 with accessibility attributes (ARIA, role, alt tags)
├── Styling: Tailwind CSS (via CDN with customized extended theme tokens)
├── Icons: Google Material Symbols Outlined
├── Client Script: Vanilla JavaScript (Zero heavy dependencies, native DOM manipulation)
└── Communications: WhatsApp Web API Protocol (URL Schemes) + Tel Protocol
```

---

## 7. AI Studio Prompts & Generation Guide

Untuk melanjutkan pengembangan atau pembuatan varian halaman baru di **AI Studio**, gunakan panduan *prompting* berikut:

### 7.1 Master Prompt Pattern untuk AI Studio
```text
Role: You are an expert Senior Frontend Web Designer specializing in modern, ultra-clean corporate web design for Coway Bandung.
Tech Stack: HTML5, Tailwind CSS CDN, Google Fonts ('Plus Jakarta Sans'), Material Symbols Outlined, Vanilla JS.

Rules:
1. Header: Use the standardized fixed mega-menu navbar from Coway Bandung (Brand logo: 'coway', Dropdowns: Products, Service, Tentang Kami, Lokasi, Mitra Coway, CTA 'Hubungi Kami').
2. Footer: Use the standardized 4-column slate dark footer with Customer Center 1500-269 badge and social icons.
3. Mobile Support: Include the standardized slide-in #mobile-drawer and #drawer-backdrop with MutationObserver sync script.
4. Color Tokens:
   - Primary: #0077c8
   - Background: #f8fafc
   - Surface Container Lowest: #ffffff
   - Inverse Surface: #0f172a
5. WhatsApp CTA Link: https://wa.me/6281231239088
```

---

## 8. Next Steps & Feature Roadmap

1. **AI Studio Iterations:**
   - Menyempurnakan form pendaftaran mitra interaktif dengan validasi input.
   - Menambahkan filter pencarian produk *live search* di katalog.
   - Membuat kalkulator simulasi hemat biaya air galon vs sewa Coway.
2. **Backend / CMS Integration:**
   - Integrasi headless CMS (misal: Strapi / Supabase) untuk update stok produk & artikel edukasi.
   - Integrasi form konsultasi ke CRM / Google Sheets via Webhook.
3. **SEO & Performance Optimization:**
   - Penambahan OpenGraph meta tags, Schema.org LocalBusiness JSON-LD untuk keyword "Coway Bandung".
   - Optimasi asset gambar ke format modern (WebP / AVIF).
