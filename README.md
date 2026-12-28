# PORTAL TKA MI MUHAMMADIYAH BASIN

Portal resmi pengumuman hasil **Tes Kemampuan Akademik (TKA)** untuk **Madrasah Ibtidaiyah Muhammadiyah Basin (Terakreditasi A)** yang siap di-hosting gratis menggunakan **GitHub Pages**.

## Fitur Utama

- **Tampilan Gradasi Ungu–Biru & Logo Resmi** MI Muhammadiyah Basin (tertanam langsung di dalam HTML sehingga tidak mudah rusak).
- **Akun Siswa**:
  - Login menggunakan **NIS** dan **Nama Lengkap Siswa**.
  - Menampilkan identitas siswa (**Nama Siswa**, **NIS**, **Kelas**), rincian **Hasil Nilai TKA** per mata pelajaran beserta rata-rata & predikat, serta kartu **Ucapan Selamat & Motivasi dari Guru**.
  - Mendukung tombol **Cetak / Simpan PDF** dengan format laporan resmi siap cetak.
- **Akun Guru**:
  - Login menggunakan **Username** dan **Password** (default: `guru` / `mimbasin2026` — segera ubah di tab *Mapel & Pengaturan*).
  - Tambah, edit, hapus, cari, filter kelas, dan pratinjau kartu hasil siswa.
  - Atur mata pelajaran TKA yang diujikan secara dinamis (default: *Bahasa Indonesia* & *Matematika*, dapat ditambah *IPAS*, *Bahasa Inggris*, *PAI / ISMUBA*, dll.).
  - **Ekspor Template Excel (.xlsx)** otomatis mengikuti mata pelajaran yang aktif + **Impor Data Excel (.xlsx / .xls / .csv)** dengan pratinjau sebelum simpan + **Ekspor Rekap Nilai (.xlsx)**.
  - **Sinkronisasi GitHub**: Kirim pembaruan `data-tka.json` langsung ke GitHub dari Panel Guru (menggunakan Fine-Grained Personal Access Token) atau unduh `data-tka.json` untuk diunggah secara manual.

## Struktur File

```text
portal-tka-mim-basin/
├── index.html               # Kode utama Portal TKA (HTML + CSS + JS + Logo tertanam)
├── data-tka.json            # Data nilai TKA yang dibaca otomatis oleh portal
├── assets/
│   └── logo-mim-basin.png   # Logo MI Muhammadiyah Basin (transparan resolusi tinggi)
├── .nojekyll                # Menjaga GitHub Pages menyajikan file statis langsung
└── README.md                # Panduan penggunaan & publikasi GitHub Pages
```

## Cara Menghubungkan ke GitHub & Mengaktifkan GitHub Pages

1. Repositori GitHub: **`leeriza09-can/potral-tka-mim-basin`**.
2. Pastikan seluruh isi folder ini (`index.html`, `data-tka.json`, `.nojekyll`, `assets/`, dan `README.md`) berada di branch `main`.
3. Buka tab **Settings → Pages** di repositori GitHub Anda:
   - Pada **Source**, pilih **Deploy from a branch**.
   - Pada **Branch**, pilih `main` dan folder `/ (root)`, lalu klik **Save**.
4. Tunggu ±1–2 menit hingga tautan portal aktif di:
   `https://leeriza09-can.github.io/potral-tka-mim-basin/`

## Cara Guru Memperbarui Nilai Siswa di GitHub

- **Cara 1 — Sinkronisasi Langsung dari Panel Guru (1 Klik):**
  1. Buat GitHub *Fine-Grained Personal Access Token* dengan akses hanya pada repositori `potral-tka-mim-basin` dan izin **Contents: Read and write**.
  2. Masuk ke **Akun Guru → Hubungkan GitHub** (Username `leeriza09-can`, Repository `potral-tka-mim-basin`, dan Branch `main` sudah terisi otomatis), lalu masukkan Token tersebut.
  3. Setiap selesai input atau impor Excel, klik **Kirim Data ke GitHub**.
- **Cara 2 — Unggah Manual Tanpa Token:**
  1. Di **Akun Guru → Hubungkan GitHub**, klik **Unduh data-tka.json**.
  2. Unggah file `data-tka.json` tersebut ke repositori GitHub Anda (timpa file lama).
