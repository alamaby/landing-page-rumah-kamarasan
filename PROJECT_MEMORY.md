# Project Memory

## 2026-08-03 — Listing Content Update

### Changed Files
- `index.html` — Luas bangunan, fitur, infrastruktur, lokasi, carport
- `sitemap.xml` — `lastmod` 2026-08-03
- `plans/2026-08-03-listing-content-update-plan.md` — Plan tracking file

### Summary of Changes
1. **Luas bangunan** `71 m²` → `75 m²`; seluruh referensi `71` diubah ke `75` (meta description, OG, Twitter, JSON-LD `floorSize` + `Building Type`, hero `Tipe 75/92`).
2. **Wording dobel dihapus**: buang `<li>Rumah siap huni, tidak perlu renovasi</li>`, pertahankan "Kondisi bangunan siap huni, tidak perlu renovasi besar".
3. **Fitur Dekat Masjid**: tambah "dekat ke Masjid Raya Al Jabbar (17 menit)".
4. **Lokasi Strategis**: daftar diganti 10 item dengan waktu tempuh (Summarecon Mall Bandung 15', Al Jabbar 17', Tol Gedebage 14', RS Al Islam 12', RS Ibu Anak Harapan Bunda 9', STKC Tegalluar 16', Tol Buahbatu 18', Griya Derwati 6', Sekolah Al Kenzie 9', Metro Indah Mall 18'); pertahankan RS Edelweiss & Stasiun Kereta Gedebage.
5. **Infrastruktur Lengkap**: tambah layanan internet IndiHome + antena TV digital.
6. **Carport**: "1 Mobil, panjang 5 meter".

### Verification
- `git diff --check` bersih (warning LF→CRLF hanya pada Windows).
- `npx html-validate index.html` → 0 error.
- Grep: tidak ada sisa referensi `71` (hanya `0.75rem` CSS yang wajar).

### Proposed Commit Message
```
feat: update listing — luas bangunan 75, lokasi strategis + waktu tempuh
```

### Problem
Setelah fix opacity (`58398c0`), thumbnails masih blank di browser pengguna.

### RCA 2
Selector CSS:

```css
.gallery-item picture,
.gallery-item picture source {
    display: block;
    width: 100%;
    height: 100%;
}
```

Memaksa `<source>` menjadi blok `height:250px`. `<img>` terdorong ke `y=530` (di bawah button `y=280`). Karena `.gallery-item { overflow:hidden }`, gambar terpotong seluruhnya.

Geometry produksi:
- button: y=280 h=250
- source: y=280 h=250
- img: y=530 h=250

Lightbox tetap normal (pakai `data-full-src` + button tetap clickable).

### Fix
Hapus selector `.gallery-item picture source`. `<source>` tidak boleh jadi layout box.

```css
.gallery-item picture {
    display: block;
    width: 100%;
    height: 100%;
}
```

### Verification
- Geometry local: 20/20 `img.y === button.y` (dy=0, sebelum 250), naturalWidth>0, opacity=1
- html-validate 0, JS syntax OK, diff-check bersih, smoke 20/20, axe 0
- grep `gallery-item picture source` → CLEAN
- **Produksi**: commit `3371f79` deployed. 20/20 aligned (dy=0), 0 natW:0, 0 opacity:0, 0 error request. Grid tampil.

### Plan File
`plans/2026-08-02-gallery-picture-source-layout-fix-plan.md`

### Proposed Commit Message
```
fix: prevent picture source from displacing gallery thumbnails
```

---

## 2026-08-02 — Fix: Gallery Thumbnail Visibility (RCA)

### Problem
Production gallery thumbnails tidak tampil (blank grid) tapi area tetap clickable; lightbox tetap menampilkan full image.

### RCA
Setiap `.gallery-item` memakai class `fade-in`. CSS `.js-enabled .fade-in { opacity: 0 }` menyembunyikan elemen sampai `IntersectionObserver` menambahkan `.appear`. Pada beberapa thumbnail callback observer tidak jalan/terlambat → elemen tetap `opacity: 0`. Aset thumbnail tidak bermasalah (HTTP 200, `naturalWidth > 0`). Lightbox tetap normal karena memakai `data-full-src` (path berbeda dari thumbnail).

