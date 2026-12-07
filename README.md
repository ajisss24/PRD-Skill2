# Prototipe Tokopedia: Fitur Ulasan Relevan (Eksperimen B - UX-Driven: PRD + UX Skill)

> **Mata Kuliah:** Rekayasa Interaksi (UX) – Kelas C  
> **Tugas:** Worksheet 12 – Wireframe and Prototype (Merancang Tampilan dan Prototipe)  
> **Metode Pengembangan:** Eksperimen B (UX-Driven: Konstruksi Terpandu dengan Spesifikasi UX Resmi)  
> **Repository GitHub:** [https://github.com/ajisss24/PRD-Skill2.git](https://github.com/ajisss24/PRD-Skill2.git)  
> **Live Demo Publik:** [https://ajisss24.github.io/PRD-Skill2/](https://ajisss24.github.io/PRD-Skill2/)  

---

## 🌟 Tentang Eksperimen B (UX-Driven)
Berbeda dengan Eksperimen A (Baseline) yang hanya berpatokan pada PRD awal, **Eksperimen B** dibangun menggunakan pendekatan **UX-Driven menyeluruh** yang dipandu oleh dokumen spesifikasi berikut:

| No | Dokumen Spesifikasi | Fokus & Peran UX | Tautan Berkas |
|---|---|---|---|
| 1 | **`PRD.md`** | Kebutuhan produk, user problem, dan ruang lingkup fitur | [Lihat PRD.md](./PRD.md) |
| 2 | **`UX-SPEC.md`** | Sitemap, IA, skenario pengguna, dan spesifikasi 5 halaman (`PAGE-01`–`PAGE-05`) | [Lihat UX-SPEC.md](./UX-SPEC.md) |
| 3 | **`DESIGN-SYSTEM.md`** | Warna (`#03AC0E`), tipografi, spacing, komponen, dan design tokens | [Lihat DESIGN-SYSTEM.md](./DESIGN-SYSTEM.md) |
| 4 | **`INTERACTION-SPEC.md`** | Perilaku filter aspek/foto (logika `AND`), reset, preview, & fallback gambar | [Lihat INTERACTION-SPEC.md](./INTERACTION-SPEC.md) |
| 5 | **`ACCEPTANCE-CRITERIA.md`** | Matriks uji penerimaan `AC-001` s/d `AC-026` & validasi 5 mock review | [Lihat ACCEPTANCE-CRITERIA.md](./ACCEPTANCE-CRITERIA.md) |
| 6 | **`AGENTS.md`** | Aturan implementasi mock data (`Headphone Wireless Bluetooth`) & filter `AND` | [Lihat AGENTS.md](./AGENTS.md) |
| 7 | **`WIREFRAME.md`** | Blueprint struktur informasi Lo-Fi untuk 5 layar & Error State | [Lihat WIREFRAME.md](./WIREFRAME.md) |

---

## 📱 Alur Interaksi 5 Layar & Error Handling (Worksheet 12)
Prototipe menampilkan produk **Headphone Wireless Bluetooth** (`Rp249.000`, rating `4.8`, `1.250` ulasan, toko **Audio Store**) dengan 5 skenario layar terhubung:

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

Buka peramban di `http://localhost:5173`.
