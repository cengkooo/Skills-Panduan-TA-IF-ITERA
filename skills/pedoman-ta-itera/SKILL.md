---
name: pedoman-ta-itera
description: Pedoman dan aturan resmi penyelenggaraan Tugas Akhir Program Studi Teknik Informatika Institut Teknologi Sumatera (ITERA) Tahun Akademik Genap 2025/2026. Gunakan sebagai acuan wajib saat menyusun proposal, persiapan Seminar Proposal (Sempro), Sidang Akhir, batasan etika penggunaan AI, Turnitin, format penulisan UNESCO, rubrik penilaian, dan code walkthrough.
---

# 🎓 Pedoman Tugas Akhir Teknik Informatika ITERA (2025/2026)

Pedoman ini mengkodifikasi seluruh aturan, batasan etika, tata cara administratif, dan spesifikasi teknis penulisan Tugas Akhir (TA) di Program Studi Teknik Informatika, Fakultas Teknologi Industri, Institut Teknologi Sumatera (ITERA).

---

## 🚫 1. Aturan Etika & Kebijakan Penggunaan AI (BAB 2 & BAB 4)

ITERA mengadopsi prinsip AI sebagai **alat bantu augmentasi**, bukan pengganti proses berpikir kritis mahasiswa.

### 1.1 Batasan Penggunaan AI (Framework 5 Level)
* **Tingkat yang Direkomendasikan:**
  * **Tingkat 2 (AI untuk Pencarian Ide):** Brainstorming kerangka, pencarian literatur awal, eksplorasi ide.
  * **Tingkat 3 (AI dalam Alur Kerja):** *Debugging*, *code completion*, *refactoring*, generasi *boilerplate* kode, perbaikan tata bahasa/bahasa Inggris, parafrasa teks.
* **Tingkat yang DILARANG KERAS:**
  * **Tingkat 4 (AI Mengerjakan Penuh):** Mahasiswa hanya meminta AI menghasilkan seluruh bab atau modul kode program tanpa pemahaman dan keterlibatan intelektual mendalam.

### 1.2 Hal yang Diizinkan vs Dilarang

| Aspek | Diizinkan (✓) | DILARANG KERAS (✗) |
| :--- | :--- | :--- |
| **Penulisan Narasi** | Perbaikan tata bahasa, parafrasa, penerjemahan, brainstorming outline. | Menghasilkan narasi bab secara utuh, fabrikasi kutipan/referensi fiktif (*AI hallucination*). |
| **Koding & Software** | *Debugging*, *code completion*, *refactoring*, modul *boilerplate* umum. | Menghasilkan seluruh sistem/arsitektur tanpa pemahaman mahasiswa (*code walkthrough* gagal). |
| **Eksperimen & Data** | Eksplorasi awal, visualisasi data, pengecekan formula statistik. | Fabrikasi dataset, manipulasi metrik hasil eksperimen. |
| **Tinjauan Pustaka** | Pencarian paper awal, ringkasan awal paper (wajib verifikasi sumber asli). | Menghasilkan tinjauan pustaka tanpa membaca paper asli. |

### 1.3 Kewajiban Terkait AI
1. **Halaman Pernyataan Penggunaan AI (Lampiran 2):** **WAJIB** ada di front matter naskah setelah halaman orisinalitas. Cantumkan nama tool, versi, bagian yang dibantu, dan langkah verifikasi.
2. **Log Sesi AI:** Ekspor PDF / riwayat chat sesi AI yang relevan harus disimpan di repositori digital (sebagai arsip jika penguji meminta pembuktian).
3. **Riwayat Versioning (Git):** Laporan dan kode wajib dikerjakan bertahap dengan commit berkala (minimal commit mingguan, komit pesan informatif). Commit massal menjelang tenggat **tidak diakui**.
4. **Code Walkthrough:** Penguji berhak menguji pemahaman baris-demi-baris kode saat sidang akhir. Mahasiswa harus mampu menjawab skenario "what-if" perubahan parameter.

---

## 📋 2. Ketentuan Seminar Proposal (Sempro - TA 1)

### 2.1 Persyaratan Akademik TA 1
* Telah menyelesaikan **minimal 100 SKS**.
* Telah lulus semua MK wajib prasyarat TA.
* IPK minimal **2,00**, **tidak ada nilai E**, dan nilai D **$\le 10\%$** total SKS.
* Terdaftar dalam KRS semester berjalan.

