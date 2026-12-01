# NU MA NI — Brand Guidelines v1.0

> Last updated: 2026-11-30
> Status: Evaluation Draft (4 Visual Directions — Default Active: Direction A)

## Quick Reference

| Element | Value |
|---------|-------|
| Brand Name | NU MA NI |
| Tagline | Good Food, Happy Mood! |
| Primary Color | #E24A2B |
| Secondary Color | #F4B731 |
| Primary Font | Plus Jakarta Sans |
| Voice | Warm, Joyful, Honest, Appetizing |

---

## 1. Color Palette

> **Catatan Sistem Token:** Palet di bawah adalah **Direction A (Modern Playful & Warm)** sebagai default aktif yang disinkronkan langsung ke `assets/design-tokens.json` dan `assets/design-tokens.css`. Palet lengkap untuk keempat arah visual (A, B, C, D) tersedia di Bagian 1.1 untuk perbandingan langsung.

### Primary Colors

| Name | Hex | RGB | Usage |
|------|-----|-----|-------|
| Chili Persimmon | #E24A2B | rgb(226,74,43) | Logo utama, CTA, aksen hero, kemasan highlight |
| Chili Deep | #B9351A | rgb(185,53,26) | Hover state, teks aksen kontras tinggi di atas latar terang |

### Secondary Colors

| Name | Hex | RGB | Usage |
|------|-----|-----|-------|
| Golden Fry | #F4B731 | rgb(244,183,49) | Badge promo, uap logo, elemen ceria & fries highlight |
| Fresh Basil | #2E7D4F | rgb(46,125,79) | Badge Halal, status fresh/ready, konfirmasi sukses |

### Neutral Palette

| Name | Hex | RGB | Usage |
|------|-----|-----|-------|
| Background | #FFF8EE | rgb(255,248,238) | Latar utama hangat (Warm Steam Cream) |
| Surface | #F5E9D6 | rgb(245,233,214) | Kartu menu, panel sekunder (Toasted Oat) |
| Text Primary | #1F1A17 | rgb(31,26,23) | Wordmark, heading, body text utama (Charcoal Espresso) |
| Text Secondary | #635850 | rgb(99,88,80) | Deskripsi menu, caption, metadata |
| Border | #E6D7C3 | rgb(230,215,195) | Garis pemisah, border kartu, stroke halus |

### Semantic Colors

| State | Hex | Usage |
|-------|-----|-------|
| Success | #2E7D4F | Pesanan siap, sertifikasi Halal, stok tersedia |
| Warning | #D97706 | Stok menipis, antrean padat, promo segera berakhir |
| Error | #C81E1E | Menu habis, pembatalan, peringatan penting |
| Info | #2563EB | Info pengiriman Ojol, panduan pemesanan |

### Accessibility (WCAG 2.1)

Kontras terhadap latar **Warm Steam Cream (`#FFF8EE`)**:
- **Charcoal Espresso `#1F1A17`**: ~16.2:1 (**AAA**) — aman untuk seluruh body text dan heading.
- **Text Secondary `#635850`**: ~6.5:1 (**AA/AAA**) — aman untuk caption & deskripsi harga.
- **Chili Deep `#B9351A`**: ~5.3:1 (**AA**) — gunakan untuk teks aksen ukuran kecil.
- **Chili Persimmon `#E24A2B`**: ~3.8:1 (**AA Large**) — gunakan untuk tombol besar dengan teks putih bold (`#FFFFFF` di atas `#B9351A`/`#E24A2B` ≥ 3.8:1–5.5:1), headline besar, dan ikon.
- **Golden Fry `#F4B731`**: **Jangan gunakan sebagai teks di atas latar terang.** Selalu pasangkan teks `#1F1A17` (kontras ~10.4:1 **AAA**) di atas background `#F4B731`.

---

### 1.1 Perbandingan Palet 4 Arah Visual

