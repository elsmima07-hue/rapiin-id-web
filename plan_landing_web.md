# Rencana Pembuatan Website Halaman Utama Rapiin.id

| Item | Keterangan |
|---|---|
| Referensi Tiket | `03_COO_PRODUKSI/TIKET_ANTIGRAVITY.md` (Kode T-01, Versi 1.0) |
| Target Output | `06_OUTPUT_PRODUK/website/index.html` (+ aset teroptimasi & `README.md`) |
| Sifat Website | Situs statis satu halaman (Single-Page Landing Page), mobile-first |
| Bahasa | Bahasa Indonesia (`lang="id"`) |

---

## 1. Tujuan & Ruang Lingkup

Membangun halaman utama (landing page) **Rapiin.id** untuk produk template Notion *"Student Life & Budgeting Planner"* bagi mahasiswa dan pelajar usia 17–23 tahun.

**Termasuk:**
- 10 bagian halaman berurutan sesuai Bagian 6 tiket dengan copywriting persis (tanpa tambahan klaim, angka fiktif, atau label "Paling Laris").
- 7 tombol CTA (kode A–G) yang terhubung ke WhatsApp Admin (`+62 823-8457-1681`) atau gulir halus ke bagian `#harga`.
- FAQ interaktif (accordion) yang aksesibel lewat sentuhan, mouse, dan keyboard.
- Sticky CTA bar di layar HP (`Pesan via WhatsApp`) yang otomatis sembunyi saat pengguna mencapai footer.
- Blok testimoni **tidak dirender** ke halaman publik sampai ada data asli yang disetujui pemilik.

**Tidak termasuk:**
- Pembayaran otomatis, login/database, pelacak/analitik pihak ketiga, atau formulir pengumpul data pribadi.

---

## 2. Identitas Visual & Tipografi

| Elemen | Ketentuan | Implementasi |
|---|---|---|
| Warna Utama | Biru Navy `#1E3A8A` | Latar Hero, teks judul di latar terang, teks di atas tombol amber, garis tepi tombol sekunder |
| Warna Sekunder | Putih Kebiruan `#F8FAFC` | Latar utama halaman dan area baca |
| Warna Aksen | Kuning Amber `#F59E0B` | Latar tombol CTA utama (`A`, `C`, `D`, `E`) dan penekanan kartu Paket Bundle Hemat |
| Teks Gelap | `#0F172A` / `#334155` | Teks isi agar kontras memenuhi standar WCAG AA |
| Font Judul | **Poppins Bold (700)** | Semua `h1`, `h2`, `h3`, dan nama merek |
| Font Isi | **Inter (400, 500, 600)** | Paragraf, daftar, tombol, badge, dan teks kecil |

---

## 3. Struktur 10 Bagian Halaman

1. **Navbar (Sticky):** Logo + `Rapiin.id`, tautan `Keunggulan` (`#keunggulan`), `Harga` (`#harga`), `FAQ` (`#faq`), tombol `Pesan via WhatsApp` (kode D, Link U), dan menu hamburger responsif di HP.
2. **Hero (Latar `#1E3A8A`):** Label kecil, H1 *"Kuliah Rapi, Dompet Terkendali"*, sub-headline, tombol utama `Pesan Sekarang via WhatsApp` (kode A, Link U), tombol sekunder `Lihat Isi Paket` (kode B, `#harga`), teks kecil harga, serta kerangka pratinjau jujur (placeholder wireframe struktural tanpa mengarang tangkapan layar palsu, sesuai Bagian 11 tiket).
3. **Bagian Masalah (`#masalah`):** H2 *"Kamu Nggak Sendirian, Kok."*, kalimat pembuka, 3 kartu masalah sejajar di desktop / bertumpuk di HP, dan kalimat penjembatan.
4. **Solusi dan Cara Pakai (`#solusi`):** H2 *"Ini Dia Solusinya: Rapiin.id"*, penjelasan produk, H3 *"Cuma Tiga Langkah, Kok."*, 3 langkah bernomor jelas, dan teks penutup.
5. **Keunggulan Produk (`#keunggulan`):** H2 *"Semua yang Kamu Butuhkan untuk Kuliah Lebih Rapi"*, sub-judul, kerangka pratinjau dashboard HP & laptop yang jujur, 6 kartu keunggulan dengan ikon SVG sederhana, dan strip kepercayaan.
6. **Paket dan Harga (`#harga`):** H2 *"Pilih Paket Sesuai Kebutuhanmu"*, sub-judul, 2 kartu berdampingan di desktop / bertumpuk di HP:
   - **Paket Reguler** (`Rp29.000`) — tombol `Pesan Paket Reguler` (kode C, Link R).
   - **Paket Bundle Hemat** (label `Paling Lengkap`, aksen border amber, `Rp49.000 - Rp75.000`) — tombol `Pesan Paket Bundle Hemat` (kode E, Link B).
   - Info metode bayar + ajakan tanya admin + tombol `Tanya Admin Dulu` (kode F, Link T).
