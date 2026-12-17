# Perbandingan Pendekatan: PRD Only vs PRD + UX Skill

**Proyek:** Fitur Ulasan Relevan – Tokopedia  
**Mata Kuliah:** Rekayasa Interaksi (UX) – Kelas C  
**Mahasiswa:** Azis Disha Rono Suryo (`202310370311300`)  

Dokumen ini membandingkan dua hasil perancangan dan implementasi prototipe yang dikembangkan untuk menyelesaikan masalah yang sama (*Review Information Overload* pada halaman produk Tokopedia):
- **Eksperimen A (`PRD-Only2`) — PRD Only (Baseline):** [https://github.com/ajisss24/PRD-Only2](https://github.com/ajisss24/PRD-Only2) • Live: [https://ajisss24.github.io/PRD-Only2/](https://ajisss24.github.io/PRD-Only2/)
- **Eksperimen B (`PRD-Skill2`) — PRD + UX Skill (UX-Driven):** [https://github.com/ajisss24/PRD-Skill2](https://github.com/ajisss24/PRD-Skill2) • Live: [https://ajisss24.github.io/PRD-Skill2/](https://ajisss24.github.io/PRD-Skill2/)

---

## 1. Ringkasan Perbandingan Menyeluruh

| Dimensi Perbandingan | Eksperimen A: PRD Only (`PRD-Only2`) | Eksperimen B: PRD + UX Skill (`PRD-Skill2`) |
|---|---|---|
| **Artefak Spesifikasi Acuan** | Hanya mengandalkan **1 dokumen utama** (`PRD.md` v1.0) ditambah `WIREFRAME.md`, `CHANGELOG.md`, dan `README.md`. | Menggunakan **6 dokumen terstruktur**: `PRD.md` v2.0, `UX-SPEC.md`, `DESIGN-SYSTEM.md`, `INTERACTION-SPEC.md`, `ACCEPTANCE-CRITERIA.md` (`AC-001`–`AC-026`), dan `AGENTS.md` (ditambah `WIREFRAME.md`). |
| **Produk & Data Simulasi (`src/data/reviewsData.js`)** | Produk *SoundPulse ANC Pro Wireless Earbuds* (`Rp489.000`, diskon 35%, 3 varian warna, `AudioTech Official Store`, 1.248 ulasan). Menggunakan **8 ulasan** dengan multi-aspek per ulasan (`aspects: [...]`) dan multi-foto. | Produk **Headphone Wireless Bluetooth** (`Rp249.000`, `Audio Store`, 1.250 ulasan). Menggunakan **5 ulasan terstandardisasi** (`Andi`, `Siti`, `Budi`, `Rina`, `Dimas`), masing-masing 1 aspek agar setiap skenario uji (`AGENTS.md` & `ACCEPTANCE-CRITERIA.md`) terverifikasi secara deterministik. |
| **Konsistensi Design System** | Tidak memiliki dokumen token desain terpisah. Warna di kode memakai variasi hijau (`#00AA5B`, `#038848`) dan font `Open Sans` secara ad-hoc di `App.jsx` & `index.html`. | Mengacu pada `DESIGN-SYSTEM.md` v1.0: token warna eksplisit (`#03AC0E`, `#008A0A`, `#E8F8E9`, `#F3FBF3`, `#F5F6F8`, `#E5E7EB`, `#212121`, `#6D7588`), radius (`8px`, `12px`, `999px`), spacing kelipatan `4px`, serta pemakaian ikon Lucide yang terstandar (`Star`, `CircleCheck`, `CircleMinus`, `CircleAlert`, `Image`, `X`). |
| **Arsitektur Informasi & Tata Letak Ringkasan** | Halaman evaluasi dibagi ke **3 sub-tab** (`Ulasan`, `Ringkasan Pros/Cons`, `Keluhan Umum`). Pengguna harus berpindah tab untuk melihat ringkasan vs daftar ulasan penuh. | Menerapkan prinsip *Visibility* & *Progressive Disclosure* (`UX-SPEC.md`): rating overview dan **3 kartu ringkasan** (**Kelebihan**, **Kekurangan**, **Keluhan Umum**) tampil berdampingan di atas daftar ulasan pada satu alur halaman, sehingga pengguna dapat langsung memindai poin penting lalu memeriksa ulasan asli di bawahnya. |
| **Pencantuman Angka Sentimen & Klaim AI** | Menampilkan klaim seperti *"Otomatis dirangkum"*, persentase sentimen (mis. `92%`, `17% ulasan`), dan jumlah frekuensi keluhan (`18`, `12`, `5`) pada data dummy. | Diatur ketat oleh **`AC-009`**: ringkasan tidak berubah ketika filter diubah, konsisten dengan mock data, dan **tidak mengklaim sebagai hasil analisis AI real-time**. |
| **Perilaku Filter & Pemicu Empty State** | Filter aspek menggunakan 5 tab (`Semua`, `Kualitas`, `Fungsi`, `Kesesuaian`, `Pengiriman`) dengan label panjang; *Empty State* dipicu tombol simulasi buatan **`Uji Filter Kosong`** (`showEmptySimulation`) karena kombinasi data mock masih menghasilkan ulasan. | Filter chip menggunakan logika kombinasi **`AND`** (`INTERACTION-SPEC.md` Bab 7). *Empty State* (`"Tidak ada ulasan ditemukan."`) muncul **secara alami** ketika aspek **`Pengiriman`** dikombinasikan dengan checkbox **`Dengan Foto`** (`0` hasil, `AC-012` & `AC-025`), tanpa tombol simulasi buatan di area konten. |
| **Interaksi Modal Preview Foto & Aksesibilitas** | Modal lightbox hanya dapat ditutup melalui tombol `X` atau tombol tutup di modal; belum ada listener keyboard `Escape`. | Modal `"Foto Ulasan dari <Nama>"` dapat ditutup lewat ikon `X`, tombol `"Tutup Preview"`, klik area backdrop, **serta tombol keyboard `Escape`** (`AC-023`). |
| **Penanganan Error & Gambar Gagal Dimuat** | Belum memiliki fallback khusus saat URL gambar gagal dimuat dan belum memiliki *Error State Modal*. | Mengimplementasikan komponen **`FallbackImage`** dengan fallback placeholder `onError` (`AC-026`) pada foto produk, avatar, thumbnail ulasan, dan preview modal, serta **Error State Modal** (`"Gagal Memuat Data Ulasan"` + CTA **`Coba Lagi`**) lewat tombol **`⚠️ Uji Error`**. |
| **Kriteria Penerimaan & Uji Terukur** | `PRD.md` hanya mencantumkan 10 Acceptance Criteria tingkat tinggi (`AC-01`–`AC-10`) tanpa matriks uji skenario. | `ACCEPTANCE-CRITERIA.md` merinci **26 Acceptance Criteria (`AC-001`–`AC-026`)** lengkap dengan kondisi *Given–When–Then*, ekspektasi jumlah hasil per kombinasi filter, dan tabel eksekusi `TS-01`–`TS-12`. |

---

## 2. Dampak Nyata Pendekatan PRD + UX Skill Terhadap Kualitas Prototipe

### A. Keunggulan yang Dihasilkan `PRD-Skill2` (PRD + UX Skill)
1. **Spesifikasi Lebih Presisi & Teruji (*Testable*):**
   Dengan adanya `AGENTS.md`, `INTERACTION-SPEC.md`, dan `ACCEPTANCE-CRITERIA.md`, perilaku antarmuka tidak lagi bergantung pada interpretasi bebas pengembang. Contohnya, aturan kombinasi `AND` dan kasus batas `Pengiriman + Dengan Foto = 0` (`AC-025`) memastikan *Empty State* muncul dari alur nyata pengguna, bukan sekadar tombol simulasi dummy.
2. **Konsistensi Visual & Pemisahan Hierarki:**
   `DESIGN-SYSTEM.md` menghilangkan inkonsistensi warna (di `PRD-Only2` terdapat perbedaan hijau `#00AA5B` vs `#038848` tanpa panduan token) dan mengatur warna semantik yang jelas untuk status positif (`#16A34A`), peringatan (`#F59E0B`), dan negatif (`#DC2626`).
3. **Kesiapan Edge Case & Error Recovery (`AC-023`, `AC-026`):**
   Spesifikasi UX Skill secara eksplisit meminta dukungan penutupan modal melalui `Escape` (`AC-023`), pencegahan *horizontal overflow* (`AC-015`), dan fallback ketika gambar gagal dimuat (`AC-026`). Hal ini mendorong penambahan komponen `FallbackImage` dan Error State Modal yang tidak terpikirkan saat hanya membaca PRD awal.
4. **Kejujuran Konteks & Keterlacakan Data (`AC-009` & `AC-016`):**
   `PRD-Skill2` menghindari klaim AI *real-time* atau angka statistik fiktif pada ringkasan, serta menjaga agar ringkasan selalu statis di atas daftar ulasan asli sehingga pengguna dapat memverifikasi konteks sumbernya langsung.

---

### B. Kelebihan Tertentu di `PRD-Only2` & Temuan Area Perbaikan pada `PRD-Skill2`
Pendekatan **PRD + UX Skill** juga tetap memiliki aspek yang perlu dikritisi berdasarkan perbandingan kode dan persiapan *Usability Testing* (Worksheet 13):

1. **Tautan Pintas dari Ringkasan ke Ulasan Sumber (`BR-08`):**
   - Pada **`PRD-Only2`**, item Kelebihan, Kekurangan, dan Keluhan Umum memiliki tombol *"Lihat ulasan sumber"* yang langsung mengaktifkan filter aspek terkait, serta tombol *"Membantu"* pada tiap ulasan.
   - Pada **`PRD-Skill2`**, tiga kartu ringkasan (`Kelebihan`, `Kekurangan`, `Keluhan Umum`) dibuat murni statis sesuai `UX-SPEC.md` dan `AC-009`. Dari hasil tinjauan awal UI, tampilan kartu ber-border tersebut berpotensi membuat sebagian pengguna mengira kartunya dapat diklik untuk menyaring ulasan.
2. **Penamaan Label Teknis pada UI Pengguna:**
   - Pada **`PRD-Skill2`**, tombol reset saat filter aktif bertuliskan **`Reset Filter (AC-013)`**. Pencantuman kode spesifikasi `(AC-013)` memudahkan verifikasi penguji/developer terhadap Acceptance Criteria, tetapi kurang ramah bagi pengguna awam dibanding label sederhana di `PRD-Only2`.
3. **Kejelasan Cakupan Aspek `Kualitas` & Indikator Klik Thumbnail:**
   - `PRD-Only2` memakai label yang lebih deskriptif (`Kualitas Suara & Fisik`), sedangkan `PRD-Skill2` memakai label singkat `Kualitas` sesuai `AGENTS.md` (yang dapat memicu keraguan jika pengguna membandingkannya dengan `Kesesuaian dengan Deskripsi`).
   - Thumbnail foto ulasan berukuran `w-20 h-20` pada `PRD-Skill2` hanya menampilkan ikon zoom saat kursor diarahkan (*hover*), sehingga pada perangkat sentuh/mobile keterklikannya kurang menonjol dibanding jika diberi label atau ikon permanen.
4. **Elemen Header/Footer Produk yang Masih Statis:**
   - Baik pada `PRD-Only2` maupun `PRD-Skill2`, fokus fungsional dibatasi pada alur **Ulasan Relevan**; kolom pencarian (`readOnly`) dan tombol `+ Keranjang` / `Beli Langsung` bersifat pelengkap visual PDP dan belum memiliki interaksi lanjutan.

---

## 3. Kesimpulan Perbandingan
Secara keseluruhan, pendekatan **PRD Only (`PRD-Only2`)** cukup cepat untuk menghasilkan prototipe eksploratif yang kaya elemen visual, namun masih mengandalkan asumsi ad-hoc (tombol simulasi filter kosong, warna belum terstandardisasi, dan belum menangani *error fallback* atau aksesibilitas keyboard).

Sebaliknya, pendekatan **PRD + UX Skill (`PRD-Skill2`)** menghasilkan prototipe yang jauh lebih **terstruktur, konsisten secara visual, dapat diverifikasi (*traceable*) terhadap 26 Acceptance Criteria, serta siap menangani kondisi batas (`Empty State` alami dan `FallbackImage`/`Error State`)**. Catatan minor seperti label teknis `(AC-013)` dan penanda klik pada thumbnail foto menjadi bahan evaluasi langsung pada tahap **Usability Testing & Wawancara Pengguna (Worksheet 13)**.
