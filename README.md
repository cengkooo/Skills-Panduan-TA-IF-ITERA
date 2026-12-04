# Skill panduan Tugas Akhir IF ITERA

Repositori ini berisi agent skill `pedoman-ta-itera` yang merangkum ketentuan resmi penyelenggaraan Tugas Akhir Program Studi Teknik Informatika, Fakultas Teknologi Industri, Institut Teknologi Sumatera (ITERA) Tahun Akademik Genap 2025/2026 (selaras dengan Changelog 1.2.0).

Skill ini membantu asisten AI (Antigravity, Claude Code, Codex, Cursor, dan agent lain yang mendukung standar `SKILL.md`) memeriksa kepatuhan naskah, format penulisan UNESCO, batas penggunaan AI, syarat Seminar Proposal, persiapan Sidang Akhir, serta kewajiban open data.

## Cakupan materi

- **Kebijakan AI dan integritas akademik:** batasan Framework 5 Level (Tingkat 2 dan 3), kewajiban Halaman Pernyataan Penggunaan AI (Lampiran 2), log sesi AI, riwayat commit Git, serta standar Turnitin ($\le 25\%$ similarity index, $\le 10\%$ kutipan langsung).
- **Ketentuan Sempro (TA 1):** syarat SKS/IPK, berkas pendaftaran, alokasi waktu 60 menit (presentasi 10 menit, tanya jawab 30 menit), dan bobot penilaian.
- **Ketentuan Sidang Akhir (TA 2):** syarat pendaftaran, alokasi waktu 85 menit, bobot penilaian termasuk *code walkthrough* (10%), dan tenggat revisi (minor 14 hari kerja, sedang 30 hari kalender, mayor 60 hari kalender).
- **Format penulisan UNESCO:** ukuran kertas $15,5\text{ cm} \times 23\text{ cm}$, margin (atas/bawah/luar 2,0 cm; dalam 2,5 cm), aturan cetak bolak-balik versi final (Tabel 8.2), penomoran halaman Tabel 8.4, tipografi Times New Roman 11 pt, serta standar sitasi IEEE.
- **Luaran individu dan template:** aturan laporan individu per mahasiswa untuk seluruh 6 bentuk TA (Subbab 5.1.3) dan informasi ketersediaan template resmi Word, PowerPoint, dan LaTeX (Subbab 8.8).
- **Kewajiban open data:** publikasi dataset, kode sumber, dan artefak penelitian paling lambat 30 hari setelah lulus sidang akhir (Subbab 5.9).

## Cara pemasangan

### Melalui CLI `skills`

Jalankan perintah berikut di terminal pada direktori proyek Anda:

```bash
npx skills add cengkooo/Skills-Panduan-TA-IF-ITERA
```

Untuk memasang secara global agar aktif di semua proyek, tambahkan flag `-g`:

```bash
npx skills add cengkooo/Skills-Panduan-TA-IF-ITERA -g
```

### Pemasangan manual

Salin folder [`skills/pedoman-ta-itera`](skills/pedoman-ta-itera) ke salah satu lokasi berikut:

- **Per proyek:** `.agents/skills/pedoman-ta-itera/` di root repositori Tugas Akhir Anda.
- **Global:** `~/.agents/skills/pedoman-ta-itera/` (atau `%USERPROFILE%\.agents\skills\pedoman-ta-itera\` di Windows).

## Struktur repositori

```text
Skills-Panduan-TA-IF-ITERA/
├── .gitignore
├── LICENSE
├── README.md
└── skills/
    └── pedoman-ta-itera/
        ├── SKILL.md
        └── references/
            ├── 01-kebijakan-ai-dan-integritas.md
            ├── 02-alur-dan-syarat-sempro.md
            ├── 03-sidang-akhir-dan-revisi.md
            ├── 04-format-penulisan-unesco.md
            ├── 04b-cheatsheet-format-unesco.md
            ├── 05-luaran-individu-dan-template.md
            ├── 06-kebijakan-open-data.md
            ├── 07-format-isi-naskah-ta.md
            ├── 08-checklist-dokumen-wajib.md
            └── 09-pedoman-ta-itera-lengkap.md
```

`SKILL.md` memuat ringkasan inti aturan agar konteks awal tetap ringan, sedangkan berkas di `references/` dibaca agent secara selektif saat membutuhkan detail per bab atau lampiran resmi.

## Rujukan resmi

Seluruh isi skill merujuk pada dokumen resmi Program Studi Teknik Informatika ITERA:

- [Pedoman Penyelenggaraan Tugas Akhir IF ITERA](https://informatika-itera.github.io/panduan-ta/pedoman.html)

Apabila terdapat pembaruan atau perbedaan ketentuan pada situs resmi Prodi, dokumen resmi Prodi menjadi acuan utama.
