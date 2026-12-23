# Rencana Proyek: Website "Laporan Pagi & Malam"

Website panduan interaktif alur kerja toko retail (fokus Fase ini: **Laporan Pagi**), berbahasa Indonesia santai dan jelas, berjalan langsung di GitHub Pages dalam satu file `index.html` (React + Tailwind via CDN, tanpa build step).

## Ketentuan Utama
- **Privasi & Keamanan**: `<meta name="robots" content="noindex">`, tanpa nama/logo perusahaan, tanpa nominal asli, nomor rekening/kontrak asli, nama staf/pelanggan, maupun screenshot sistem.
- **Konsep Visual**: *Aurora Menuju Fajar* (langit gelap, bintang, aurora tipis emerald `#10b981` / cyan / ungu `#8b5cf6`, kabut tipis, daun jatuh minimal, progres cakrawala menghangat menuju matahari terbit).
- **Teknis**: *Mobile-first*, hormati `prefers-reduced-motion`, pause animasi canvas saat tab tidak aktif, simpan progres checklist di `localStorage` (`try/catch`).

## Fase Pengerjaan
- [x] **Fase 1**: Latar aurora (`AuroraCanvas`, bintang, `FogEffect`, `FallingLeaves`), Hero (*Laporan Pagi & Malam*, tombol mulai & Laporan Malam segera hadir), dan Rora SVG dasar (diam: bernapas & berkedip, melambai di awal, balon dialog efek ketik).
- [x] **Fase 2**: Alur 6 langkah Laporan Pagi (persis sesuai spesifikasi), progress bar rasi bintang, checklist `localStorage` + tombol *Reset untuk hari baru*, deteksi hari setor bank (Senin/Rabu/Jumat), dan layar selesai.
- [x] **Fase 3**: Pose Rora per langkah (printer, mengetik, menangkap file, clipboard, menggulung kertas, melompat), animasi kartu printer, file menyatu 3 lembar, dokumen terbang ke 2 tumpukan, dan transisi cakrawala menuju fajar & matahari terbit.
- [x] **Fase 4**: Poles tampilan HP, audit `prefers-reduced-motion` & pause tab, serta pembuatan `README.md`.
