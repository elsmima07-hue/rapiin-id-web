# Website Halaman Utama Rapiin.id

Situs statis halaman utama (landing page) **Rapiin.id** yang dibangun berdasarkan tiket `03_COO_PRODUKSI/TIKET_ANTIGRAVITY.md` (Kode T-01).

## Struktur Berkas

```text
06_OUTPUT_PRODUK/website/
├── index.html          # Halaman utama lengkap (HTML5, CSS, & Vanilla JS)
├── README.md           # Dokumentasi lokal, deployment, dan daftar aset
└── assets/
    ├── favicon.png     # Ikon tab browser 64x64 (dari logo resmi)
    ├── logo-icon.png   # Ikon logo navbar 128x128 (dari logo resmi)
    └── logo-rapiin.jpg # Salinan logo lengkap teroptimasi (~17,6 KB)
```

## Cara Menjalankan di Komputer Lokal

1. Buka langsung berkas `index.html` di peramban (Chrome, Edge, Firefox, atau Safari), atau
2. Jalankan server statis lokal dari folder `06_OUTPUT_PRODUK/website/`:
   - Menggunakan Node.js: `npx serve .`
   - Menggunakan VS Code: ekstensi **Live Server** -> *Open with Live Server*.

## Cara Memasang ke Hosting Statis

Karena tidak memerlukan proses *build* atau basis data, unggah seluruh isi folder `06_OUTPUT_PRODUK/website/` (`index.html` dan folder `assets/`) ke layanan hosting statis (seperti Cloudflare Pages, Netlify, Vercel, GitHub Pages, atau cPanel `public_html`).

## Mengubah Harga & Tautan WhatsApp (Satu Sumber Data)

Buka `index.html` dan cari objek `RAPIIN_CONFIG` di bagian `<script>` paling bawah. Cukup ubah nilai `whatsappNumber` atau `prices.reguler` / `prices.bundle` di satu tempat tersebut, maka seluruh tampilan harga dan pesan otomatis WhatsApp (Link R, B, U, T) akan ikut terbarui.

## Daftar Aset Gambar & Sumber

- `assets/logo-icon.png`, `assets/favicon.png`, `assets/logo-rapiin.jpg`: Diturunkan dan dioptimalkan dari berkas asli `00_BRAIN_SOP/logo_transparan.png.jpeg` tanpa mengubah berkas asli.
- Ikon antarmuka: Menggunakan SVG inline ringan agar cepat dimuat tanpa ketergantungan eksternal.
- Pratinjau produk: Menggunakan kerangka modul struktural (placeholder jujur) karena tangkapan layar asli template Notion belum tersedia.

## Catatan Gerbang Tayang (Bagian 12 Tiket)

Website ini siap untuk pengujian lokal, namun **belum boleh tayang ke domain publik** sebelum pemilik mengonfirmasi:
1. Harga final Paket Bundle Hemat (saat ini masih rentang `Rp49.000 - Rp75.000`).
2. Nomor WhatsApp Admin aktif (`+62 823-8457-1681`) diuji di perangkat nyata.
3. Persetujuan final atas logo, gambar pratinjau asli produk, dan domain/hosting oleh CIO.
