# Implementation Plan

## Overview

Implementasi website resume satu halaman untuk Vito Megataruna menggunakan HTML5, Tailwind CSS via CDN, dan vanilla JavaScript. Semua pekerjaan dilakukan pada satu file `index.html`. Tidak ada proses build atau dependensi npm.

## Tasks

- [x] 1. Setup fondasi HTML dan CDN
  - [x] 1.1 Ganti isi `index.html` dengan struktur HTML5 dasar: `<!DOCTYPE html>`, `<html lang="id">`, `<head>`, `<body>`, dan `<title>` "Vito Megataruna — Resume & Portofolio"
    _Requirements: 8.5, 8.6_
  - [x] 1.2 Tambahkan tag CDN Tailwind CSS (play CDN `<script src="https://cdn.tailwindcss.com">`) di `<head>`
    _Requirements: 8.1_
  - [x] 1.3 Tambahkan tag CDN Google Fonts Inter di `<head>`
    _Requirements: 8.4_
  - [x] 1.4 Tambahkan tag CDN Font Awesome di `<head>`
    _Requirements: 2.3, 9.2_
  - [x] 1.5 Tambahkan `<meta>` tags: charset, viewport, description, og:title
    _Requirements: 8.3_
  - [x] 1.6 Tambahkan inline `<style>` di `<head>` untuk `html { scroll-behavior: smooth; }`, default font Inter, dan class `.active-nav { color: rgb(129 140 248); border-bottom: 2px solid rgb(129 140 248); }`
    _Requirements: 1.2, 1.4_

- [x] 2. Navbar sticky dengan hamburger menu
  - [x] 2.1 Buat elemen `<nav>` sticky (`sticky top-0 z-50`) dengan background `bg-slate-900/95 backdrop-blur-sm` dan border bawah tipis
    _Requirements: 1.1_
  - [x] 2.2 Tambahkan nama "Vito Megataruna" sebagai brand di sisi kiri navbar dengan class `font-bold text-white`
    _Requirements: 1.1_
  - [x] 2.3 Buat daftar link navigasi desktop (`hidden md:flex gap-6`) dengan 5 tautan: `#profil`, `#pengalaman`, `#proyek`, `#pendidikan`, `#aktivitas` — tambahkan class `nav-link` pada setiap `<a>`
    _Requirements: 1.1, 1.4_
  - [x] 2.4 Buat tombol hamburger (`md:hidden`) dengan id `menu-btn` dan ikon Font Awesome `fa-bars`
    _Requirements: 1.5_
  - [x] 2.5 Buat elemen mobile menu (`id="mobile-menu"` class `hidden`) berisi link navigasi yang sama dalam susunan vertikal
    _Requirements: 1.5_

- [x] 3. Hero section
  - [x] 3.1 Buat `<section>` hero dengan background gradient `bg-gradient-to-br from-slate-900 via-slate-800 to-slate-900`, padding `py-24 md:py-32`, konten terpusat `flex flex-col items-center text-center`
    _Requirements: 2.1, 2.5_
  - [x] 3.2 Tambahkan nama "VITO MEGATARUNA" sebagai `<h1>` dengan class `text-4xl md:text-5xl lg:text-6xl font-bold text-white tracking-wide`
    _Requirements: 2.1_
  - [x] 3.3 Tambahkan tagline "Profesional TI · Front-End Developer · IT Project Manager" sebagai `<p class="text-slate-300 text-lg md:text-xl mt-3">`
    _Requirements: 2.2_
  - [x] 3.4 Buat deretan link kontak (`flex flex-wrap justify-center gap-4 mt-6`) berisi: telepon (`tel:+62856...`), email (`mailto:sivito1407@gmail.com`), GitHub, LinkedIn, Personal Website — masing-masing dengan ikon Font Awesome dan teks label
    _Requirements: 2.3_
  - [x] 3.5 Tambahkan tombol CTA "Lihat Resume PDF" dengan styling `bg-indigo-600 hover:bg-indigo-500 text-white px-6 py-2 rounded-full mt-6`; isi `href="#"` dengan komentar `<!-- TODO: ganti dengan URL PDF resume -->`
    _Requirements: 2.4_

