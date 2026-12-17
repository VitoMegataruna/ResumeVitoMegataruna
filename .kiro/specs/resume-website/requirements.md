# Requirements Document

## Introduction

Proyek ini bertujuan membangun sebuah website portofolio/resume satu halaman (single-page) untuk Vito Megataruna, seorang profesional teknologi informasi. Website ini sepenuhnya berbasis front-end (HTML, CSS, JavaScript dengan Tailwind CSS via CDN) agar dapat dipublikasikan secara gratis melalui GitHub Pages. Seluruh konten disajikan dalam Bahasa Indonesia sesuai isi resume asli, dengan desain yang responsif di semua ukuran layar.

## Glossary

- **SPA (Single-Page Application)**: Website yang seluruh kontennya dimuat dalam satu file HTML tanpa perpindahan halaman.
- **Hero Section**: Bagian pembuka halaman yang menampilkan nama, tagline, dan kontak utama.
- **Navbar**: Navigasi tetap di bagian atas halaman untuk melompat ke tiap seksi.
- **Section**: Setiap blok konten tematik pada halaman (Profil, Pengalaman, Proyek, Pendidikan, Aktivitas).
- **Smooth Scroll**: Efek gulir halus saat pengguna mengklik tautan navigasi.
- **Tailwind CSS**: Framework CSS utility-first yang digunakan via CDN tanpa proses build.
- **Responsif**: Tampilan yang menyesuaikan diri terhadap lebar layar mobile, tablet, dan desktop.
- **GitHub Pages**: Layanan hosting gratis dari GitHub untuk file statis.
- **Card**: Komponen UI berbentuk kotak berisi informasi ringkas satu item (pengalaman, proyek, dsb.).
- **Tag/Badge**: Label kecil yang menampilkan nama teknologi atau keahlian.

## Requirements

### Requirement 1: Struktur Halaman dan Navigasi

**User Story:** Sebagai pengunjung, saya ingin dapat menavigasi seluruh konten resume dengan cepat tanpa memuat ulang halaman, sehingga pengalaman membaca menjadi lancar.

#### Acceptance Criteria

1.1 THE website SHALL menyediakan navbar tetap (sticky) di bagian atas halaman yang berisi tautan ke setiap section: Profil, Pengalaman, Proyek, Pendidikan, dan Aktivitas.

1.2 WHEN pengguna mengklik tautan navigasi, THE website SHALL menggulir halaman secara smooth scroll ke section yang dituju.

1.3 THE website SHALL menampilkan seluruh konten dalam satu file HTML tunggal tanpa memerlukan perpindahan halaman atau proses build.

1.4 WHILE pengguna menggulir halaman, THE website SHALL menyorot tautan navigasi yang sesuai dengan section yang sedang terlihat di layar (active state).

1.5 WHERE layar berukuran mobile (lebar < 768px), THE website SHALL menampilkan navbar dengan menu hamburger yang dapat dibuka dan ditutup.

---

### Requirement 2: Hero Section dan Informasi Kontak

**User Story:** Sebagai pengunjung, saya ingin melihat identitas dan cara menghubungi Vito secara langsung di bagian paling atas halaman.

#### Acceptance Criteria

2.1 THE website SHALL menampilkan nama lengkap "Vito Megataruna" sebagai judul utama pada hero section.

2.2 THE website SHALL menampilkan tagline ringkasan profil yang mencerminkan keahlian utama Vito di bawah nama.

2.3 THE website SHALL menampilkan ikon dan tautan yang dapat diklik untuk: nomor telepon (+62-856-4798-7710), email (sivito1407@gmail.com), GitHub (VitoMegataruna), LinkedIn (Vito Megataruna), dan Personal Website (Vito-Portofilio).

2.4 THE website SHALL menampilkan tombol atau tautan unduh/lihat resume PDF pada hero section.

2.5 WHERE layar berukuran mobile, THE website SHALL menyusun elemen hero section secara vertikal dan terpusat.

---

### Requirement 3: Seksi Ringkasan Profil dan Keahlian

**User Story:** Sebagai pengunjung, saya ingin memahami latar belakang dan keahlian teknis Vito secara ringkas.

#### Acceptance Criteria

3.1 THE website SHALL menampilkan paragraf ringkasan profil yang mendeskripsikan latar belakang profesional Vito secara keseluruhan.

3.2 THE website SHALL menampilkan daftar keahlian utama sebagai tag/badge yang dapat dibaca dengan mudah, mencakup: Front-End Development, IT Project Management, Database Management, Pengembangan Media Pembelajaran Interaktif, Video Editing, dan Script Writing.

3.3 THE website SHALL menampilkan daftar tools yang dikuasai sebagai tag/badge terpisah, mencakup: NextJS, Laravel, React, Tailwind CSS, MySQL, Git, Scratch, Aplikasi Office, dan CapCut.

3.4 WHERE layar berukuran mobile, THE website SHALL menampilkan tag/badge dalam susunan yang dapat membungkus (wrap) secara otomatis tanpa overflow horizontal.

---

### Requirement 4: Seksi Pengalaman Profesional