### Fix
Hapus `fade-in` dari 20 `<button class="gallery-item fade-in">` → `<button class="gallery-item">`. Visibility thumbnail tidak lagi bergantung observer. Animasi fade-in pada section lain tetap.

### Verification
- Playwright: 20/20 thumbnail visible, 0 opacity:0, tanpa class `.appear`
- html-validate: 0 error
- JS syntax: OK
- axe: 0 violation
- smoke test: 20/20
- `git diff --check`: bersih
- **Produksi**: commit `58398c0` pushed + deployed. Headless Chrome: 20/20 thumbnail `opacity:1`, 0 `naturalWidth:0`, 0 error request. Blank gallery teratasi.

### Plan File
`plans/2026-08-02-gallery-thumbnail-visibility-fix-plan.md`

### Proposed Commit Message
```
fix: keep gallery thumbnails visible without intersection observer
```

---

## 2026-08-01 — Review Findings Remediation (Final)

### Changed Files
- `index.html` — Fix JS stability, accessibility, SEO, CSS offsets, responsive images
- `plans/2026-08-01-review-findings-remediation-plan.md` — Plan tracking file
- `images/thumb/` — 40 file baru (JPEG + WebP 640px per gambar galeri)
- `images/tampak_depan_1_hero.jpg` — Hero 1600px (~218KB)

### Verification Results (final)
- Playwright smoke test: 20/20 lulus
- axe: 0 violation
- html-validate: 0 error
- Lighthouse: performance 97, accessibility 100, best-practices 100, SEO 100
  - FCP 1547ms, LCP 2104ms (dari 12810ms), TBT 16ms, CLS 0

### Issues Fixed (tambahan setelah review awal)
1. **Kontras WhatsApp gagal AA** — #128c3e = 4.3:1 < 4.5:1. Ganti `--whatsapp-green: #0e7a30` (5.46:1), hover `#0a6b29` (6.67:1).
2. **Responsive images** — Generate via ffmpeg:
   - Hero: `images/tampak_depan_1_hero.jpg` 1600px, q:v 6 (~218KB vs ~2.6MB asli)
   - 20 thumbnail JPEG+WebP 640px long-edge di `images/thumb/` (~30-60KB masing-masing)
   - Gallery pakai `<picture>` (WebP source + JPEG fallback), `data-full-src` untuk lightbox full-res
   - JS lightbox builder: `img.dataset.fullSrc || img.src`
3. **html-validate 7 error** — meta void-style (`/>`→`>`), mobile-menu-btn `type="button"`, inline styles dipindah ke CSS class (`gallery-disclaimer`, `price-disclaimer`), iframe `style="border:0"` dihapus, `Harga & Informasi`→`&amp;`, lightbox-img `src=""`→transparent GIF data URI.

### Verification Commands
```bash
git diff --check
grep -nE "850|full furnished|furnitur lengkap|tinggal bawa|data-index|transition:[[:space:]]*all" index.html
node --check <(extract inline script)
npx html-validate index.html
# Playwright + axe: C:/Users/alama/AppData/Local/Temp/opencode/{smoke-test,axe-test}.js
# Lighthouse: npx lighthouse <url> --only-categories=performance,accessibility,best-practices,seo
```

### Known Limitations / Next Steps
1. **Thumbnail manual** — Gambar baru perlu ffmpeg re-generate (README punya perintahnya).
2. **`matchMedia` change listener** — reduced-motion saat runtime belum ditangani.
3. **No automated tests/CI** — dijalankan manual.
4. **`inert` polyfill** — browser tua.
5. **`popstate`** — `history.pushState` tanpa handler back/forward.
6. **Unused images** — `kamar_depan_03/04_Watermarked.jpg` (~3.6MB) masih di repo.