- [x] 4. Seksi Profil & Keahlian
  - [x] 4.1 Buat `<section id="profil">` dengan background `bg-slate-950` dan heading "Profil" beraksen `text-indigo-400`
    _Requirements: 3.1_
  - [x] 4.2 Tambahkan paragraf ringkasan profil lengkap sesuai resume di dalam section profil
    _Requirements: 3.1_
  - [x] 4.3 Buat sub-blok "Keahlian" dengan 6 badge `rounded-full px-3 py-1 text-sm border` berwarna indigo (`bg-indigo-900/50 text-indigo-300 border-indigo-700`) dalam `flex flex-wrap gap-2`
    _Requirements: 3.2, 3.4_
  - [x] 4.4 Buat sub-blok "Tools" dengan 9 badge cyan (`bg-cyan-900/50 text-cyan-300 border-cyan-700`) dalam `flex flex-wrap gap-2`
    _Requirements: 3.3, 3.4_

- [x] 5. Seksi Pengalaman Profesional
  - [x] 5.1 Buat `<section id="pengalaman">` dengan background `bg-slate-900` dan heading "Pengalaman Profesional"
    _Requirements: 4.1_
  - [x] 5.2 Buat container timeline `relative ml-4 border-l-2 border-indigo-700/50 space-y-8`
    _Requirements: 4.4_
  - [x] 5.3 Buat card Pengembang Media Pembelajaran Interaktif (Sep 2026–Nov 2026, Research Assistant, Remote) dengan titik timeline, deskripsi, dan 3 poin pencapaian
    _Requirements: 4.1, 4.2, 4.3_
  - [x] 5.4 Buat card IT Project Manager – AdainAcara (Jul 2025–Jun 2026, Remote) dengan titik timeline, deskripsi, dan 4 poin pencapaian
    _Requirements: 4.1, 4.2, 4.3_
  - [x] 5.5 Buat card IT Support Magang – PT. Ethos Kreatif Indonesia (Jul 2023–Agu 2023, Cilacap) dengan titik timeline, deskripsi, dan 3 poin pencapaian
    _Requirements: 4.1, 4.2, 4.3_

- [x] 6. Seksi Proyek
  - [x] 6.1 Buat `<section id="proyek">` dengan background `bg-slate-950` dan heading "Proyek"
    _Requirements: 5.1_
  - [x] 6.2 Buat grid container `grid grid-cols-1 md:grid-cols-2 gap-6`
    _Requirements: 5.4_
  - [x] 6.3 Buat card "My Peak of The Week" (Agu 2026–Sekarang): deskripsi, 3 poin fitur, badge CapCut/TikTok/Instagram warna emerald (`bg-emerald-900/50 text-emerald-300 border-emerald-700`)
    _Requirements: 5.1, 5.2, 5.3_
  - [x] 6.4 Buat card "Arpa – Sistem Informasi Data UMKM dan BUM Desa" (Jan 2024–Jun 2025): deskripsi, 3 poin fitur, badge Laravel/Tailwind/MySQL
    _Requirements: 5.1, 5.2, 5.3_
  - [x] 6.5 Buat card "Pinta – Sistem Informasi Request Akun Whitelist" (Jul 2023–Des 2023): deskripsi, 3 poin fitur, badge Laravel/Tailwind/MySQL/Twilio API
    _Requirements: 5.1, 5.2, 5.3_
  - [x] 6.6 Tambahkan hover effect `hover:border-indigo-500 hover:-translate-y-1 transition-all duration-200` pada setiap card proyek
    _Requirements: 8.2_

- [x] 7. Seksi Pendidikan
  - [x] 7.1 Buat `<section id="pendidikan">` dengan background `bg-slate-900` dan heading "Pendidikan"
    _Requirements: 6.1_
  - [x] 7.2 Buat satu card terpusat `max-w-2xl mx-auto` berisi: ikon 🎓, nama institusi "Universitas Jenderal Soedirman", program studi "S-1 Informatika", IPK "3,72" (dengan badge highlight), dan tahun lulus "Juni 2025"
    _Requirements: 6.1, 6.2_