### 2.2 Checklist Berkas Pendaftaran Sempro
1. Naskah Proposal Lengkap (**Bab I, II, dan III**) yang disetujui Dosen Pembimbing.
2. Surat Persetujuan Seminar dari Dosen Pembimbing (via TASYS / tanda tangan form).
3. **Minimal menghadiri 2 seminar proposal mahasiswa lain** (bukti presensi TASYS / tanda tangan).
4. **Form Kendali Bimbingan terisi minimal 4 pertemuan** (via TASYS / kartu kendali bimbingan).

### 2.3 Pelaksanaan & Format Waktu Sempro
* Sifat: **TERBUKA** (bisa dihadiri mahasiswa lain).
* Komposisi: 2 Dosen Penguji + 1 Dosen Pembimbing (ditunjuk Koordinator TA). Mahasiswa wajib mengingatkan jadwal ke penguji H-3, H-2/H-1.
* **Alokasi Waktu (Total 60 Menit):**
  * Pembukaan: 5 menit
  * **Presentasi Mahasiswa: 10 menit** (fokus: Latar belakang, Rumusan masalah, Gap riset, dan Metodologi)
  * **Tanya Jawab: 30 menit**
  * Deliberasi Penguji & Pembimbing: 10 menit
  * Pengumuman Hasil: 5 menit
* **Bobot Penilaian TA 1:** Kualitas Proposal (**40%**), Presentasi & Jawaban (**30%**), Proses Bimbingan (**30%**).
* **Standar Kelulusan:** Nilai minimal Grade **"B"** ($\ge 65$).
* **Masa Berlaku Sempro:** **3 semester aktif** sejak tanggal pelaksanaan Sempro.

---

## 🎓 3. Ketentuan Sidang Akhir (TA 2)

### 3.1 Persyaratan Pendaftaran Sidang
* Telah lulus TA 1 (Sempro) dan lulus seluruh MK lain (minimal 140 SKS di luar TA 2).
* Form Kendali Bimbingan terisi lengkap (intensif bimbingan).
* **Uji Plagiarisme (Turnitin / iThenticate):**
  * **Similarity Index Maksimum: $\le 25\%$** (setelah exclude daftar pustaka).
  * **Kutipan Langsung (Quotes): $\le 10\%$** dari total naskah.
* Halaman Pernyataan Penggunaan AI terisi lengkap.

### 3.2 Pelaksanaan & Format Waktu Sidang Akhir
* Sifat: **TERTUTUP**.
* **Alokasi Waktu (Total 85 Menit):**
  * Pembukaan: 5 menit
  * Presentasi + Demo: 15 menit
  * **Tanya Jawab & Code Walkthrough: 50 menit**
  * Deliberasi: 10 menit
  * Pengumuman Hasil: 5 menit
* **Bobot Penilaian TA 2 (Penelitian Konvensional):**
  * Kualitas Laporan / Output: **30%**
  * Presentasi & Pertahanan: **20%**
  * **Code Walkthrough:** **10%** (Pemahaman arsitektur, demo kode, respons "what-if", justifikasi keputusan teknis)
  * Proses Bimbingan: **20%**
  * Orisinalitas & Kontribusi: **20%**

### 3.3 Batas Waktu Revisi Pasca-Sidang

| Klasifikasi Hasil | Kriteria Revisi | Batas Waktu Maksimal | Konsekuensi Keterlambatan |
| :--- | :--- | :--- | :--- |
| **Lulus** | Sempurna, tanpa revisi | Langsung input nilai final | — |
| **Revisi Minor** | Tata tulis, format, perbaikan referensi, tidak ubah Bab IV | **14 hari kerja** | Dinyatakan Belum Lulus (ulang sidang) |
| **Revisi Sedang** | Tambah analisis terbatas, perbaikan metodologi ringan | **30 hari kalender** | Nilai ditahan sampai ACC; lewat batas $\rightarrow$ ulang sidang |
| **Revisi Mayor** | Pengulangan eksperimen, perombakan Bab IV substansial | **60 hari kalender** (izin Koordinator TA) | Nilai ditahan sampai ACC; lewat batas $\rightarrow$ ulang sidang |
| **Belum Lulus** | Standar tidak terpenuhi | — | Nilai Grade E, wajib ulang sidang |

