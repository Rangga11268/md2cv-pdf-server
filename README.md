---
title: cvPdfService
emoji: 📄
colorFrom: blue
colorTo: indigo
sdk: docker
pinned: false
---

# MD2CV PDF Server

Standalone PDF generation service untuk aplikasi **MD2CV** yang merender HTML/Markdown CV menjadi dokumen PDF A4 beresolusi tinggi menggunakan **Express** dan **Puppeteer**.

## Fitur Utama

- Render Markdown (`marked`) ke template HTML A4 dengan tipografi bersih (dukungan Google Fonts: *Arimo*, *Inter*, *Tinos*, *Merriweather*).
- Kustomisasi ukuran font, tinggi baris (*line height*), margin halaman, dan warna heading.
- Siap dijalankan lewat Node.js maupun container **Docker**.

## Tech Stack

- **Runtime:** Node.js >= 18 (`type: module`)
- **Server:** Express, CORS
- **Rendering:** Marked, Puppeteer

## Endpoint API

| Method | Endpoint | Deskripsi |
| :--- | :--- | :--- |
| `GET` | `/health` | Health check status server |
| `POST` | `/convert` | Konversi payload Markdown & konfigurasi styling menjadi file PDF |

## Menjalankan Lokal

```bash
npm install
npm start
# Server berjalan di http://localhost:3001 (atau sesuai PORT env)
```
