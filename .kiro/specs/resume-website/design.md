# Design Document

## Overview

Website resume satu halaman untuk Vito Megataruna dibangun menggunakan HTML5, CSS (Tailwind CSS via CDN), dan vanilla JavaScript. Tidak ada proses build, bundler, atau dependensi npm. Seluruh konten tersimpan statis dalam `index.html` sehingga dapat di-host langsung di GitHub Pages tanpa konfigurasi tambahan.

### Keputusan Desain Utama

| Keputusan | Pilihan | Alasan |
|---|---|---|
| Styling | Tailwind CSS CDN | Zero build step, cocok untuk GitHub Pages |
| Font | Google Fonts (Inter) | Keterbacaan tinggi, bebas lisensi, CDN tersedia |
| Ikon | Font Awesome CDN | Ikon kontak dan media sosial siap pakai |
| Interaktivitas | Vanilla JS | Tidak perlu framework untuk hamburger menu + scroll spy |
| Warna tema | Slate/Blue gelap + aksen indigo/cyan | Profesional, kontras tinggi, modern |
| Scroll behavior | CSS `scroll-behavior: smooth` + JS Intersection Observer | Smooth scroll native + active nav state otomatis |

---

## Architecture

### Struktur File

```
ResumeVitoMegataruna/
├── index.html          ← satu-satunya file yang diperlukan untuk hosting
└── assets/             ← opsional, hanya jika ada gambar/foto
    └── foto.jpg
```

Semua CSS ditulis sebagai Tailwind utility classes langsung di HTML. JavaScript ditulis inline di `<script>` tag di bawah `</body>`. Tidak ada file `.js` atau `.css` terpisah yang wajib.

### Alur Rendering

```mermaid
graph TD
    A[Browser memuat index.html] --> B[CDN: Tailwind CSS dimuat]
    A --> C[CDN: Font Awesome dimuat]
    A --> D[CDN: Google Fonts dimuat]
    B --> E[Halaman dirender]
    C --> E
    D --> E
    E --> F[JS dijalankan: Hamburger menu listener]
    E --> G[JS dijalankan: Intersection Observer → active nav]
```

---

## Components and Interfaces

### 1. Navbar

**Perilaku:**
- `position: sticky; top: 0` — tetap di atas saat scroll.
- Di desktop: link navigasi horizontal di kanan, nama/logo di kiri.
- Di mobile: tombol hamburger (☰) menampilkan/menyembunyikan menu vertikal dengan toggle CSS class.
- Active state: class Tailwind `text-indigo-400 border-b-2 border-indigo-400` diterapkan via JS ke link yang sesuai section yang sedang terlihat.

**Struktur HTML (ringkas):**
```html
<nav id="navbar" class="sticky top-0 z-50 bg-slate-900/95 backdrop-blur ...">
  <div class="max-w-5xl mx-auto px-4 flex justify-between items-center h-16">
    <span class="font-bold text-white">Vito Megataruna</span>
    <!-- Desktop links -->
    <ul class="hidden md:flex gap-6"> ... </ul>
    <!-- Hamburger button -->
    <button id="menu-btn" class="md:hidden"> ☰ </button>
  </div>
  <!-- Mobile menu dropdown -->
  <div id="mobile-menu" class="hidden md:hidden ..."> ... </div>
</nav>
```

**Traceability:** Requirements 1.1, 1.2, 1.4, 1.5

---

### 2. Hero Section

**Layout:**
- Background: gradient gelap `from-slate-900 via-slate-800 to-slate-900`.
- Konten dipusatkan secara vertikal dan horizontal (`flex flex-col items-center text-center`).
- Di desktop: nama dalam font besar (`text-5xl lg:text-6xl`), tagline di bawahnya.
- Link kontak berupa deretan ikon + teks kecil, horizontal di desktop, wrap di mobile.
- Tombol "Lihat Resume" menggunakan `<a href="#" target="_blank">` yang mengarah ke file PDF resume (atau dinonaktifkan jika PDF belum tersedia).

**Konten:**
```
Nama   : VITO MEGATARUNA
Tagline: Profesional TI · Front-End Developer · IT Project Manager
Kontak : 📞 +62-856-4798-7710 | ✉ sivito1407@gmail.com
         GitHub | LinkedIn | Portofolio | TikTok
CTA    : [Lihat Resume PDF]
```

**Traceability:** Requirements 2.1, 2.2, 2.3, 2.4, 2.5

---

### 3. Seksi Profil & Keahlian (`#profil`)

**Layout:**
- Dua sub-blok: paragraf profil di atas, kemudian dua kelompok badge di bawah.
- Badge keahlian: background `bg-indigo-900/50 text-indigo-300 border border-indigo-700`.
- Badge tools: background `bg-cyan-900/50 text-cyan-300 border border-cyan-700`.
- Keduanya menggunakan `flex flex-wrap gap-2` agar otomatis wrap di mobile.

**Traceability:** Requirements 3.1, 3.2, 3.3, 3.4

---

### 4. Seksi Pengalaman Profesional (`#pengalaman`)

