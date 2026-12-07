# DOKUMENTASI WIREFRAME & STRUKTUR INFORMASI (UX-DRIVEN)
## Fitur: Ulasan Relevan – Tokopedia
**Mata Kuliah:** Rekayasa Interaksi (UX)  
**Tugas:** Worksheet 12 – Wireframe and Prototype  
**Produk Acuan:** Headphone Wireless Bluetooth (`Rp249.000` • `Audio Store`)  
**Persona Pengguna:** Muhammad Alfarizi Hardiansyah (21 tahun, Mahasiswa) / Pembeli Tokopedia  

---

## 📌 Ringkasan 5 Layar Wireframe & Error State

Rancangan wireframe ini menerjemahkan kebutuhan pengguna dalam `UX-SPEC.md`, `DESIGN-SYSTEM.md`, `INTERACTION-SPEC.md`, dan `ACCEPTANCE-CRITERIA.md` menjadi antarmuka struktural (*low-fidelity*) yang menghubungkan 5 layar utama serta *Error State Modal* (`AC-026`):

```mermaid
flowchart LR
    L1["1. Detail Produk (pdp / PAGE-01)"] -->|Klik Lihat Ulasan Relevan| L2["2. Ringkasan Ulasan (PAGE-02)"]
    L2 -->|Pilih Chip Aspek| L3["3. Filter Aspek (PAGE-04)"]
    L3 -->|Aktifkan Dengan Foto & Klik Foto| L4["4. Filter Foto & Modal Preview (PAGE-05)"]
    L4 -->|Kombinasi Pengiriman + Dengan Foto| L5["5. Keluhan & Empty State (AC-012, AC-025)"]
    L5 -->|Klik Tampilkan Semua Ulasan / Kembali| L1
    L2 -.->|Klik Uji Error / Gambar Gagal| ERR["Error State Modal & Fallback onError (AC-026)"]
    ERR -.->|Klik Coba Lagi| L2
```

---

## 📐 Blueprint Struktur Informasi & Komponen Per Layar

### 1. LAYAR 1 – Detail Produk (`pdp` / `PAGE-01`, `AC-001`)
*Tujuan Layar:* Menyajikan informasi dasar produk dan menyediakan pintu masuk (*entry point*) yang jelas menuju fitur Ulasan Relevan.

```text
+-------------------------------------------------------+
| [tokopedia]  [ Search: Headphone Wireless Bluetooth ] |
|                                          [Bell] [Cart]|
+-------------------------------------------------------+
| [Detail Produk]   [Ulasan (1250)]                     |
+-------------------------------------------------------+
|                                                       |
|              [  AREA FOTO PRODUK  ]                   |
|                     [  ✕  ]                           |
|            [ WIREFRAME: FOTO PRODUK ]                 |
|      Headphone Wireless Bluetooth • Placeholder       |
|                                            1 / 3 Foto |
+-------------------------------------------------------+
| [Official Store] Toko: Audio Store (Jakarta Pusat)    |
| Headphone Wireless Bluetooth                          |
| Rp249.000                                             |
| ★ 4.8 • 1250 Ulasan                                   |
+-------------------------------------------------------+
| ===================================================== |
| [💬] [FITUR ULASAN RELEVAN]                           |
| Ulasan Relevan & Ringkasan                            |
| Temukan ulasan berdasarkan aspek dan ringkasan...     |
| [ >>> Lihat Ulasan Relevan (5 Ulasan Terverifikasi) ] |
| ===================================================== |
+-------------------------------------------------------+
| [ + Keranjang ]                [ Beli Langsung ]      |
+-------------------------------------------------------+
```

---

### 2. LAYAR 2 – Ringkasan Ulasan (`reviews_summary` / `PAGE-02`, `AC-002`, `AC-009`)
*Tujuan Layar:* Menampilkan rating keseluruhan, ringkasan 3 kelompok utama (`Kelebihan`, `Kekurangan`, `Keluhan Umum`), kontrol filter, dan daftar ulasan asli (`5 mock reviews`).

```text
+-------------------------------------------------------+
| [< Kembali]  [ Search: Headphone Wireless Bluetooth ] |
+-------------------------------------------------------+
| [Detail Produk]   [*Ulasan (1250)*]                   |
+-------------------------------------------------------+
| Ulasan Pembeli                           4.8 ★★★★★    |
| Berdasarkan 1250 ulasan keseluruhan                   |
+-------------------------------------------------------+
| RINGKASAN ULASAN (KELEBIHAN, KEKURANGAN, KELUHAN UMUM)|
| +---------------+ +---------------+ +---------------+ |
| | [✓] Kelebihan | | [-] Kekurangan| | [!] Keluhan   | |
| | • Suara cukup | | • Mikrofon    | |   Umum        | |
| |   jernih      | |   kurang      | | • Koneksi BT  | |
| | • Baterai     | |   optimal     | |   terputus    | |
| |   cukup awet  | | • Koneksi     | | • Mikrofon    | |
| | • Desain      | |   terputus    | |   kurang jelas| |
| |   nyaman      | | • Material    | |   saat call   | |
| +---------------+ +---------------+ +---------------+ |
+-------------------------------------------------------+
| Filter Aspek Produk:                                  |
| [*Semua*] [Kualitas] [Fungsi] [Kesesuaian...] [Peng..]|
| [ ] Dengan Foto                       Hasil: 5 ulasan |
+-------------------------------------------------------+
| [Daftar 5 Ulasan Simulasi: Andi, Siti, Budi, Rina...] |
+-------------------------------------------------------+
```