### Proposed Commit Message
```
perf: optimize images (hero 218KB, WebP thumbnails), fix a11y contrast + html validation

- Hero: 1600px JPEG (LCP 12.8s -> 2.1s, perf 71 -> 97)
- Gallery: 20x WebP/JPEG thumbnails via <picture>, data-full-src for lightbox
- Contrast: whatsapp green #128c3e -> #0e7a30 (passes AA 4.5:1)
- html-validate clean: button type, meta void-style, inline styles to classes, &amp;
- Fix IntersectionObserver fallback, remove duplicate keyboard lightbox activation
- Sync mobile menu inert/aria-hidden, skip-link focus, reduced-motion in JS
- Correct OG image dimensions 4032x3024, add og:image:type
- Neutralize alt text, aria-hidden on decorative emoji, clean JSON-LD
```

---

## 2026-08-01 — Review Findings Remediation

### Changed Files
- `index.html` — Fix JS stability, accessibility, SEO, CSS offsets
- `plans/2026-08-01-review-findings-remediation-plan.md` — Plan tracking file (baru)

### Issues Fixed
1. **IntersectionObserver fallback rusak** — Constructor dipanggil sebelum feature-detect. Browser tanpa support melempar `ReferenceError`, menu/gallery/content mati. Sekarang `'IntersectionObserver' in window` dicek dulu; fallback menampilkan semua `.fade-in` langsung.
2. **Keyboard membuka lightbox ganda** — Gallery items sudah `<button>` (native Enter/Space → click), tapi handler `keydown` tambahan membuka ulang. `lastFocusedElement` jadi close button. Handler `keydown` duplikat dihapus.
3. **Menu mobile tertutup masih focusable** — `inert` + `aria-hidden` disinkron dengan `.active` via `updateMenuState()`. Di-reset saat resize ke desktop.
4. **Skip link tidak memindahkan fokus** — `<main id="main-content" tabindex="-1">`, handler khusus `.focus()`. Skip link dikeluarkan dari loop smooth scroll agar tidak dobel.
5. **Reduced-motion diabaikan JS** — `window.matchMedia('(prefers-reduced-motion: reduce)')` dipakai untuk pilih `behavior: 'auto'` vs `'smooth'`.
6. **OG image dimensions tertukar** — Kini `4032x3024` (sesuai `file` output). Tambah `og:image:type`.
7. **Alt text mengimplikasikan perabot termasuk** — "Kamar mandi depan", "Dapur rumah", "Area laundry", "Kamar tidur utama" (netral).
8. **`transition: all` tersisa** — Lightbox kini `opacity`/`visibility` dengan delay 0.3s saat menutup.
9. **Header offset hardcoded** — Menu mobile `position: absolute; top: 100%` (ikuti tinggi header). `--header-height` diset via JS; hero `padding-top: var(--header-height, 80px)`.
10. **JSON-LD** — Hapus `availability: InStock`, `areaServed` → `Cicalengka` (konsisten address).
11. **Emoji dekoratif** — `aria-hidden="true"` pada logo, spec icons, feature icons, ikon kontak.
12. **Trailing whitespace** — `sed 's/[[:space:]]*$//'` + `git diff --check` bersih.

### Verification Commands
```bash
git diff --check
rg "850|full furnished|furnitur lengkap|tinggal bawa" index.html
rg "transition:\s*all|data-index" index.html
node -e "const fs=require('fs');const s=fs.readFileSync('index.html','utf8');console.log('buttons',(s.match(/class=\"gallery-item fade-in\"/g)||[]).length);console.log('images',(s.match(/<img src=\"images\//g)||[]).length)"
```

### Known Limitations / Next Steps
1. **Responsive image belum ada** — Thumbnail masih full-res JPEG. WebP/AVIF + `srcset`/`sizes` pending (perlu tooling image resize).
2. **`matchMedia` change listener** — Perubahan reduced-motion saat runtime belum ditangani.
3. **No automated tests/CI** — Browser test, axe, Lighthouse, HTML validation belum dijalankan.
4. **`inert` polyfill** — Browser tua masih bisa fokus ke menu tertutup.
5. **`popstate`** — `history.pushState` dipakai tanpa handler back/forward.