**User Story:** Sebagai pengunjung, saya ingin melihat riwayat pekerjaan Vito secara terstruktur dan mudah dipahami.

#### Acceptance Criteria

4.1 THE website SHALL menampilkan setiap entri pengalaman profesional sebagai card yang memuat: jabatan, nama perusahaan/organisasi, periode waktu, deskripsi singkat, dan daftar poin pencapaian.

4.2 THE website SHALL menampilkan tiga entri pengalaman berikut secara berurutan dari yang terbaru: Pengembang Media Pembelajaran Interaktif (Sep 2026–Nov 2026), IT Project Manager di AdainAcara (Jul 2025–Jun 2026), dan IT Support Magang di PT. Ethos Kreatif Indonesia (Jul 2023–Agu 2023).

4.3 THE website SHALL menampilkan periode waktu setiap pengalaman secara jelas dan konsisten.

4.4 WHERE layar berukuran desktop (lebar ≥ 1024px), THE website SHALL menampilkan card pengalaman dalam layout single-column yang terfokus dengan garis waktu (timeline) visual di sisi kiri.

---

### Requirement 5: Seksi Proyek

**User Story:** Sebagai pengunjung, saya ingin melihat portofolio proyek Vito beserta detail teknologi yang digunakan.

#### Acceptance Criteria

5.1 THE website SHALL menampilkan setiap proyek sebagai card yang memuat: nama proyek, deskripsi singkat, periode waktu, daftar poin fitur utama, dan tag teknologi yang digunakan.

5.2 THE website SHALL menampilkan empat proyek berikut: My Peak of The Week (Agu 2026–Sekarang), Arpa – Sistem Informasi Data UMKM dan BUM Desa (Jan 2024–Jun 2025), Pinta – Sistem Informasi Request Akun Whitelist (Jul 2023–Des 2023).

5.3 THE website SHALL menampilkan tag teknologi pada setiap card proyek (misalnya: Laravel, Tailwind, MySQL, Twilio API) dengan visual badge yang berbeda warna dari badge keahlian.

5.4 WHERE layar berukuran tablet (768px ≤ lebar < 1024px) atau desktop, THE website SHALL menampilkan card proyek dalam grid dua kolom atau lebih.

---

### Requirement 6: Seksi Pendidikan

**User Story:** Sebagai pengunjung, saya ingin mengetahui latar belakang pendidikan formal Vito.

#### Acceptance Criteria

6.1 THE website SHALL menampilkan entri pendidikan yang memuat: nama institusi (Universitas Jenderal Soedirman), jenjang dan program studi (S-1 Informatika), IPK (3,72), dan tahun lulus (Juni 2025).

6.2 THE website SHALL menampilkan informasi pendidikan dalam card atau blok yang konsisten secara visual dengan seksi lain.

---

### Requirement 7: Seksi Aktivitas dan Minat

**User Story:** Sebagai pengunjung, saya ingin mengetahui aktivitas dan minat Vito di luar pekerjaan formal.

#### Acceptance Criteria

7.1 THE website SHALL menampilkan dua entri aktivitas berikut: Pekan Paralimpiade Provinsi Jawa Tengah V Tahun 2026 (November 2026, Para Angkat Berat) dan BolakBalik – Personal Blog (2023–Sekarang, Blogger).

7.2 THE website SHALL menampilkan poin-poin deskripsi untuk setiap entri aktivitas sebagaimana tercantum dalam resume.

7.3 WHERE layar berukuran tablet atau desktop, THE website SHALL menampilkan entri aktivitas secara berdampingan dalam grid dua kolom.

---

### Requirement 8: Desain Visual dan Responsivitas

**User Story:** Sebagai pengunjung, saya ingin mendapatkan pengalaman visual yang profesional dan nyaman di semua perangkat.

#### Acceptance Criteria

8.1 THE website SHALL menggunakan Tailwind CSS yang dimuat via CDN sehingga tidak memerlukan proses build atau dependensi Node.js.

8.2 THE website SHALL menerapkan skema warna yang konsisten dan profesional di seluruh halaman, dengan kontras teks yang memadai untuk keterbacaan.

8.3 THE website SHALL bersifat responsif dan dapat tampil dengan baik pada lebar layar minimal 320px hingga 1440px ke atas.

8.4 THE website SHALL menggunakan font yang dapat dibaca dengan baik untuk konten panjang maupun judul.

8.5 WHEN halaman pertama kali dimuat, THE website SHALL menampilkan seluruh konten tanpa perlu memuat file eksternal selain CDN Tailwind dan font (tidak ada backend, database, atau server-side rendering).

8.6 THE website SHALL dapat dipublikasikan langsung ke GitHub Pages hanya dengan satu file `index.html` (dan opsional file JS/CSS terpisah).

---

### Requirement 9: Footer

**User Story:** Sebagai pengunjung, saya ingin melihat informasi penutup dan kredit di bagian bawah halaman.

#### Acceptance Criteria

9.1 THE website SHALL menampilkan footer di bagian paling bawah halaman yang memuat nama pemilik dan tahun pembuatan.

9.2 THE website SHALL menampilkan tautan media sosial dan kontak ulang pada footer (GitHub, LinkedIn, Email, TikTok).