7. **Testimoni dan Kepercayaan:** Hanya menampilkan **Blok Kepercayaan** (*"Tenang, Kamu Dapat Semua Ini"*, 6 kartu). **Blok Testimoni** disembunyikan total.
8. **FAQ (`#faq`):** H2 *"Mungkin Pertanyaanmu Ada di Sini"*, 6 item accordion dengan `aria-expanded` & `aria-controls`, ditambah tombol `Tanya Admin Dulu` (kode F, Link T) di bagian akhir FAQ.
9. **CTA Penutup:** H2 *"Siap Bikin Kuliahmu Lebih Rapi?"*, isi ajakan, tombol `Pesan Sekarang via WhatsApp` (kode D, Link U), tombol `Lihat Paket Lagi` (kode G, `#harga`), dan teks kecil.
10. **Footer & Sticky Mobile CTA:** Nama merek, tagline, deskripsi, menu tautan (`Keunggulan`, `Harga`, `FAQ`, `WhatsApp Admin`), hak cipta `© 2026 Rapiin.id. Semua hak dilindungi.`, serta tombol sticky bawah layar HP (sembunyi di desktop & saat footer terlihat).

---

## 4. Arsitektur Teknis & Sumber Data Terpusat

- **File utama:** `06_OUTPUT_PRODUK/website/index.html` (HTML5 semantik, CSS terstruktur dengan custom properties, dan Vanilla JS ringan tanpa dependensi eksternal selain Google Fonts).
- **Single Source of Truth (`RAPIIN_CONFIG`):** Seluruh nomor WhatsApp, harga paket (`Rp29.000` dan `Rp49.000 - Rp75.000`), serta teks pesan otomatis Link R, Link B, Link U, dan Link T disimpan dalam satu objek konfigurasi JavaScript yang otomatis mengisi elemen `[data-price-reguler]`, `[data-price-bundle]`, dan `[data-wa-link="R|B|U|T"]` saat halaman dimuat.
- **Optimasi Aset:** Salinan logo dari `00_BRAIN_SOP/logo_transparan.png.jpeg` (~1,8 MB) telah dioptimalkan menjadi `assets/logo-icon.png` (~27 KB), `assets/favicon.png` (~8 KB), dan `assets/logo-rapiin.jpg` (~17,6 KB) tanpa mengubah berkas asli di `00_BRAIN_SOP`.

---

## 5. Rencana Verifikasi & Gerbang Tayang

1. Verifikasi struktur HTML, urutan 10 bagian, dan kecocokan 100% copywriting terhadap Bagian 6 tiket.
2. Verifikasi seluruh 7 tombol CTA (A–G) dan pengkodean URL WhatsApp (spasi, tanda kurung, tanda hubung).
3. Verifikasi responsivitas pada lebar `360px`, `390px`, `768px`, `1024px`, dan `1280px` tanpa gulir mendatar.
4. Verifikasi aksesibilitas keyboard pada menu mobile dan FAQ accordion.
5. Mencatat status **Gerbang Tayang (Bagian 12)**: website siap uji lokal, namun belum boleh tayang ke domain publik sebelum pemilik mengonfirmasi harga final Bundle Hemat, nomor WhatsApp aktif, logo final, dan gambar pratinjau produk asli.