---

## 📏 4. Format Penulisan & Tipografi UNESCO (BAB 8)

### 4.1 Ukuran Kertas & Margin (Tabel 8.2)
* **Standar Buku:** **UNESCO Format (Lebar 15,5 cm $\times$ Tinggi 23 cm)**.
* **Kertas:** Putih, tebal 75 gsm.
* **Margin Halaman:**
  * Atas: **2,0 cm**
  * Bawah: **2,0 cm**
  * Luar (*Outer*): **2,0 cm**
  * Dalam / Sisi Jilid (*Inner / Gutter*): **2,5 cm**
* **Pencetakan:** Versi final **wajib dicetak bolak-balik** (*double-sided / mirror margins*). Draf seminar proposal dan sidang akhir **boleh dicetak satu sisi (*single-sided*)** (Tabel 8.2).

### 4.2 Aturan Penomoran Halaman (Tabel 8.4 - Changelog 1.2.0)
* **Bagian Awal (*Front Matter*):** Angka Romawi kecil (`i, ii, iii, iv, …`) di **tengah bawah halaman (*center-footer*)**.
* **Halaman Sampul (*Cover*):** Tidak diberi nomor fisik (namun tetap dihitung sebagai halaman i).
* **Bagian Isi & Akhir (*Main & Back Matter*):** Angka Arab (`1, 2, 3, …`) di **pojok atas sisi luar**: **kanan atas pada halaman ganjil**, **kiri atas pada halaman genap** (menyesuaikan cetak bolak-balik).
* **Halaman Awal Bab (*Chapter Head*):** Angka Arab di **tengah bawah halaman (*center-footer*)** (tidak di pojok atas).

### 4.3 Tipografi & Teks (Tabel 8.3 & Changelog 1.1.1)
* **Jenis Huruf:** **Times New Roman**
* **Ukuran Font:**
  * Judul Bab: **14 pt**, **BOLD**, UPPERCASE, Tengah (*Center*).
  * Sub-bab: **11 pt**, **BOLD**, Title Case, Rata Kiri.
  * Isi Paragraf: **11 pt**, Spasi **1,5**, Rata Kiri-Kanan (*Justify*).
  * Indentasi Paragraf Baru: **1 cm** (atau 1 tab konsisten).
  * Spasi Khusus: 1,0 spasi untuk abstrak, kutipan langsung $>4$ baris, isi tabel, dan daftar pustaka.

### 4.4 Penyajian Elemen Naskah
* **Tabel:** Judul dan nomor di **ATAS** tabel (contoh: `Tabel 3.1 Judul Tabel`), *Center*, *Title Case*. Sumber di bawah tabel (10 pt, *italic*).
* **Gambar:** Judul dan nomor di **BAWAH** gambar (contoh: `Gambar 2.1 Diagram Alur Sistem`), *Center*, *Title Case*. Resolusi minimal 300 dpi.
* **Persamaan Matematis:** Wajib menggunakan LaTeX equation atau Equation Editor. Diberi nomor di **sisi kanan** dengan tanda kurung per bab (contoh: `(3.1)`). Wajib dirujuk di teks narasi.
* **Potongan Kode:** Font monospace (Consolas / Courier New), ukuran 10-11 pt, nomor di atas (contoh: `Kode Program 4.1: Implementasi Pra-pemrosesan Data`). Kode panjang masuk Lampiran.

### 4.5 Sitasi & Daftar Pustaka
* **Gaya Sitasi:** **IEEE Style** (menggunakan nomor referensi `[1]`, `[2]`).
* **Jumlah Referensi Minimum:** **Minimal 15 sumber pustaka primer**.
* **Kebaruan Referensi:** **Minimal 70% referensi berasal dari 3 tahun terakhir** sejak pengajuan TA.
* **Alat Manajemen:** Sangat disarankan menggunakan Zotero / Better BibTeX.

---

## 👥 5. Laporan TA sebagai Luaran Individu & Ketersediaan Template (Subbab 5.1.3 & 8.8)