**Layout — Timeline:**
- Container menggunakan `relative` dengan garis vertikal `before:absolute before:left-4 before:top-0 before:h-full before:w-0.5 before:bg-indigo-700`.
- Setiap card: `pl-12 relative` dengan lingkaran titik timeline `before:absolute before:left-2.5 before:top-5 before:w-3 before:h-3 before:rounded-full before:bg-indigo-500`.
- Di mobile: timeline tetap terlihat tapi lebih compact.

**Struktur tiap card:**
```
┌─────────────────────────────────────────────┐
│ ● [Jabatan]              [Periode]          │
│   Perusahaan · Tipe (Remote/Onsite)         │
│   Deskripsi singkat...                      │
│   • Poin pencapaian 1                       │
│   • Poin pencapaian 2                       │
└─────────────────────────────────────────────┘
```

**Data (3 entri):**
1. Pengembang Media Pembelajaran Interaktif — Research Assistant, Remote (Sep 2026–Nov 2026)
2. IT Project Manager — AdainAcara, Remote (Jul 2025–Jun 2026)
3. IT Support Magang — PT. Ethos Kreatif Indonesia, Cilacap (Jul 2023–Agu 2023)

**Traceability:** Requirements 4.1, 4.2, 4.3, 4.4

---

### 5. Seksi Proyek (`#proyek`)

**Layout:**
- Mobile: 1 kolom (`grid grid-cols-1`).
- Tablet/Desktop: 2 kolom (`md:grid-cols-2`).
- Setiap card memiliki hover effect `hover:border-indigo-500 hover:-translate-y-1 transition-all`.

**Struktur tiap card:**
```
┌─────────────────────────────────────────────┐
│ [Nama Proyek]                 [Periode]     │
│ Deskripsi singkat...                        │
│ • Fitur utama 1                             │
│ • Fitur utama 2                             │
│ [tag1] [tag2] [tag3]  ← badge teknologi     │
└─────────────────────────────────────────────┘
```

**Badge teknologi proyek:** `bg-emerald-900/50 text-emerald-300 border border-emerald-700` — warna berbeda dari badge keahlian (indigo) dan tools (cyan).

**Data (3 proyek):**
1. My Peak of The Week — CapCut, TikTok, Instagram (Agu 2026–Sekarang)
2. Arpa – Sistem Informasi Data UMKM dan BUM Desa — Laravel, Tailwind, MySQL (Jan 2024–Jun 2025)
3. Pinta – Sistem Informasi Request Akun Whitelist — Laravel, Tailwind, MySQL, Twilio API (Jul 2023–Des 2023)

**Traceability:** Requirements 5.1, 5.2, 5.3, 5.4

---

### 6. Seksi Pendidikan (`#pendidikan`)

**Layout:**
- Satu card terpusat dengan lebar maksimal `max-w-2xl mx-auto`.
- Menampilkan ikon 🎓, nama institusi besar, prodi, IPK dengan highlight, dan tahun lulus.

**Struktur:**
```
┌──────────────────────────────────────┐
│ 🎓 Universitas Jenderal Soedirman    │
│    S-1 Informatika                   │
│    IPK: 3,72 · Lulus: Juni 2025      │
└──────────────────────────────────────┘
```

**Traceability:** Requirements 6.1, 6.2

---

### 7. Seksi Aktivitas & Minat (`#aktivitas`)

**Layout:**
- Mobile: 1 kolom.
- Tablet/Desktop: 2 kolom (`md:grid-cols-2`).
- Card dengan ikon emoji relevan (🏋️ untuk olahraga, ✍️ untuk blog).

**Data (2 entri):**
1. Pekan Paralimpiade Provinsi Jawa Tengah V Tahun 2026 — Para Angkat Berat (Nov 2026)
2. BolakBalik — Personal Blog, Blogger (2023–Sekarang)

**Traceability:** Requirements 7.1, 7.2, 7.3

---

### 8. Footer

**Layout:**
- Background `bg-slate-900 border-t border-slate-700`.
- Dua baris: atas berisi link ikon sosial (GitHub, LinkedIn, Email, TikTok), bawah berisi teks copyright.

**Traceability:** Requirements 9.1, 9.2

---

## Skema Warna

| Token | Warna Tailwind | Penggunaan |
|---|---|---|
| Background utama | `bg-slate-950` | Body page |
| Background section alt | `bg-slate-900` | Section selang-seling |
| Navbar | `bg-slate-900/95` | Transparan ringan |
| Teks utama | `text-slate-100` | Body text |
| Teks sekunder | `text-slate-400` | Subtitle, periode |
| Aksen utama | `text-indigo-400` | Judul section, link aktif |
| Badge keahlian | `bg-indigo-900/50 text-indigo-300` | Skills |
| Badge tools | `bg-cyan-900/50 text-cyan-300` | Tools |
| Badge teknologi | `bg-emerald-900/50 text-emerald-300` | Tech stack proyek |
| Timeline dot | `bg-indigo-500` | Bullet timeline |
| Border card | `border-slate-700` | Default card border |
| Border hover | `border-indigo-500` | Card hover state |

---

## Data Models

