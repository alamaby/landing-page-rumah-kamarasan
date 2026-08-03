# Listing Content Update Plan

Created: 2026-08-03

## Objective

Update konten listing di `index.html`: luas bangunan 71 → 75 m², hilangkan wording dobel, tambah fitur masjid Al Jabbar, daftar lokasi strategis dengan waktu tempuh, infrastruktur IndiHome + antena TV, dan keterangan panjang carport.

## Scope

- `index.html` — seluruh perubahan konten
- `sitemap.xml` — `lastmod` 2026-08-01 → 2026-08-03
- `PROJECT_MEMORY.md` — catatan perubahan

## Milestones

1. Update spesifikasi & metadata (luas bangunan 75)
2. Update fitur & infrastruktur
3. Update lokasi strategis
4. Update sitemap, plan file, memory, verifikasi

## Tasks

- [x] Ubah semua referensi `71` → `75` (meta description, OG, Twitter, JSON-LD `floorSize` + `Building Type`, hero `Tipe 75/92`, kartu Luas Bangunan 75 m²)
- [x] Hapus `<li>Rumah siap huni, tidak perlu renovasi</li>` (dobel dengan wording renovasi besar)
- [x] Fitur Dekat Masjid: tambah "dekat ke Masjid Raya Al Jabbar (17 menit)"
- [x] Lokasi Strategis: ganti daftar dengan 10 item + waktu tempuh; pertahankan RS Edelweiss dan Stasiun Kereta Gedebage
- [x] Infrastruktur Lengkap: tambah "layanan internet IndiHome, antena TV digital"
- [x] Carport: "1 Mobil, panjang 5 meter"
- [x] `sitemap.xml` `lastmod` → 2026-08-03
- [x] Verifikasi: `git diff --check`, `npx html-validate index.html`

## Risks

- Perubahan semua referensi `71` ke `75` mengubah label tipe properti (71/92 → 75/92) — sudah dikonfirmasi pengguna.
- Tidak ada automated tests; validasi terbatas html-validate + diff-check.

## Progress Log

- 2026-08-03 — Semua task selesai. `html-validate` bersih (0 error), `git diff --check` bersih. Hanya ada warning LF→CRLF di `index.html` (normal di Windows).

## Notes

Keputusan pengguna:
- Semua referensi `71` diubah ke `75` agar konsisten.
- Lokasi lama (RS Edelweiss, Stasiun Kereta Gedebage) dipertahankan di samping 10 lokasi baru.
