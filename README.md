# Landing Page Rumah Kamarasan Residence

Landing page statis untuk properti rumah dijual di Kamarasan Residence A3/2, Cicalengka, Jawa Barat.

## Preview Lokal

Buka langsung `index.html` di browser, atau gunakan server statis sederhana:

```bash
# Python 3
python -m http.server 8000

# Node.js (npx)
npx serve .

# PHP
php -S localhost:8000
```

Kemudian buka `http://localhost:8000`.

## Struktur File

```
.
├── index.html          # Halaman utama (HTML, CSS, JS tergabung)
├── robots.txt          # Robots directives
├── sitemap.xml         # Sitemap untuk search engine
├── google73669d347f069849.html  # Google Search Console verification
└── images/             # 22 gambar JPEG (watermarked)
```

## Deployment

Proyek di-deploy ke Vercel via GitHub integration:
- Production URL: https://dijual-rumah-kamarasan-bandung.vercel.app/
- Setiap push ke `main` memicu deployment otomatis.

Tidak ada build step, konfigurasi Vercel, atau package.json — Vercel mendeteksi static site secara otomatis.

## Memperbarui Konten

### Harga & Kontak
Ubah di `index.html`:
- Harga: cari `Rp 650.000.000` dan `650000000` (JSON-LD)
- Nomor WhatsApp: cari `6281324498379` dan `628996685300`
- Status KPR: bagian `#pricing` → `.kpr-note`

### Gambar
1. Tambahkan file JPEG ke folder `images/`
2. Update galeri: duplikasi `<button class="gallery-item">` block, ganti `src`, `alt`, dan `aria-label`
3. Data lightbox otomatis mengikuti urutan DOM — tidak perlu edit JavaScript

### Teks & Spesifikasi
Semua konten ada di `index.html`. Gunakan pencarian teks untuk menemukan bagian yang relevan.

## Aksesibilitas

- Semantic HTML5 (`<main>`, `<nav>`, `<section>`, `role="dialog"`)
- Keyboard navigation penuh untuk galeri dan lightbox
- Focus management dan focus trap pada lightbox
- Skip link untuk keyboard users
- `prefers-reduced-motion` support
- ARIA labels pada kontrol interaktif
- Kontras warna WCAG AA

## Performa

- Gambar galeri: WebP thumbnail 640px via `<picture>` (fallback JPEG), `loading="lazy"` + `decoding="async"`
- Gambar hero: 1600px JPEG (~218KB), eager load (LCP candidate)
- Lightbox memakai gambar resolusi penuh via `data-full-src`
- Tidak ada dependency JavaScript eksternal
- CSS dan JS inline (satu request HTML)

## Batasan yang Diketahui

- **Thumbnail di-generate via ffmpeg**: gambar baru perlu di-generate ulang manual (lihat perintah di bawah).
- **Belum ada automated tests/CI**: Playwright, axe, dan Lighthouse dijalankan manual di lokal.
- **`inert` memerlukan browser modern**: browser tua dapat tetap fokus ke menu mobile tertutup (progressive enhancement).
- **Dua gambar tidak terpakai** tetap di repo: `images/kamar_depan_03_Watermarked.jpg`, `images/kamar_depan_04_Watermarked.jpg`.

### Generate Thumbnail (ffmpeg)

```bash
mkdir -p images/thumb
# 640px long-edge, JPEG + WebP
for img in images/*_Watermarked.jpg; do
  name=$(basename "$img" .jpg)
  ffmpeg -y -i "$img" -vf "scale='if(gt(iw,ih),640,-2)':'if(gt(iw,ih),-2,640)'" -q:v 5 "images/thumb/$name.jpg"
  ffmpeg -y -i "$img" -vf "scale='if(gt(iw,ih),640,-2)':'if(gt(iw,ih),-2,640)'" -c:v libwebp -q:v 60 "images/thumb/$name.webp"
done
# Hero 1600px
ffmpeg -y -i "images/tampak_depan_1_Watermarked.jpg" -vf "scale='min(1600,iw)':-2" -q:v 6 "images/tampak_depan_1_hero.jpg"
```

## SEO

- Canonical URL, Open Graph, Twitter Card
- JSON-LD `Product` + `RealEstateAgent`
- `robots.txt` + `sitemap.xml`
- Google Search Console verified

## Menambah Validasi Otomatis (Opsional)

Jika ingin menambahkan quality gates:

```bash
# Install tools
npm init -y
npm install --save-dev html-validate @html-validate/html-validate

# html-validate config (.html-validate.json)
{
  "root": true,
  "rules": {
    "no-duplicate-id": "error",
    "no-inline-style": "off",
    "require-sri": "off"
  }
}

# Jalankan
npx html-validate index.html
```

## Catatan Penting

- **Foto interior menampilkan perabot** — halaman sudah menyertakan disclaimer bahwa perabot **tidak termasuk** penjualan
- **Harga Rp650 juta (nego)** — untuk unit bangunan saja
- **Status KPR** — masih berjalan, penjual melunasi saat transaksi
- **Tanpa build process** — edit langsung `index.html`, commit, push

## Lisensi

Internal use only.