| Arah Visual | Base / Background | Primary | Accent / Secondary | Dark Ink | Neutral Surface |
|---|---|---|---|---|---|
| **A — Modern Playful & Warm** | `#FFF8EE` Warm Steam Cream | `#E24A2B` Chili Persimmon | `#F4B731` Golden Fry | `#1F1A17` Charcoal Espresso | `#F5E9D6` Toasted Oat |
| **B — Modern Asian Minimalist** | `#F7F4EC` Rice Paper Ivory | `#1E4D3B` Deep Jade Matcha | `#C83E2B` Vermilion Stamp | `#171917` Sumi Ink | `#DDD5C5` Bamboo Sand |
| **C — Bold Street-Food Pop** | `#FAF7F0` Salt Paper White | `#FFB800` Crispy Amber | `#D92B2B` Sriracha Red | `#141414` Asphalt Black | `#EAE4D8` Street Kraft |
| **D — Premium Cozy Comfort** | `#F6EFE6` Warm Linen | `#2B1E19` Roasted Espresso | `#B85A3A` Toasted Terracotta & `#C99A49` Honey Brass | `#2B1E19` Roasted Espresso | `#E5D8C8` Almond Stone |

---

## 2. Typography

### Font Stack (Default — Direction A)

```css
--font-heading: 'Plus Jakarta Sans', system-ui, -apple-system, sans-serif;
--font-body: 'Plus Jakarta Sans', system-ui, -apple-system, sans-serif;
--font-mono: 'JetBrains Mono', 'IBM Plex Mono', monospace;
```

### Pairing Tipografi 4 Arah Visual

| Arah Visual | Display / Wordmark | Body / Menu Copy | Mono / Harga & Label | Karakter |
|---|---|---|---|---|
| **A — Modern Playful** | `Plus Jakarta Sans` (800 ExtraBold) | `Plus Jakarta Sans` (400–600) | `JetBrains Mono` | Bulat ramah, sangat jelas di layar HP & cetak menu |
| **B — Asian Minimalist** | `Space Grotesk` (600–700, tracking lebar) + `Cormorant Garamond` Italic | `Inter` / `Plus Jakarta Sans` | `IBM Plex Mono` | Arsitektural, tenang, editorial kontemporer |
| **C — Street-Food Pop** | `Bricolage Grotesque` (800 ExtraBold) | `Plus Jakarta Sans` (500–700) | `Space Mono` (Bold) | Tebal, ekspresif, kuat di poster & promo |
| **D — Premium Cozy** | `Fraunces` (600–700 Soft Serif) | `Plus Jakarta Sans` (400–500) | `IBM Plex Mono` | Hangat, berkelas, seperti buku menu bistro artisan |

### Type Scale

| Element | Size (Desktop) | Size (Mobile) | Weight | Line Height |
|---------|----------------|---------------|--------|-------------|
| H1 / Hero | 48px | 32px | 800 | 1.12 |
| H2 / Section | 36px | 26px | 700 | 1.2 |
| H3 / Card Title | 24px | 20px | 700 | 1.3 |
| Body | 16px | 15px | 400 | 1.55 |
| Menu Price | 16px | 15px | 700 | 1.2 |
| Small / Badge | 13px | 12px | 600 | 1.3 |

---

## 3. Logo Usage

### Variants & File Locations

Tersedia **8 opsi logo lengkap** di `assets/logos/` — terbagi menjadi **Seri 1 Original (`option-01` s/d `option-04`)** dan **Seri 2 Referensi Kuliner `@ref/` (`option-05` s/d `option-08`)**. Setiap folder opsi menyediakan 5 file berikut:

| Variant | File Name | Use Case |
|---------|-----------|----------|
| Primary Concept (Raster) | `logo-concept.{jpg,png}` | Presentasi, profil medsos, pratinjau cepat (1024×1024) |
| Full Horizontal (Vector) | `logo-full-horizontal.svg` | Spanduk booth, header website, banner Ojol, kop dokumen |
| Stacked (Vector) | `logo-stacked.svg` | Kemasan kotak dimsum, paperbag, avatar 1:1, stiker |
| Icon Only (Vector) | `logo-icon.svg` | Favicon, stiker segel kecil, watermark, stempel karet |
| Monochrome (Vector) | `logo-mono.svg` | Cetak 1 warna (kraft box, struk thermal POS, stempel tinta) |

### Clear Space
- Jarak aman minimum di sekeliling logo = **tinggi huruf `N`** pada wordmark `NU MA NI` (atau `1x` lebar segmen ikon).
- Tidak boleh ada teks, tepi potongan box, atau elemen promo yang masuk ke zona clear space.

### Minimum Size