### Proposed Commit Message
```
fix: address review findings in accessibility, JS stability, and SEO

- Fix IntersectionObserver fallback (feature-detect before constructor)
- Remove duplicate keyboard lightbox activation on native buttons
- Sync mobile menu inert/aria-hidden with visual state
- Move skip-link focus to <main>; exclude from smooth-scroll loop
- Respect prefers-reduced-motion in JS scrolling
- Correct OG image dimensions to 4032x3024; add og:image:type
- Neutralize alt text; add aria-hidden to decorative emoji
- Replace transition:all on lightbox; derive header height via CSS var
- Clean JSON-LD (remove InStock, areaServed to Cicalengka)
- Add plan file, strip trailing whitespace
```

---

## 2026-08-01 — Major Overhaul: Listing Update + Quality Fixes

### Changed Files
- `index.html` — Full rewrite of listing content, gallery, accessibility, SEO, CSS, JS
- `sitemap.xml` — Updated lastmod to 2026-08-01
- `README.md` — Created documentation
- `.gitignore` — Already present from remote merge

### Summary of Changes

#### 1. Listing Content Updates
- **Harga**: Rp850 juta → **Rp650 juta** (masih nego)
- **Status furnitur**: Dihapus seluruh klaim "full furnished", "furnitur lengkap", "tinggal bawa pakaian"
- **Disclaimer**: Ditambahkan di galeri dan bagian harga: *"Foto interior merupakan ilustrasi kondisi saat berperabot. Rumah dijual tanpa perabot; seluruh perabot dalam foto tidak termasuk penjualan."*
- **Judul**: "Rumah Cantik Full Furnished Siap Huni" → "Rumah Cantik Siap Huni"
- **Fitur**: "Full Furnished" → "Bangunan Siap Huni" (kondisi bangunan baik, tidak perlu renovasi besar)

#### 2. Gallery & Lightbox Fixes (Critical)
- **Root cause**: Data gambar diduplikasi antara HTML (`data-index`) dan JS array `images[]`. Dua entri dikomentari tapi indeks manual tidak diperbarui → bathroom index 19 menampilkan laundry, kitchen/laundry index 20/21 throw `TypeError`.
- **Fix**: Hilangkan array `images[]` dan `data-index`. Bangun daftar lightbox langsung dari `document.querySelectorAll('.gallery-item img')`. Urutan DOM = urutan lightbox.
- **Markup**: `<div class="gallery-item">` → `<button class="gallery-item" type="button" aria-label="...">` (keyboard accessible)
- **Lightbox controls**: `<span>` → `<button type="button" aria-label="...">`
- **Dialog semantics**: `role="dialog"`, `aria-modal="true"`, `aria-label`
- **Focus management**: Fokus ke tombol close saat buka, kembali ke thumbnail pemicu saat tutup, focus trap dengan Tab/Shift+Tab

#### 3. Image Performance
- Semua gambar galeri: `loading="lazy"` + `decoding="async"`
- Hero image: eager load (LCP candidate), tetap full-res
- Gambar thumbnail tetap full-res di markup (belum ada WebP/AVIF pipeline) — langkah selanjutnya: generate responsive variants

#### 4. Accessibility (WCAG 2.1 AA)
- Skip link: "Lewati ke konten utama"
- `<main id="main-content">` landmark
- `:focus-visible` outline pada semua elemen interaktif
- Mobile menu: `aria-label`, `aria-expanded`, `aria-controls`, Escape handling, focus return
- Emoji dekoratif: tidak di-skip (masih di label/teks), tapi tidak menduplikasi informasi kritis
- Google Maps iframe: `title="Peta lokasi rumah di Kamarasan Residence"`, `referrerpolicy="no-referrer"`
- `prefers-reduced-motion: reduce` menonaktifkan animasi dan smooth scroll

