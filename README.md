# Prompt Workspace

Prompt Workspace adalah pustaka prompt berbasis browser yang dirancang untuk menemukan, menyesuaikan, dan menggunakan prompt dengan cepat. Aplikasi berjalan sebagai satu halaman statis tanpa build step atau backend wajib.

## Fitur utama

- Workspace tiga area: navigasi, collection prompt, dan preview tetap di sisi kanan.
- Pencarian dan command palette melalui `Ctrl/Cmd + K`.
- Tiga mode tampilan: compact list, comfortable list, dan card grid.
- Variable composer otomatis untuk placeholder seperti `[TOPIK]`, `[NAMA]`, dan `[TONE]`.
- Quick capture drawer untuk membuat dan mengedit prompt tanpa meninggalkan daftar.
- Favorites, recently used, frequently used, usage count, dan trash.
- Drag-and-drop prompt ke collection lain dengan opsi Undo.
- Version history lokal hingga 10 versi untuk setiap prompt.
- Copy feedback langsung dan pembaruan statistik pemakaian.
- Import/export JSON dan sinkronisasi opsional melalui private GitHub Gist.
- Layout responsif dengan bottom navigation, full-screen preview, dan bottom-sheet editor di mobile.
- Dukungan keyboard, focus state, `prefers-reduced-motion`, serta opsi reduced motion manual.
- Lima tema warna tersimpan: Midnight, Aurora, Ocean, Ember, dan Paper.
- Animated ambient background dan cursor glow dengan click sparks yang dapat dimatikan dari Settings.
- Web icon lengkap untuk favicon, Apple touch icon, dan ukuran aplikasi 192/512 px.

## Menjalankan aplikasi

Tidak ada dependency yang perlu dipasang. Buka `index.html` langsung di browser, atau jalankan server statis lokal:

```bash
python -m http.server 8000
```

Lalu buka `http://localhost:8000`.

## Shortcut

| Shortcut | Aksi |
| --- | --- |
| `Ctrl/Cmd + K` | Membuka command palette |
| `Ctrl/Cmd + N` | Membuat prompt baru |
| `Esc` | Menutup palette, drawer, modal, atau preview mobile |
| `↑` / `↓` | Memilih item di command palette |
| `Enter` | Menjalankan item terpilih |

## Format data

Data disimpan di `localStorage` dengan key `pl_data_v2` agar tetap kompatibel dengan versi sebelumnya. Struktur utamanya terdiri dari:

- `masters`: daftar collection.
- `subs`: daftar prompt dan metadata seperti tags, favorite, usage count, last used, trash, serta version history.

Backup JSON dapat dibuat atau dipulihkan dari menu **Settings**.

## Sinkronisasi GitHub Gist

Sinkronisasi bersifat opsional; aplikasi tetap dapat digunakan sepenuhnya secara lokal.

1. Buat GitHub personal access token classic dengan scope `gist`.
2. Buka **Settings**.
3. Masukkan token, lalu pilih **Connect / sync**.
4. Aplikasi akan mencari atau membuat private Gist bernama `prompt-library.json`.

Token dan Gist ID hanya disimpan di browser. Jangan membagikan token atau memasukkannya ke source code.

## Struktur proyek

```text
prompt2/
├── assets/             # Favicon dan web app icons
├── index.html          # UI, style, dan logika aplikasi
├── manifest.webmanifest # Metadata web app dan icon sizes
├── README.md           # Dokumentasi proyek
└── UI_UX_PROPOSAL.md   # Arah desain dan workflow
```

## Catatan kompatibilitas

Data lama dengan struktur `masters` dan `subs` dimigrasikan otomatis saat dibaca. Field baru seperti `favorite`, `usageCount`, `lastUsedAt`, `updatedAt`, `versions`, dan `trashedAt` akan diberi nilai awal tanpa menghapus konten lama.