| Context | Minimum Width | Catatan |
|---------|---------------|---------|
| Digital — Full Logo | 120px | Semua huruf & tagline tetap terbaca |
| Digital — Icon Only | 28px | Thumbnail aplikasi, favicon, badge |
| Print — Full Logo | 35mm | Kartu loyalitas, stiker box kecil |
| Print — Icon Only | 12mm | Stiker segel saus, stampel kraft |

### Absolute Don'ts
- ❌ Jangan memipihkan, menarik, atau mengubah rasio aspek logo.
- ❌ Jangan mengganti warna logo di luar palet resmi arah yang dipilih.
- ❌ Jangan menambahkan drop shadow tebal, efek 3D bevel, atau gradien pelangi pada logo.
- ❌ Jangan menghilangkan spasi antar suku kata (`NUMANI` pada logo resmi harus tetap terukur sebagai `NU MA NI`; pengecualian hanya untuk handle medsos `@numani.id` atau stempel melingkar).
- ❌ Jangan menaruh logo berwarna gelap di atas foto makanan yang gelap/ramai tanpa panel latar atau kontras memadai.

---

## 4. Photography & Art Direction

### Prinsip Foto Produk NU MA NI
1. **Hangat & Menggugah Selera:** Foto diambil sesaat setelah dimsum dikukus (terlihat *juicy* & sedikit uap) dan kentang baru diangkat (warna kuning keemasan renyah).
2. **Komposisi Bersih:** Hindari latar meja berantakan; gunakan alas sesuai arah visual (keramik hangat, batu/linen, kertas minyak grafis, atau stoneware gelap).
3. **Proporsi Jujur:** Jumlah isi porsi pada foto menu Ojol wajib sama persis dengan yang diterima pelanggan (misal 4 pcs atau 6 pcs) untuk menjaga rating ≥ 4.8.
4. **Hero Shot Wajib:** Setiap peluncuran harus memiliki minimal 1 foto *overhead flat-lay* kombinasi **Dimsum + Kentang Goreng + Chili Oil** untuk banner utama.

---

## 5. Voice & Tone

### Kepribadian Brand (Brand Personality)
| Trait | Kita Adalah (We Are) | Kita Bukan (We Are Not) |
|---|---|---|
| **Warm & Welcoming** | Ramah seperti teman yang merekomendasikan jajanan terenak | Kaku, formal berlebihan, seperti surat bank |
| **Joyful & Upbeat** | Ringan, positif, menyemangati mood harian | Berisik berlebihan, *cringe*, penuh huruf kapital & tanda seru palsu |
| **Honest & Appetizing** | Fokus ke rasa nyata (renyah, padat daging, hangat, pedas gurih) | Hiperbola kosong ("terlezat se-alam semesta") |
| **Reliable & Clean** | Peduli kerapian kemasan, segel aman, dan ketepatan pesanan | Asal-asalan atau defensif saat menerima masukan |

### Adaptasi Tone per Konteks
| Konteks | Pergeseran Tone | Contoh |
|---|---|---|
| **Instagram / TikTok** | Ceria, santai, relatable | *"Jam 3 sore mata mulai berat? Saatnya isi ulang mood pakai Dimsum Hangat + Crispy Fries NU MA NI."* |
| **Deskripsi Menu Ojol** | Singkat, menggugah selera, jelas isinya | *"4 pcs dimsum ayam udang padat daging, dikukus fresh + chili oil racikan khas. Hangat, gurih, bikin mood balik naik."* |
| **Stiker Kemasan** | Hangat, personal, *feel-good* | *"Disegel hangat khusus buat kamu. Good Food, Happy Mood!"* |
| **CS / Komplain Pelanggan** | Empatik, cepat tanggap, solutif | *"Halo Kak, maaf banget atas kendalanya ya. Boleh kirim foto pesanan & nomor order? Kami bantu bereskan hari ini juga."* |

---

## 6. Asset Sync & Maintenance

Dokumen ini menjadi sumber utama (*source of truth*) untuk design tokens proyek:
- `docs/brand-guidelines.md` → disinkronkan ke `assets/design-tokens.json` dan `assets/design-tokens.css` menggunakan skrip `sync-brand-to-tokens.cjs` dari skill `brand`.
- Setelah satu arah visual final dipilih (A, B, C, atau D), perbarui tabel *Quick Reference* & *Section 1* pada dokumen ini lalu jalankan ulang sinkronisasi token agar seluruh sistem digital (web, katalog menu, template promosi) otomatis mengikuti arah final.
