# Jack Link Reader

Universal web reader untuk membaca halaman publik, mengekstrak artikel dan metadata, membuat ringkasan ekstraktif, menampilkan preview, serta menyimpan riwayat secara lokal di browser.

## Fitur

- Ekstraksi artikel menggunakan Mozilla Readability.
- Metadata: title, description, Open Graph image, site name, canonical URL.
- Ringkasan ekstraktif berbasis frekuensi kata (tanpa API AI berbayar).
- Preview halaman dan statistik jumlah kata.
- Riwayat lokal hingga 20 tautan.
- UI responsif untuk desktop dan perangkat mobile.
- Perlindungan SSRF: hanya HTTP/HTTPS, blokir alamat IP privat/non-publik, validasi redirect, batas ukuran dan timeout.

## Persyaratan

- Node.js 20 atau lebih baru
- npm

## Menjalankan secara lokal

```bash
npm install
npm start
```

Buka `http://localhost:3000`.

Mode development:

```bash
npm run dev
```

## Deploy

Deploy sebagai aplikasi Node.js yang mendukung server Express. Atur perintah build/install ke `npm install` dan start ke `npm start`. Pastikan platform hosting menyediakan Node.js 20+ dan port melalui environment variable `PORT`.

## Batasan

- Halaman yang memerlukan login, memblokir bot, atau merender konten hanya melalui JavaScript mungkin tidak dapat dibaca.
- Ringkasan dibuat secara lokal dari kalimat artikel; ini bukan ringkasan generatif berbasis AI.
- Riwayat disimpan di `localStorage` browser dan tidak disinkronkan antarperangkat.
- Jangan membuka layanan ini sebagai proxy publik tanpa rate limiting, monitoring, dan kebijakan abuse tambahan.

## Struktur

```text
jack-link-reader/
├── public/
│   ├── app.js
│   ├── index.html
│   └── styles.css
├── server/
│   └── index.js
├── .gitignore
├── package.json
└── README.md
```
