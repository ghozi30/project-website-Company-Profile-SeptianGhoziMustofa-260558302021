# STILVA — Everyday Apparel (Company Profile Website)

Website Company Profile untuk brand fashion **STILVA — Everyday Apparel (Est. 2030)** dengan tagline *"Gaya Sempurna, Harga Logis"*.

---

## Deskripsi Singkat Project

**STILVA** adalah website company profile modern bergaya editorial yang dirancang untuk memperkenalkan brand pakaian harian (*everyday apparel*) yang menghubungkan kualitas pabrik tangan pertama langsung ke konsumen.

### Fitur Utama
- **Preloader & Editorial Hero Section**: Animasi pembuka layar penuh (*curtain preloader*) dan tampilan hero dengan identitas visual minimalis-elegan.
- **Navigasi Sticky & ScrollSpy**: Navigasi responsif (desktop & mobile) yang secara otomatis menandai section aktif saat halaman digulir.
- **Katalog Lookbook Interaktif**: Menampilkan koleksi produk (*Daily Essentials*, *Smart Casual*, dan *Accessories*) dengan fitur filter kategori dan *horizontal runway scroll*.
- **Modal Detail Produk & Size Chart**: Klik pada kartu produk untuk melihat detail spesifikasi bahan, memilih ukuran (`S`–`XXL`), melihat panduan ukuran (*size chart*), dan langsung memesan via WhatsApp.
- **Animasi Scroll & Metric Counter**: Animasi transisi section dan penghitung angka otomatis saat digulir menggunakan GSAP ScrollTrigger.
- **Formulir Konsultasi WhatsApp (Concierge)**: Formulir kontak interaktif yang langsung mengarahkan pesan terformat ke WhatsApp.
- **Custom Magnetic Cursor**: Efek kursor interaktif khusus untuk perangkat desktop.

---

## Teknologi yang Digunakan

Project ini dibangun menggunakan teknologi web *front-end* statis tanpa memerlukan proses *build*:

- **HTML5** — Struktur semantik halaman web.
- **CSS3** (`assets/css/style.css`) — Custom CSS variables, *architectural grid overlay*, animasi *marquee*, dan styling micro-interactions.
- **Tailwind CSS (CDN)** — Utility-first CSS framework dengan konfigurasi palet warna dan tipografi kustom.
- **JavaScript (Vanilla ES6+)** (`assets/js/app.js`) — Logika filter katalog, modal produk, scrollspy, navigasi mobile, dan integrasi WhatsApp.
- **GSAP 3.12.5 & ScrollTrigger (CDN)** — Library animasi untuk preloader, *scroll-reveal*, dan *metric count-up*.
- **Lucide Icons (CDN)** — Koleksi ikon vektor yang bersih dan ringan.
- **Google Fonts** — Tipografi `Cormorant Garamond`, `Plus Jakarta Sans`, dan `JetBrains Mono`.
- **SVG Vector Assets** (`assets/images/logo.svg`, `assets/images/logo-icon.svg`) — Aset logo vektor resolusi tinggi.

---

## Struktur Folder

```text
project-website-Company-Profile-Ghozi-260558302021/
├── index.html                  # Halaman utama website company profile STILVA
├── README.md                   # Dokumentasi project
└── assets/
    ├── css/
    │   └── style.css           # Stylesheet kustom (tema, grid, animasi, cursor)
    ├── js/
    │   └── app.js              # Logika interaktif, GSAP animations, modal & WhatsApp
    └── images/
        ├── logo.svg            # Aset logo lengkap STILVA (vektor SVG)
        └── logo-icon.svg       # Aset ikon monogram SV / favicon (vektor SVG)
```

---

## Langkah Menjalankan Project

Karena project ini merupakan website statis berbasis HTML, CSS, dan JavaScript (dengan beberapa library melalui CDN), pastikan perangkat terhubung ke **koneksi internet** agar font, ikon, Tailwind CSS, GSAP, dan gambar produk termuat dengan baik.

### 1. Clone atau Download Repository
```bash
git clone https://github.com/ghozi30/project-website-Company-Profile-Ghozi-260558302021.git
cd project-website-Company-Profile-Ghozi-260558302021
```
*(Atau unduh file ZIP dari GitHub lalu ekstrak ke komputer Anda.)*

### 2. Jalankan Website

Pilih salah satu cara berikut:

#### Opsi A: Langsung melalui Browser (Paling Cepat)
1. Buka folder project di File Explorer.
2. Klik dua kali file `index.html` (atau klik kanan → *Open with* → pilih browser seperti Chrome, Edge, atau Firefox).

#### Opsi B: Menggunakan Live Server di VS Code (Disarankan)
1. Buka folder project di **Visual Studio Code**.
2. Pasang ekstensi **Live Server** (oleh Ritwick Dey) jika belum ada.
3. Klik kanan pada file `index.html`, lalu pilih **Open with Live Server**.
4. Website akan terbuka otomatis di browser (biasanya di `http://127.0.0.1:5500`).

#### Opsi C: Menggunakan Local HTTP Server via Terminal
Jika memiliki **Node.js**:
```bash
npx serve .
```
Atau jika memiliki **Python 3**:
```bash
python -m http.server 8000
```
Kemudian buka `http://localhost:8000` di browser.

---

## Author

- **Septian Ghozi Mustofa** (`260558302021`)
