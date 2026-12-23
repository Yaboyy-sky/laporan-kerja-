# Laporan Pagi & Malam

Panduan interaktif alur kerja toko retail (fokus saat ini: **Laporan Pagi**) dalam satu file `index.html` berbasis React dan Tailwind CSS via CDN, tanpa build step.

## Fitur
- **Alur 6 Langkah Laporan Pagi**: Panduan terstruktur dari cetak Alpha Pos hingga pemisahan 2 lampiran.
- **Karakter Rora & Balon Dialog**: Ilustrasi SVG tunggal dengan pose dan properti per langkah serta efek ketik.
- **Visual *Aurora Menuju Fajar***: Latar aurora, bintang, kabut tipis, daun jatuh minimal, dan transisi cakrawala menuju matahari terbit saat selesai.
- **Progress Bar Rasi Bintang & Checklist Harian**: Progres tersimpan otomatis di `localStorage` dengan tombol **Reset untuk hari baru**.
- **Deteksi Hari Setor Bank**: Menampilkan lencana **Hari setor bank** otomatis pada hari Senin, Rabu, dan Jumat.
- **Ramah HP & Aksesibilitas**: Tata letak *mobile-first* (nyaman di lebar 360px), mendukung `prefers-reduced-motion`, dan menjeda animasi saat tab tidak aktif.
- **Privasi Terjaga**: Dilengkapi `<meta name="robots" content="noindex">` tanpa data sensitif, logo, atau nama perusahaan.

## Cara Deploy ke GitHub Pages
1. Unggah `index.html` (dan berkas repositori) ke repositori GitHub.
2. Buka tab **Settings** → **Pages** di repositori tersebut.
3. Pada bagian **Build and deployment**, pilih **Source: Deploy from a branch**.
4. Pilih branch `main` (atau `master`) dan folder `/ (root)`, lalu klik **Save**.
5. Tunggu beberapa saat hingga GitHub Pages menerbitkan tautan situs Anda.
