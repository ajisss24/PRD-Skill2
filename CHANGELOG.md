# Changelog – Eksperimen B: UX-Driven (PRD + 5 Spesifikasi UX)

Semua riwayat pengembangan, penyelarasan spesifikasi UX, dan pembaruan pada repositori [PRD-Skill2](https://github.com/ajisss24/PRD-Skill2.git) dicatat di file ini.

---

## [2.2.0] - 2026-12-17
### Added
- Menambahkan dokumen **`PERBANDINGAN.md`** yang memuat perbandingan komprehensif antara proyek **PRD Only (`PRD-Only2`)** dengan **PRD + UX Skill (`PRD-Skill2`)** dari sisi artefak spesifikasi, design system, struktur mock data, tata letak ringkasan & keluhan, penanganan *Empty State*/*Error State*, dan catatan observasi UX.
- Menyertakan dokumen **PRD v2.0** lengkap langsung di dalam **`README.md`** serta ringkasan perbandingan PRD Only vs PRD+UX Skill dan tautan live demo (`https://ajisss24.github.io/PRD-Skill2/`).

### Changed
- Menyelaraskan `PRD.md` dan `README.md` pada bagian *Product Goals* & *Success Metrics* (`SM-04`) agar menggunakan evaluasi **Usability Testing (*Think Aloud*) & wawancara pengguna** (selaras dengan pelaksanaan Worksheet 13 tanpa penyebaran kuesioner SUS).
- Menghapus 3 berkas duplikat lama (`ACCEPTANCE.md`, `DESIGN-SYS.md`, `INTERACTION.md`) dan membakukan rujukan ke 5 berkas spesifikasi UX Skill resmi: `UX-SPEC.md`, `DESIGN-SYSTEM.md`, `INTERACTION-SPEC.md`, `ACCEPTANCE-CRITERIA.md`, dan `AGENTS.md`.

---

## [2.1.0] - 2026-12-07
### Added
- Implementasi komponen `FallbackImage` di `src/App.jsx` untuk menangani gambar gagal dimuat (`onError`) sesuai **`AC-026`**, menampilkan placeholder aman pada gambar produk, avatar reviewer, thumbnail ulasan, dan modal preview foto tanpa merusak layout.
- Menambahkan **Error State Modal** (`"Gagal Memuat Data Ulasan"`) yang dapat dipicu melalui tombol **`⚠️ Uji Error`** di panel kontrol atas, lengkap dengan checkbox simulasi gambar gagal dimuat (`AC-026`), tombol **`Tutup`**, dan CTA **`Coba Lagi`** dengan indikator loading serta status filter yang tetap aman.

### Changed
- Menyelaraskan `WIREFRAME.md` dan `README.md` dengan implementasi 5 layar aktual (*Headphone Wireless Bluetooth*) dan alur Error State (`AC-026`).

---

## [2.0.1] - 2026-11-27
### Changed
- Menerapkan paket 5 dokumen spesifikasi UX Skill resmi:
  - `UX-SPEC.md` v1.0 (UX Overview, Persona, Sitemap IA, spesifikasi `PAGE-01`–`PAGE-05`, User Flow, dan Empty State).
  - `DESIGN-SYSTEM.md` v1.0 (Token warna resmi `#03AC0E` / `#008A0A` / `#E8F8E9`, skala tipografi, spacing kelipatan `4px`, spesifikasi komponen, dan token JSON).
  - `INTERACTION-SPEC.md` v1.0 (Aturan interaksi filter aspek single-select, toggle `Dengan Foto`, logika kombinasi `AND`, reset, dan preview modal `Escape`).
  - `ACCEPTANCE-CRITERIA.md` v1.0 (Matriks `AC-001` s/d `AC-026`, validasi 5 data ulasan, dan laporan skenario uji `TS-01`–`TS-12`).
  - `AGENTS.md` v1.0 (Spesifikasi mock data produk, 5 ulasan simulasi, dan aturan filter `AND`).
- Menyesuaikan `src/data/reviewsData.js` dan `src/App.jsx` menjadi produk **Headphone Wireless Bluetooth** (`Rp249.000`, rating `4.8`, `1.250` ulasan, toko **Audio Store**) dengan 5 data ulasan simulasi (`Andi`, `Siti`, `Budi`, `Rina`, `Dimas`), 3 kartu ringkasan langsung (*Kelebihan*, *Kekurangan*, *Keluhan Umum*), listener keyboard `Escape` (`AC-023`), serta kondisi *Empty State* alami pada kombinasi `Pengiriman + Dengan Foto = 0` (`AC-025`).

---

## [2.0.0] - 2026-11-27
### Added
- Inisialisasi repositori Eksperimen B (`PRD-Skill2`) dengan pendekatan **UX-Driven**.
- Implementasi aplikasi prototipe React + Vite + Tailwind CSS + Lucide Icons dengan switcher **Mode Prototipe Hi-Fi** vs **Mode Wireframe Lo-Fi (B&W Grayscale)** dan toggle viewport **Mobile** vs **Desktop**.
- Konfigurasi deployment otomatis GitHub Pages melalui `.github/workflows/deploy.yml`.
