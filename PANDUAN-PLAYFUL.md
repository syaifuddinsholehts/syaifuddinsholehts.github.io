# Panduan Efek & Interaksi Website

Kelima referensi sudah diterapkan. Semua bisa **dinyalakan/dimatikan** dari dashboard
(`admin.html` → **CTA & Kontak** → kartu **Efek & Interaksi**), dan tersimpan di
`content.json` pada objek `features`.

| Fitur | Kunci di `content.json` | Yang dilakukan |
|---|---|---|
| Meja kerja bisa digeser | `features.deskEnabled` | Objek di hero (mug, map, kamera, sticky note) bisa di-drag / digeser dengan panah keyboard. Posisi diingat di browser. |
| Efek nama | `features.nameHover` | Huruf nama bergeser saat hover, garis stabilo menyala saat halaman dimuat. |
| Tombol magnetik | `features.magneticButtons` | Tombol utama sedikit mengikuti kursor (desktop saja). |
| Tekstur kertas | `features.paperTexture` | Latar krem diberi butiran kertas halus. |
| Timeline perjalanan | `features.timelineJourney` | Garis progres + titik menyala mengikuti scroll. |
| Bagian Catatan | `features.notesEnabled` | Menampilkan bagian "Catatan & Pemikiran". |

## Bagian Catatan

Diedit di `admin.html` → **Catatan**: label, judul, deskripsi, dan daftar catatan
(tanggal `YYYY-MM`, tag, judul, ringkasan, tautan). Kalau tautan dibiarkan `#`,
kartu menampilkan "Segera terbit" alih-alih tautan mati.

## Tombol pintas

- **Ctrl / ⌘ + K** — buka pencarian navigasi (command palette)
- **Esc** — tutup
- **↑ ↓** — pilih, **Enter** — buka
- Objek meja: fokus lalu **panah** untuk menggeser, **Shift + panah** lebih jauh
- **"Rapikan meja"** mengembalikan posisi objek ke semula

## Aksesibilitas

- Semua animasi dihormati lewat `prefers-reduced-motion` (transisi & animasi dimatikan).
- Objek meja punya `role="button"`, `tabindex="0"`, dan `aria-label`, serta bisa digeser via keyboard.
- Command palette memakai `role="dialog"` + `aria-modal` dan mendukung keyboard penuh.
- Teks judul asli tetap tersedia untuk pembaca layar (`sr-only`) meski huruf dipecah.

## Catatan teknis

- Hanya `transform` dan `opacity` yang dianimasikan (kecuali garis progres timeline).
- Tidak ada library baru; GSAP yang sudah ada tetap dipakai untuk reveal.
- Font tambahan: **Gochi Hand** (cadangan tulisan tangan) dimuat dari Google Fonts.