### 5.1 Kewajiban Laporan Individu (Subbab 5.1.3)
* Seluruh bentuk TA (Bentuk 1 s.d. 6, termasuk Capstone Design kelompok) adalah **Laporan TA individu** yang diserahkan setiap mahasiswa ke institusi. Ketentuan "laporan satu dokumen bersama" telah dihapus.
* Setiap anggota tim menyusun laporan sendiri dengan **judul berbeda** yang membahas bagian proyek/produk yang menjadi tanggung jawabnya.
* **Judul laporan individu wajib sudah ditetapkan saat seminar proposal** dan dicantumkan dalam Surat Pembagian Kerja Tim (Lampiran 6).
* **Irisan Isi yang Diperbolehkan:** Hanya pada konteks proyek (latar belakang mitra, gambaran umum arsitektur sistem, tinjauan pustaka umum). Metodologi, implementasi, hasil, pembahasan, dan kesimpulan wajib berbeda.
* **Uji Kemiripan (Turnitin):** Dihitung per laporan individu; kesamaan konteks proyek bersama dengan rekan satu tim dapat dikecualikan atas verifikasi pembimbing.

### 5.2 Ketersediaan Template Resmi (Subbab 8.8)
* Prodi menyediakan template laporan Microsoft Word (**.docx**) dan presentasi PowerPoint (**.pptx**) untuk keenam bentuk TA di halaman Formulir situs pedoman resmi.
* Template laporan memuat petunjuk pengisian, peta kewajiban per tahap (Sempro dan Sidang Akhir), serta konfigurasi margin UNESCO dan nomor halaman yang sudah terpasang.
* Template LaTeX (**.tex**) resmi juga disediakan untuk mahasiswa yang menggunakan LaTeX.

---

## 🌐 6. Kewajiban Open Data (BAB 5.9)

* Seluruh data penelitian, *dataset*, kode sumber, dan artefak digital **wajib dipublikasikan secara terbuka** melalui repositori publik (GitHub, Zenodo, Figshare, atau Repositori ITERA).
* Batas waktu publikasi data: **paling lambat 30 hari** setelah lulus sidang akhir.

---

## 📚 7. Dokumen Referensi Lengkap (*Progressive Disclosure*)

Untuk detail aturan per bab, tabel teknis, dan checklist administrasi, buka berkas di bawah ini hanya saat relevan dengan kebutuhan:

| Berkas | Kapan Membuka Berkas Ini |
| :--- | :--- |
| [Kebijakan AI & Integritas](references/01-kebijakan-ai-dan-integritas.md) | Saat memeriksa batasan Level AI (Tingkat 2 & 3), log sesi AI, riwayat Git, dan standar Turnitin. |
| [Alur & Syarat Sempro](references/02-alur-dan-syarat-sempro.md) | Saat mempersiapkan pendaftaran, alokasi waktu 60 menit, dan rubrik penilaian TA 1. |
| [Sidang Akhir & Revisi](references/03-sidang-akhir-dan-revisi.md) | Saat mempersiapkan sidang TA 2, demo *code walkthrough*, dan mengecek batas waktu revisi. |
| [Format Penulisan UNESCO](references/04-format-penulisan-unesco.md) | Saat mengonfigurasi layout kertas UNESCO, margin, tipografi, dan penomoran halaman Tabel 8.4. |
| [Cheat Sheet Format UNESCO](references/04b-cheatsheet-format-unesco.md) | Saat membutuhkan ringkasan visual margin, font, dan aturan tabel/gambar/persamaan dengan cepat. |
| [Luaran Individu & Template](references/05-luaran-individu-dan-template.md) | Saat menyusun TA kelompok/Capstone (Subbab 5.1.3) atau merujuk ketersediaan template resmi (Subbab 8.8). |
| [Kebijakan Open Data](references/06-kebijakan-open-data.md) | Saat menyiapkan repositori riset publik, lisensi, dan penanganan data mitra (Lampiran 5). |
| [Format Isi Naskah TA](references/07-format-isi-naskah-ta.md) | Saat menyusun struktur Bab I sampai Bab V sesuai standar penguji (Bab 7). |
| [Checklist Dokumen Wajib](references/08-checklist-dokumen-wajib.md) | Saat memverifikasi kelengkapan berkas Sempro, Sidang Akhir, dan yudisium. |
| [Pedoman TA ITERA Lengkap](references/09-pedoman-ta-itera-lengkap.md) | Saat membutuhkan naskah rujukan penuh Bab 1 sampai Bab 8 beserta seluruh lampiran resmi. |