Semua data dikodekan langsung di HTML. Tidak ada JSON/API. Struktur konten per section:

### Pengalaman
```
{
  jabatan: string,
  perusahaan: string,
  tipe: string,          // "Remote" | "Onsite"
  periode: string,       // "Sep 2026 – Nov 2026"
  deskripsi: string,
  poin: string[]
}
```

### Proyek
```
{
  nama: string,
  periode: string,
  deskripsi: string,
  fitur: string[],
  teknologi: string[]    // ditampilkan sebagai badge
}
```

### Aktivitas
```
{
  nama: string,
  subtipe: string,       // "Para Angkat Berat" | "Blogger"
  periode: string,
  deskripsi: string,
  poin: string[]
}
```

---

## JavaScript — Perilaku Interaktif

### Hamburger Menu Toggle
```js
const menuBtn = document.getElementById('menu-btn');
const mobileMenu = document.getElementById('mobile-menu');
menuBtn.addEventListener('click', () => {
  mobileMenu.classList.toggle('hidden');
});
// Tutup menu saat link diklik
mobileMenu.querySelectorAll('a').forEach(link => {
  link.addEventListener('click', () => mobileMenu.classList.add('hidden'));
});
```

### Scroll Spy (Active Nav)
```js
const sections = document.querySelectorAll('section[id]');
const navLinks = document.querySelectorAll('.nav-link');
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      navLinks.forEach(l => l.classList.remove('active-nav'));
      const active = document.querySelector(`.nav-link[href="#${entry.target.id}"]`);
      if (active) active.classList.add('active-nav');
    }
  });
}, { threshold: 0.4 });
sections.forEach(s => observer.observe(s));
```

**Traceability:** Requirements 1.2, 1.4, 1.5

---

## Strategi Responsivitas

| Breakpoint | Tailwind prefix | Perilaku |
|---|---|---|
| < 768px (mobile) | (default) | 1 kolom, hamburger menu, hero vertikal, badge wrap |
| 768px–1023px (tablet) | `md:` | 2 kolom proyek & aktivitas, nav horizontal |
| ≥ 1024px (desktop) | `lg:` | Timeline pengalaman penuh, layout lebar maksimal |

Lebar konten dibatasi `max-w-5xl mx-auto px-4` agar tidak terlalu lebar di layar besar.

---

## Correctness Properties

Website ini adalah halaman statis murni (HTML/CSS/JS) tanpa logika bisnis, transformasi data, algoritma, atau state management yang kompleks. Property-based testing tidak relevan dan tidak diterapkan.

Perilaku yang bisa diverifikasi (hamburger toggle, scroll spy) bersifat deterministik dan lebih tepat diuji secara manual melalui browser DevTools seperti yang dijelaskan di **Testing Strategy**.

### Property 1: Idempotence hamburger menu toggle

Setiap kali tombol hamburger diklik genap kali berturut-turut, mobile menu SHALL kembali ke kondisi `hidden` (tertutup).

**Validates: Requirements 1.5**

### Property 2: Scroll spy active state

WHILE pengguna berada di dalam viewport sebuah section, THE website SHALL memastikan tepat satu nav link yang berstatus aktif pada satu waktu.

**Validates: Requirements 1.4**

## Error Handling

Karena website ini adalah halaman statis murni tanpa API call atau logika bisnis, error yang mungkin terjadi terbatas pada:

| Kondisi | Penanganan |
|---|---|
| CDN Tailwind gagal dimuat | Konten tetap tampil meskipun tanpa styling. Fallback: tambahkan inline `style` minimal pada `<body>` untuk font dan background agar tidak terlalu rusak. |
| CDN Font Awesome gagal dimuat | Ikon tidak tampil, tapi teks label tetap ada sehingga link tetap dapat digunakan. |
| CDN Google Fonts gagal dimuat | Browser jatuh ke system font (`sans-serif`). Konten tetap terbaca. |
| Tautan resume PDF belum ada | Atribut `href` pada tombol CTA diisi `#` atau dikosongkan sementara, disertai komentar HTML untuk memudahkan update. |
| JavaScript dinonaktifkan | Hamburger menu tidak berfungsi, namun konten tetap terlihat karena semua section selalu dirender di DOM. |

## Testing Strategy

Karena ini adalah website statis front-end murni tanpa logika bisnis kompleks, property-based testing tidak relevan. Strategi yang digunakan:

| Jenis | Metode |
|---|---|
| **Visual rendering** | Buka `index.html` di browser dan periksa secara manual di lebar 320px, 768px, 1024px, 1440px menggunakan DevTools responsive mode |
| **Link & interaktivitas** | Klik setiap tautan navigasi, verifikasi smooth scroll dan active state; uji hamburger menu buka/tutup |
| **Konten** | Cross-check setiap field data terhadap resume asli |
| **Aksesibilitas dasar** | Pastikan semua `<a>` punya teks/aria-label, kontras warna WCAG AA minimal |
| **GitHub Pages** | Push ke repo GitHub, aktifkan Pages dari branch `main`, verifikasi URL publik berjalan |

Tidak ada unit test atau CI/CD yang diperlukan untuk proyek ini.