#### 5. CSS Improvements
- **CSS Variables**: `--transition` → `--transition-transform` + `--transition-color` (hindari `transition: all`)
- **WhatsApp green**: `#25d366` (1.98:1) → `#128c3e` / `#0d6e2e` (meets WCAG AA)
- **Hero**: `height: 100vh` → `min-height: 100vh / 100svh` + `padding-top: 80px` (header-safe)
- **Features grid**: `minmax(300px, 1fr)` → `minmax(min(100%, 300px), 1fr)` (hindari overflow 320px)
- **Dead code removed**: `.contact-btn i`, `--secondary-color`, `header.scrolled` listener, `.text-center` usage

#### 6. SEO & Metadata
- OG image & Twitter image: absolute URL (`https://dijual-rumah-kamarasan-bandung.vercel.app/images/...`)
- OG image dimensions: `og:image:width`/`height`/`alt`
- JSON-LD: `price` 650000000, `amenityFeature` "Full Furnished" → "Ready to Occupy", `priceRange` updated
- Sitemap: `lastmod` 2026-08-01
- Canonical, `og:url`, `twitter:url` konsisten ke production domain

#### 7. Progressive Enhancement
- `.js-enabled` class ditambah via JS sebelum observer
- `.fade-in` hanya `opacity: 0` saat `.js-enabled` aktif
- Fallback `IntersectionObserver` → semua `.fade-in` langsung `.appear`

### Verification Commands

```bash
# HTML validation (requires html-validate)
npx html-validate index.html

# Check for old pricing/furnished references
grep -n "850\|full furnished\|furnitur lengkap\|tinggal bawa" index.html

# Verify all gallery buttons have aria-label
grep -c 'class="gallery-item"' index.html
grep -c 'aria-label="Lihat' index.html

# Verify JSON-LD price
grep -A2 '"price"' index.html

# Check absolute OG/Twitter images
grep 'og:image\|twitter:image' index.html
```

### Known Limitations / Next Steps

1. **Responsive images**: Belum ada WebP/AVIF + `srcset`/`sizes`. Gambar galeri masih full-res (2-3 MB each) di-lightbox. Thumbnail lazy-load tapi decode cost tetap tinggi.
2. **No build pipeline**: Semua inline. Jika halaman berkembang, pertimbangkan pemisahan CSS/JS + minify.
3. **No automated tests**: Belum ada Playwright/axe CI. Manual keyboard test diperlukan setelah setiap perubahan galeri.
4. **Google Maps privacy**: Masih load langsung (lazy). Pertimbangkan click-to-load placeholder untuk GDPR/ePrivacy compliance.
5. **Unused images**: `kamar_depan_03_Watermarked.jpg`, `kamar_depan_04_Watermarked.jpg` masih di repo (3.6 MB). Belum dihapus karena mungkin diperlukan nanti.

### Deployment Notes

- Push ke `main` → auto-deploy ke Vercel
- Production: https://dijual-rumah-kamarasan-bandung.vercel.app/
- Repository homepage di GitHub perlu diupdate ke production URL (sekarang 404)

### Proposed Commit Message

```
feat: update listing to Rp650jt, remove furnished claims, fix gallery/a11y/seo

- Price Rp850jt -> Rp650jt (nego), remove all "full furnished" wording
- Add disclaimer: furniture in photos not included in sale
- Fix broken gallery indices by deriving lightbox data from DOM
- Convert gallery items & lightbox controls to <button> with ARIA
- Add dialog semantics, focus trap, focus management to lightbox
- Improve color contrast for WhatsApp buttons (WCAG AA)
- Add skip link, main landmark, focus-visible, reduced-motion support
- Fix mobile menu ARIA, mobile hero height, features grid overflow
- OG/Twitter images to absolute URLs, JSON-LD updated
- Remove dead CSS (transition:all, unused vars, dead scroll listener)
- Update sitemap lastmod, add README
```

### Related Files
- `index.html` — single source of truth (HTML + CSS + JS)
- `sitemap.xml` — search engine sitemap
- `robots.txt` — crawler directives
- `README.md` — this documentation