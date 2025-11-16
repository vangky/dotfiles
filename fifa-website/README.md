# Website FIFA Clone

Website clone sederhana dari FIFA (Fédération Internationale de Football Association) yang dibuat dengan HTML, CSS, dan JavaScript murni.

## 📋 Fitur

- **Responsive Design** - Tampil sempurna di desktop, tablet, dan mobile
- **Hero Slider** - Slideshow otomatis dengan navigasi manual
- **Navigation Menu** - Menu navigasi yang smooth dengan mobile menu
- **Tournaments Section** - Menampilkan turnamen-turnamen FIFA
- **News Section** - Berita terbaru sepak bola
- **Matches Section** - Jadwal pertandingan mendatang
- **Rankings Table** - Peringkat tim nasional dunia
- **About Section** - Informasi tentang FIFA
- **Smooth Scrolling** - Animasi scroll yang halus
- **Interactive Elements** - Tombol dan kartu dengan efek hover

## 🎨 Desain

Website ini menggunakan skema warna resmi FIFA:
- Primary Color: `#326295` (Biru FIFA)
- Secondary Color: `#00a2dd` (Biru Muda)
- Accent Color: `#ffd700` (Emas)

## 📁 Struktur File

```
fifa-website/
│
├── index.html          # File HTML utama
├── css/
│   └── style.css       # File CSS untuk styling
├── js/
│   └── main.js         # File JavaScript untuk interaktivitas
├── images/             # Folder untuk gambar (kosong, siap diisi)
├── assets/             # Folder untuk aset tambahan
└── README.md           # Dokumentasi
```

## 🚀 Cara Menggunakan

### Metode 1: Langsung Buka File HTML

1. Download atau clone repository ini
2. Buka file `index.html` dengan web browser favorit Anda
3. Website akan langsung berfungsi!

### Metode 2: Menggunakan Live Server (Recommended)

1. Install Live Server extension di VS Code
2. Klik kanan pada file `index.html`
3. Pilih "Open with Live Server"
4. Website akan terbuka di browser dengan auto-reload

### Metode 3: Menggunakan Python HTTP Server

```bash
cd fifa-website
python -m http.server 8000
```

Kemudian buka browser dan akses `http://localhost:8000`

### Metode 4: Menggunakan Node.js HTTP Server

```bash
cd fifa-website
npx http-server -p 8000
```

Kemudian buka browser dan akses `http://localhost:8000`

## 📱 Fitur Responsive

Website ini fully responsive dan akan menyesuaikan tampilan untuk:
- Desktop (> 968px)
- Tablet (768px - 968px)
- Mobile (< 768px)

## 🎯 Fitur Interaktif

### Hero Slider
- Auto-play setiap 5 detik
- Navigasi dengan tombol prev/next
- Navigasi dengan dots
- Pause saat hover

### Mobile Menu
- Toggle menu untuk layar kecil
- Animasi smooth saat buka/tutup
- Auto-close saat link diklik

### Smooth Scrolling
- Klik menu navigasi untuk scroll smooth ke section
- Active state berubah sesuai section yang terlihat

### Animasi
- Fade in animation saat scroll
- Counter animation untuk statistik
- Hover effects pada cards dan buttons
- Ripple effect pada buttons

## 🔧 Kustomisasi

### Mengubah Warna

Edit file `css/style.css` pada bagian `:root`:

```css
:root {
    --primary-color: #326295;
    --secondary-color: #00a2dd;
    --accent-color: #ffd700;
    /* ... warna lainnya */
}
```

### Menambahkan Gambar

1. Simpan gambar di folder `images/`
2. Update background-image di CSS atau src di HTML:

```css
.hero-slide:nth-child(1) {
    background-image: url('../images/your-image.jpg');
}
```

### Menambahkan Slide Baru

Edit file `index.html` dan tambahkan div baru di dalam `.hero-slider`:

```html
<div class="hero-slide">
    <div class="hero-content">
        <div class="container">
            <h2 class="hero-title">Your Title</h2>
            <p class="hero-subtitle">Your Subtitle</p>
            <button class="btn btn-primary">Learn More</button>
        </div>
    </div>
</div>
```

## 📦 Dependencies

Website ini menggunakan:
- **Font Awesome 6.4.0** (dari CDN) - Untuk ikon
- Tidak ada framework CSS/JS lainnya - Pure HTML, CSS, JavaScript!

## 🌐 Browser Support

Website ini kompatibel dengan:
- Chrome (Latest)
- Firefox (Latest)
- Safari (Latest)
- Edge (Latest)
- Opera (Latest)

## 📝 To-Do / Improvement Ideas

- [ ] Menambahkan halaman individual untuk setiap section
- [ ] Implementasi search functionality
- [ ] Menambahkan dark mode toggle
- [ ] Integrasi dengan API untuk data real-time
- [ ] Menambahkan formulir kontak
- [ ] Menambahkan halaman login/register
- [ ] Menambahkan video player untuk highlights
- [ ] Implementasi PWA (Progressive Web App)
- [ ] Menambahkan multi-language support
- [ ] Optimasi SEO

## 📄 License

Project ini dibuat untuk tujuan pembelajaran dan demonstrasi.

## 🤝 Contributing

Silakan fork repository ini dan buat pull request untuk kontribusi Anda!

## 📧 Contact

Untuk pertanyaan atau saran, silakan buat issue di repository ini.

---

⚽ **Selamat menikmati website FIFA!** ⚽
