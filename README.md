# Prototipe Tokopedia: Fitur Ulasan Relevan (Eksperimen B - UX-Driven: PRD + UX Skill)

> **Mata Kuliah:** Rekayasa Interaksi (UX) – Kelas C  
> **Tugas:** Worksheet 12 & 13 – Wireframe, Prototype & Pengujian UX  
> **Metode Pengembangan:** Eksperimen B (UX-Driven: Konstruksi Terpandu dengan 5 Spesifikasi UX Resmi)  
> **Repository GitHub:** [https://github.com/ajisss24/PRD-Skill2](https://github.com/ajisss24/PRD-Skill2)  
> **Link Website (Live Demo):** [https://ajisss24.github.io/PRD-Skill2/](https://ajisss24.github.io/PRD-Skill2/)  
> **Perbandingan PRD Only vs PRD+UX Skill:** [Lihat PERBANDINGAN.md](./PERBANDINGAN.md)

---

## 📚 Paket Dokumentasi Lengkap (PRD + UX Skill)

| No | Dokumen | Peran & Isi Utama | Tautan Berkas |
|---|---|---|---|
| 1 | **PRD (di bawah / `PRD.md`)** | Kebutuhan produk, user problem, goals, functional/non-functional requirements, & business rules | [PRD.md](./PRD.md) |
| 2 | **`UX-SPEC.md`** | Sitemap, Information Architecture, skenario pengguna, & spesifikasi 5 halaman (`PAGE-01`–`PAGE-05`) | [UX-SPEC.md](./UX-SPEC.md) |
| 3 | **`DESIGN-SYSTEM.md`** | Palet warna (`#03AC0E`), tipografi, spacing kelipatan 4px, komponen, & design tokens JSON | [DESIGN-SYSTEM.md](./DESIGN-SYSTEM.md) |
| 4 | **`INTERACTION-SPEC.md`** | Perilaku interaksi filter aspek & foto (logika `AND`), reset, preview `Escape`, & mock data | [INTERACTION-SPEC.md](./INTERACTION-SPEC.md) |
| 5 | **`ACCEPTANCE-CRITERIA.md`** | Matriks uji penerimaan `AC-001` s/d `AC-026`, validasi 5 mock review, & laporan `TS-01`–`TS-12` | [ACCEPTANCE-CRITERIA.md](./ACCEPTANCE-CRITERIA.md) |
| 6 | **`AGENTS.md`** | Instruksi implementasi AI coding agent, spesifikasi data produk, & logika filter kombinasi | [AGENTS.md](./AGENTS.md) |
| 7 | **`WIREFRAME.md`** | Blueprint struktur informasi Lo-Fi 5 layar + Error State Modal (`AC-026`) | [WIREFRAME.md](./WIREFRAME.md) |
| 8 | **`CHANGELOG.md`** | Riwayat pengembangan dan pembaruan prototipe | [CHANGELOG.md](./CHANGELOG.md) |
| 9 | **`PERBANDINGAN.md`** | Analisis perbandingan lengkap **PRD Only (`PRD-Only2`)** vs **PRD + UX Skill (`PRD-Skill2`)** | [PERBANDINGAN.md](./PERBANDINGAN.md) |

---

# PRODUCT REQUIREMENTS DOCUMENT (PRD)
## Fitur: Ulasan Relevan – Tokopedia (Versi UX-Driven)
**Versi:** 2.0 (UX-Enhanced)  
**Platform:** Tokopedia Mobile & Web  
**Jenis Produk:** Fitur evaluasi ulasan produk berbasis pengelompokan aspek dan ringkasan terstruktur  
**Status:** Implemented for Usability Testing  

---

## 1. Product Overview

### 1.1 Background
Tokopedia menyediakan fitur ulasan produk yang memungkinkan pengguna melihat pengalaman pembeli lain sebelum melakukan pembelian. Namun, volume ulasan yang masif (sering kali mencapai ribuan pada produk populer) memicu fenomena *information overload* dan *decision fatigue*.

Pengguna terbebani membaca ratusan ulasan satu per satu untuk menggali aspek penting seperti kualitas material, performa fungsi, keaslian/kesesuaian deskripsi, hingga keamanan pengiriman. Banyak informasi berharga tertimbun di balik ulasan template singkat ("barang bagus", "mantap") atau ulasan yang hanya mengomentari kurir pengiriman.

Selain itu, pembeli membutuhkan ulasan yang menyertakan foto autentik untuk memverifikasi wujud fisik asli produk di tangan konsumen nyata. Kondisi ini memperpanjang *user journey* evaluasi produk dan memicu keraguan (*buyer's remorse*). Oleh karena itu, fitur **Ulasan Relevan** dirancang untuk menstrukturkan ulasan, merangkum poin esensial (kelebihan, kekurangan, dan keluhan umum), dan mempermudah penemuan foto produk asli.

### 1.2 Product Vision
Mewujudkan pengalaman evaluasi produk yang transparan, terstruktur, cepat, dan terpercaya di Tokopedia, memberdayakan calon pembeli untuk mengambil keputusan transaksi dengan penuh keyakinan (*high confidence, low cognitive overload*).

### 1.3 Target User & Persona
Target pengguna adalah calon pembeli e-commerce yang mengandalkan ulasan sebelum checkout, diwakili oleh persona:
- **Nama:** Muhammad Alfarizi Hardiansyah
- **Usia:** 21 tahun
- **Pekerjaan:** Mahasiswa
- **Karakteristik:** Teliti, melek teknologi, memiliki anggaran terbatas, sangat mempertimbangkan kekurangan produk dan foto asli sebelum membeli perangkat elektronik.

---

## 2. User Problems & Problem Statement

### 2.1 Daftar Permasalahan Pengguna
| ID | Permasalahan Utama | Dampak UX terhadap Pengguna |
|---|---|---|
| **P-01** | Pengguna kesulitan menyaring ulasan berdasarkan aspek spesifik produk (misal: hanya ingin mengecek kualitas atau fungsi produk). | Beban kognitif tinggi karena harus membaca banyak ulasan yang tidak relevan. |
| **P-02** | Rangkuman kelebihan dan kekurangan produk tidak tersedia secara instan; tersebar di banyak ulasan acak. | Pengguna membutuhkan waktu riset lebih lama dan rawan membatalkan niat beli (*abandonment*). |
| **P-03** | Pengguna sulit membedakan apakah keluhan tertentu adalah masalah umum pembeli atau sekadar insiden tunggal. | Menimbulkan ketidakpastian risiko yang menghambat penyelesaian transaksi. |
| **P-04** | Pengguna kesulitan menemukan ulasan yang melampirkan foto autentik produk. | Pengguna ragu apakah produk yang diterima sesuai dengan foto dan deskripsi penjual (*expectation gap*). |

### 2.2 Problem Statement
*"Calon pembeli Tokopedia memerlukan metode yang ringkas, terstruktur, dan objektif dalam mengevaluasi ulasan produk, agar dapat memverifikasi kualitas fisik, fungsi, kelemahan, serta kesesuaian produk secara cepat tanpa mengalami kelelahan informasi."*

---

## 3. Product Goals & Success Metrics

### 3.1 Product Goals
1. Mengurangi waktu evaluasi ulasan produk (*Time on Task*) dibanding membaca ulasan secara manual.
2. Meningkatkan *Task Completion Rate* dalam menemukan ringkasan, aspek relevan, dan foto asli produk hingga $\ge 80\%$.
3. Menghadirkan antarmuka evaluasi ulasan yang *human-centered*, terstruktur, dan tervalidasi melalui *Usability Testing* (*Think Aloud*) serta wawancara pengguna.

### 3.2 Success Metrics
| ID | Indikator Keberhasilan | Target |
|---|---|---|
| **SM-01** | Keberhasilan menemukan ulasan aspek tertentu | $\ge 80\%$ pengguna uji berhasil menyelesaikan tugas |
| **SM-02** | Keberhasilan menemukan ulasan berfoto dan membuka preview | $\ge 80\%$ pengguna uji berhasil menyelesaikan tugas |
| **SM-03** | Pemahaman kelebihan, kekurangan, & keluhan via ringkasan | $\ge 80\%$ pengguna uji dapat menyebutkan poin utama secara tepat |
| **SM-04** | Tingkat kemudahan penggunaan & kejelasan interaksi (*Usability Testing* & Wawancara) | Mayoritas tugas terselesaikan mandiri dengan tingkat kesalahan rendah serta umpan balik positif pada sesi *Think Aloud* & wawancara |

---

## 4. Functional Requirements (FR)

| ID | Nama Fitur | Deskripsi dan Perilaku Antarmuka | Prioritas |
|---|---|---|---|
| **FR-01** | Filter Aspek Ulasan | Kontrol filter chip horizontal (`Semua`, `Kualitas`, `Fungsi`, `Kesesuaian dengan Deskripsi`, `Pengiriman`). Mendukung *active state*, visual counter hasil, dan reset instan. | Must Have |
| **FR-02** | Pengelompokan Ulasan | Pengelompokan dinamis daftar ulasan sesuai aspek yang dipilih dengan tetap menampilkan konteks ulasan asli. | Must Have |
| **FR-03** | Ringkasan Kelebihan & Kekurangan | Visual card terstruktur untuk **Kelebihan**, **Kekurangan**, dan **Keluhan Umum** yang konsisten dengan daftar ulasan sumber. | Must Have |
| **FR-04** | Identifikasi Keluhan Umum | Kartu **Keluhan Umum** yang merangkum masalah berulang pembeli (mis. koneksi terputus, mikrofon kurang jelas). | Should Have |
| **FR-05** | Filter Ulasan dengan Foto & Modal Preview | Checkbox `"Dengan Foto"` (logika kombinasi `AND`) dan modal preview foto (`"Foto Ulasan dari <Nama>"`) yang dapat ditutup via tombol tutup, `X`, klik backdrop, maupun tombol `Escape`. | Must Have |

---

## 5. Non-Functional Requirements (NFR)
- **NFR-01 (Performance):** Respons interaksi filter instan tanpa *page reload* pada data lokal.
- **NFR-02 (Usability & Accessibility):** Keterbacaan teks memadai, filter aktif tidak hanya dibedakan warna (`AC-020`), dan modal preview foto dapat ditutup dengan tombol keyboard `Escape` (`AC-023`).
- **NFR-03 (Responsive Layout):** Konsistensi tata letak pada viewport smartphone (`max-w-[430px]`) dan desktop (`max-w-4xl`), tanpa *horizontal overflow* (`AC-015`).
- **NFR-04 (Traceability & Fallback):** Ulasan asli tetap dapat dibaca langsung sebagai sumber informasi (`AC-009`), dan gambar gagal muat ditangani placeholder aman `onError` (`AC-026`).

---

## 6. Business Rules (BR)
- **BR-01:** Filter aspek menyaring ulasan sesuai kategori aspek (`Semua`, `Kualitas`, `Fungsi`, `Kesesuaian dengan Deskripsi`, `Pengiriman`).
- **BR-02:** Pengguna dapat mengombinasikan filter aspek dan filter foto secara bersamaan menggunakan logika **`AND`**.
- **BR-03:** Jika kombinasi filter menghasilkan `0` ulasan (seperti `Pengiriman` + `Dengan Foto`), sistem wajib menampilkan *Empty State* informatif disertai tombol pemulihan `"Tampilkan Semua Ulasan"` (`AC-012`, `AC-025`).
- **BR-04:** Ringkasan ulasan tidak berubah ketika filter daftar ulasan diubah dan tidak diklaim sebagai hasil analisis AI *real-time* (`AC-009`).

---

## 📱 Alur Interaksi 5 Layar & Error Handling (Worksheet 12)
Prototipe menampilkan produk **Headphone Wireless Bluetooth** (`Rp249.000`, rating `4.8`, `1.250` ulasan, toko **Audio Store** di Jakarta Pusat) dengan 5 skenario layar terhubung:

1. **Layar 1 – Detail Produk (`pdp` / `PAGE-01`):**
   - Showcase produk *Headphone Wireless Bluetooth*, harga `Rp249.000`, rating `4.8` (`1.250` ulasan), badge Official Store **Audio Store**, serta banner **Ulasan Relevan & Ringkasan** dengan CTA `"Lihat Ulasan Relevan (5 Ulasan Terverifikasi)"`.
2. **Layar 2 – Ringkasan Ulasan (`reviews_summary` / `PAGE-02`):**
   - Overview rating `4.8` dan 3 kartu ringkasan: **Kelebihan**, **Kekurangan**, dan **Keluhan Umum**, disertai daftar 5 ulasan simulasi (`Andi`, `Siti`, `Budi`, `Rina`, `Dimas`).
3. **Layar 3 – Filter Aspek (`aspect_filter` / `PAGE-04`):**
   - Filter chip aspek (`Semua`, `Kualitas`, `Fungsi`, `Kesesuaian dengan Deskripsi`, `Pengiriman`) dengan *active state* visual, counter hasil instan, dan tombol `"Reset Filter (AC-013)"`.
4. **Layar 4 – Filter Foto & Modal Preview (`photo_filter` / `PAGE-03` & `PAGE-05`):**
   - Checkbox `"Dengan Foto"` yang menggunakan logika kombinasi `AND` terhadap aspek aktif.
   - Klik thumbnail foto membuka **Modal Preview Foto** yang dapat ditutup lewat tombol `"Tutup Preview"`, ikon `X`, klik backdrop, maupun tombol `Escape` (`AC-023`).
5. **Layar 5 – Keluhan, Empty State (`AC-012`, `AC-025`) & Error State (`AC-026`):**
   - Kombinasi filter `Pengiriman` + `Dengan Foto` menghasilkan `0` ulasan dan memicu **Empty State** (`"Tidak ada ulasan ditemukan."`) beserta tombol pemulihan `"Tampilkan Semua Ulasan"`.
   - Tersedia tombol **`⚠️ Uji Error`** di panel atas untuk menampilkan **Error State Modal** (`"Gagal Memuat Data Ulasan"`) dengan CTA **`Coba Lagi`** serta simulasi fallback placeholder gambar `onError` (`AC-026`) pada seluruh elemen foto dan avatar.

---

## 🔍 Ringkasan Perbandingan: PRD Only vs PRD + UX Skill

| Aspek | Eksperimen A (`PRD-Only2`) | Eksperimen B (`PRD-Skill2`) |
|---|---|---|
| **Acuan Dokumentasi** | Hanya `PRD.md` + `WIREFRAME.md` | `PRD.md` + 5 dokumen spesifikasi UX (`UX-SPEC.md`, `DESIGN-SYSTEM.md`, `INTERACTION-SPEC.md`, `ACCEPTANCE-CRITERIA.md`, `AGENTS.md`) + `WIREFRAME.md` |
| **Produk & Data Uji** | *SoundPulse ANC Pro Wireless Earbuds* (`Rp489.000`), 8 ulasan multi-aspek | *Headphone Wireless Bluetooth* (`Rp249.000`), 5 ulasan terstruktur (`AGENTS.md`) untuk validasi deterministik |
| **Design Tokens** | Warna & spacing ditulis langsung di kode tanpa spesifikasi token | Mengacu pada `DESIGN-SYSTEM.md` (`#03AC0E`, `#008A0A`, `#E8F8E9`, spacing kelipatan `4px`, radius `8/12/999px`) |
| **Penyajian Ringkasan & Keluhan** | Terpisah ke 3 tab (`Ulasan`, `Ringkasan Pros/Cons`, `Keluhan Umum`) | Ringkasan `Kelebihan`, `Kekurangan`, dan `Keluhan Umum` tampil langsung berdampingan di atas daftar ulasan |
| **Empty State & Edge Cases** | Dipicu tombol simulasi buatan (`"Uji Filter Kosong"`), belum ada `onError` fallback & shortcut `Escape` | Muncul alami dari kombinasi `Pengiriman + Dengan Foto = 0` (`AC-025`), support tombol `Escape` (`AC-023`), serta modal Error State & fallback gambar `onError` (`AC-026`) |

> Ulasan perbandingan lengkap tersedia di **[PERBANDINGAN.md](./PERBANDINGAN.md)**.

---

## 📐 Fitur Mode Wireframe Lo-Fi (Hitam Putih / Grayscale) & Viewport
Pada control bar di bagian atas prototipe tersedia:
- **`✨ Prototipe Hi-Fi`** / **`📐 Wireframe Lo-Fi (B&W)`**: mengubah seluruh antarmuka (termasuk modal preview & error modal) ke mode grayscale dengan kotak placeholder blueprint (`✕`).
- **`Mobile` / `Desktop`**: menguji tampilan responsif smartphone (`max-w-[430px]`) dan desktop (`max-w-4xl`).
- **`⚠️ Uji Error`**: memicu Error State Modal dan pengujian fallback gambar `onError` (`AC-026`).

---

## 🛠️ Cara Menjalankan Secara Lokal

```bash
# 1. Clone repository
git clone https://github.com/ajisss24/PRD-Skill2.git

# 2. Masuk ke folder proyek
cd PRD-Skill2

# 3. Pasang dependensi
npm install

# 4. Jalankan server lokal
npm run dev
```

Buka peramban di `http://localhost:5173` atau akses langsung live demo publik: **[https://ajisss24.github.io/PRD-Skill2/](https://ajisss24.github.io/PRD-Skill2/)**.