- [x] 8. Seksi Aktivitas & Minat
  - [x] 8.1 Buat `<section id="aktivitas">` dengan background `bg-slate-950` dan heading "Aktivitas & Minat"
    _Requirements: 7.1_
  - [x] 8.2 Buat grid container `grid grid-cols-1 md:grid-cols-2 gap-6`
    _Requirements: 7.3_
  - [x] 8.3 Buat card "Pekan Paralimpiade Provinsi Jawa Tengah V Tahun 2026" (Nov 2026, Para Angkat Berat) dengan ikon 🏋️ dan 3 poin deskripsi
    _Requirements: 7.1, 7.2_
  - [x] 8.4 Buat card "BolakBalik – Personal Blog" (2023–Sekarang, Blogger) dengan ikon ✍️ dan 3 poin deskripsi
    _Requirements: 7.1, 7.2_

- [x] 9. Footer
  - [x] 9.1 Buat `<footer>` dengan `bg-slate-900 border-t border-slate-700 py-8 text-center` berisi baris link ikon sosial: GitHub, LinkedIn, Email, TikTok (Font Awesome + `aria-label`)
    _Requirements: 9.2_
  - [x] 9.2 Tambahkan baris copyright "© 2026 Vito Megataruna. Dibuat dengan ❤️ menggunakan Tailwind CSS."
    _Requirements: 9.1_

- [x] 10. JavaScript interaktif
  - [x] 10.1 Tambahkan event listener hamburger: klik `menu-btn` men-toggle class `hidden` pada `mobile-menu`
    _Requirements: 1.5_
  - [x] 10.2 Tambahkan event listener pada setiap link di `mobile-menu` agar menu tertutup otomatis setelah link diklik
    _Requirements: 1.5_
  - [x] 10.3 Implementasikan Intersection Observer untuk scroll spy: observasi semua `section[id]`, tambah/hapus class `active-nav` pada link navbar yang sesuai saat section masuk viewport (`threshold: 0.4`)
    _Requirements: 1.4_

- [x] 11. Polish, responsivitas, dan verifikasi akhir
  - [x] 11.1 Verifikasi tampilan di lebar 320px, 768px, 1024px, 1440px via DevTools — pastikan tidak ada overflow horizontal di mobile
    _Requirements: 8.3_
  - [x] 11.2 Pastikan section bergantian background `bg-slate-950` dan `bg-slate-900` secara konsisten di seluruh halaman
    _Requirements: 8.2_
  - [x] 11.3 Pastikan semua `<a>` yang hanya berisi ikon memiliki atribut `aria-label` yang deskriptif
    _Requirements: 8.2_
  - [x] 11.4 Uji smooth scroll dan active nav state: klik setiap link navbar, verifikasi gulir ke section yang benar dan highlight aktif berpindah
    _Requirements: 1.2, 1.4_
  - [x] 11.5 Cross-check seluruh konten teks (nama, periode, poin pencapaian, deskripsi) terhadap resume asli
    _Requirements: 4.2, 5.2, 7.1_

## Notes

- Semua pekerjaan dilakukan pada satu file `index.html` di root workspace.
- File PDF resume dapat ditambahkan ke folder `assets/` lalu URL-nya diisi pada tombol CTA (task 3.5) setelah tersedia.
- Untuk hosting di GitHub Pages: push `index.html` ke branch `main`, aktifkan Pages di Settings → Pages → Source: branch `main`, folder `/root`.

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1.1", "1.2", "1.3", "1.4", "1.5", "1.6"] },
    { "id": 1, "tasks": ["2.1", "2.2", "2.3", "2.4", "2.5"] },
    { "id": 2, "tasks": ["3.1", "3.2", "3.3", "3.4", "3.5"] },
    { "id": 3, "tasks": ["4.1", "4.2", "4.3", "4.4", "5.1", "5.2", "5.3", "5.4", "5.5", "6.1", "6.2", "6.3", "6.4", "6.5", "6.6", "7.1", "7.2", "8.1", "8.2", "8.3", "8.4"] },
    { "id": 4, "tasks": ["9.1", "9.2"] },
    { "id": 5, "tasks": ["10.1", "10.2", "10.3"] },
    { "id": 6, "tasks": ["11.1", "11.2", "11.3", "11.4", "11.5"] }
  ]
}
```
