# Panduan Efek & Interaksi Website

Semua bisa dinyalakan/dimatikan dari dashboard: `admin.html` → **CTA & Kontak** →
kartu **Efek & Interaksi**. Pengaturan tersimpan di `content.json` pada objek `features`.

| Fitur | Kunci | Perilaku |
|---|---|---|
| Meja kerja | `features.deskEnabled` | 5 objek (foto, mug, map, kamera, sticky note) bisa digeser. Posisi di-clamp agar tidak keluar meja, menempel ke grid 12px saat dilepas, dan diingat per browser. |
| Efek nama | `features.nameHover` | Huruf bergeser sendiri saat kursor di atasnya; klik memicu gelombang huruf melompat (berguna di HP tanpa hover). |
| Tombol magnetik | `features.magneticButtons` | Tombol mengikuti kursor, isi tombol bergerak sedikit lebih jauh, ada kilau sapuan + ripple saat diklik. |
| Tekstur kertas | `features.paperTexture` | Butiran kertas halus pada latar krem. |
| Timeline perjalanan | `features.timelineJourney` | Garis progres + titik menyala per stasiun + chip tahun yang bergerak di sepanjang rel. |
| Bagian Catatan | `features.notesEnabled` | Menyembunyikan bagian, tautan navigasi, dan item command palette sekaligus. |

## Keyboard & aksesibilitas

- **Ctrl / ⌘ + K** — pencarian navigasi (toleran typo: "profl" → Profil, "kntak" → Kontak)
- **↑ ↓** pilih · **Enter** buka · **Esc** tutup
- Objek meja: fokus lalu **panah** menggeser, **Shift + panah** melangkah lebih jauh
- Tombol **"Rapikan meja"** mengembalikan semua objek
- Semua animasi dimatikan otomatis saat `prefers-reduced-motion: reduce`
- Objek meja memakai `role="button"`, `tabindex`, `aria-label`; palette memakai `role="dialog"` + `aria-modal` + `aria-activedescendant`; nama tetap terbaca utuh via teks `sr-only`

## Catatan teknis

- Hanya `transform`/`opacity` yang dianimasikan (chip tahun memakai `top`, jumlahnya satu elemen).
- Tidak ada library baru; GSAP yang sudah ada tetap dipakai.
- Posisi objek disimpan dalam format `{version:2, items:{...}}`; format lama tetap terbaca.
- Bagian Catatan masih berisi contoh generik — isi tulisan asli menyusul.