---

### 3. LAYAR 3 – Filter Aspek (`aspect_filter` / `PAGE-04`, `AC-003` s/d `AC-005`)
*Tujuan Layar:* Mempersempit ulasan pada satu aspek produk yang dipilih dengan feedback visual aktif dan tombol reset (`AC-013`).

```text
+-------------------------------------------------------+
| Filter Aspek Produk:            [Reset Filter AC-013] |
+-------------------------------------------------------+
| [Semua] [*Kualitas*] [Fungsi] [Kesesuaian...] [Peng.] |
+-------------------------------------------------------+
| [ ] Dengan Foto                       Hasil: 1 ulasan |
+-------------------------------------------------------+
| +---------------------------------------------------+ |
| | [USR] Andi                                 ★★★★★  | |
| |       12 Nov 2026                                 | |
| | (Aspek: Kualitas)                                 | |
| | "Kualitas suara cukup jernih dan nyaman digunakan | |
| |  untuk mendengarkan musik."                       | |
| | [ ✕ Foto ]                                        | |
| +---------------------------------------------------+ |
+-------------------------------------------------------+
```

---

### 4. LAYAR 4 – Filter Foto & Modal Preview (`photo_filter` / `PAGE-03` & `PAGE-05`, `AC-006`, `AC-011`)
*Tujuan Layar:* Menyaring hanya ulasan yang menyertakan foto (`Andi`, `Budi`, `Dimas`) dan menyediakan modal zoom preview dengan penutupan via tombol atau keyboard `Escape` (`AC-023`).

```text
+-------------------------------------------------------+
| Filter Aspek Produk:            [Reset Filter AC-013] |
| [*Semua*] [Kualitas] [Fungsi] [Kesesuaian...] [Peng.] |
| [✓] Dengan Foto                       Hasil: 3 ulasan |
+-------------------------------------------------------+
| [Kartu Ulasan Andi / Budi / Dimas dengan Thumbnail]   |
|                                                       |
|   =================================================   |
|   || Foto Ulasan dari Dimas                  [X] ||   |
|   ||---------------------------------------------||   |
|   ||           +---------------------+           ||   |
|   ||           |          ✕          |           ||   |
|   ||           | [ PREVIEW FOTO      |           ||   |
|   ||           |   RESOLUSI PENUH ]  |           ||   |
|   ||           +---------------------+           ||   |
|   || "Mikrofon kurang jelas ketika digunakan     ||   |
|   ||  untuk panggilan telepon."                  ||   |
|   || [ >>> Tutup Preview <<< ]                   ||   |
|   =================================================   |
+-------------------------------------------------------+
```

---

### 5. LAYAR 5 – Keluhan, Empty State (`AC-012`, `AC-025`) & Error State (`AC-026`)
*Tujuan Layar:* Menampilkan *Empty State* ramah pengguna ketika kombinasi filter tidak memiliki hasil (mis. `Pengiriman` + `Dengan Foto`), serta menyediakan penanganan **Error State Modal** dan fallback gambar `onError`.

```text
+-------------------------------------------------------+
| [Kartu Ringkasan Keluhan Umum tetap tampil di atas]   |
+-------------------------------------------------------+
| Filter Aspek Produk:            [Reset Filter AC-013] |
| [Semua] [Kualitas] [Fungsi] [Kesesuaian] [*Pengiriman*]
| [✓] Dengan Foto                       Hasil: 0 ulasan |
+-------------------------------------------------------+
| +---------------------------------------------------+ |
| |                      ( 🔍 )                       | |
| |             Tidak ada ulasan ditemukan.           | |
| |  Coba ubah pilihan aspek atau nonaktifkan filter  | |
| |       foto untuk melihat ulasan lainnya.          | |
| |          [ >>> Tampilkan Semua Ulasan <<< ]       | |
| +---------------------------------------------------+ |
+-------------------------------------------------------+

   ===================================================
   || [!] Gagal Memuat Data Ulasan              [X] ||
   ||-----------------------------------------------||
   || Terjadi kendala sementara saat memuat gambar  ||
   || atau pembaruan daftar ulasan produk           ||
   || Headphone Wireless Bluetooth.                 ||
   ||                                               ||
   || [Status filter & info produk tetap aman.]     ||
   || [ ] Simulasikan Gambar Gagal Dimuat (AC-026)  ||
   ||                                               ||
   || [   Tutup   ]        [ ↻  Coba Lagi  ]        ||
   ===================================================
```
