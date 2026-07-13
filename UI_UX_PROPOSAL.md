# Prompt Workspace — UI/UX & Motion Proposal

Dokumen ini berisi usulan pengembangan UI, animasi, dan workflow untuk **Prompt Library** agar menjadi workspace yang rich, compact, smooth, dan mudah digunakan.

## Ringkasan Kondisi Saat Ini

Fondasi aplikasi sudah cukup baik:

- Prompt dikelompokkan dalam Master Prompt.
- Tersedia pencarian dan filter tag.
- Prompt dapat disalin dan diedit.
- Data dapat disinkronkan melalui GitHub Gist.
- Tersedia import dan export JSON.

Masalah utamanya bukan kekurangan fitur, tetapi pengalaman penggunaan masih terasa seperti daftar accordion. Sidebar dan tab atas juga memiliki fungsi yang hampir sama. Pengembangan berikutnya sebaiknya berfokus pada kecepatan menemukan, menyesuaikan, dan menggunakan prompt.

## Konsep Utama: Prompt Workspace

Gunakan layout tiga area yang ringkas:

```text
┌──────────────────────────────────────────────────────────────┐
│ Logo   Search / Command Bar                 Sync   + New     │
├────────────┬───────────────────────────────┬─────────────────┤
│ Library    │ Prompt Collection             │ Prompt Preview  │
│            │                               │                 │
│ All        │ [Card] [Card] [Card]          │ Judul           │
│ Favorites  │ [Card] [Card] [Card]          │ Tags / Model    │
│ Recent     │                               │                 │
│────────────│ atau Compact List             │ Prompt          │
│ Writing    │                               │ Variables       │
│ Coding     │                               │                 │
│ Business   │                               │ Copy / Edit     │
└────────────┴───────────────────────────────┴─────────────────┘
```

## 1. Sidebar yang Lebih Berguna

Hilangkan duplikasi antara sidebar dan tab atas. Jadikan sidebar sebagai pusat navigasi:

- All Prompts
- Favorites
- Recently Used
- Frequently Used
- Master Prompt collections
- Tags
- Trash

Tambahkan tombol collapse agar area daftar menjadi lebih luas. Collection dapat menggunakan warna aksen tipis tanpa memberikan warna penuh pada seluruh elemen.

## 2. Command Bar sebagai Pusat Workflow

Ubah search bar menjadi command bar:

```text
Search prompts, tags, models...                 Ctrl K
```

Command bar dapat digunakan untuk:

- Mencari prompt secara fuzzy.
- Menambahkan prompt baru.
- Membuka collection.
- Memfilter model.
- Menampilkan recently used.
- Menjalankan perintah seperti `New Prompt`, `Sync`, dan `Export`.

Saat `Ctrl/Cmd + K` ditekan, command palette muncul dari atas dengan animasi lembut.

## 3. Prompt Cards yang Compact

Ganti accordion besar bertingkat dengan prompt card ringkas yang berisi:

- Judul
- Deskripsi satu baris
- Model atau platform
- Maksimal dua tag
- Waktu terakhir digunakan
- Tombol favorite
- Tombol quick copy

Saat hover, card menampilkan action tambahan tanpa memenuhi tampilan dengan banyak tombol.

Sediakan tiga pilihan tampilan:

- Compact list
- Comfortable list
- Card grid

Preferensi tampilan disimpan di browser.

## 4. Preview Panel di Sisi Kanan

Ketika prompt dipilih, tampilkan prompt pada panel kanan tanpa membuka accordion panjang. Panel berisi:

- Judul dan metadata
- Isi prompt
- Variabel yang perlu diisi
- Catatan penggunaan
- Copy
- Edit
- Duplicate
- Favorite
- Riwayat versi

Panel dapat ditutup atau diperbesar menjadi focus mode. Pendekatan ini mempertahankan posisi pengguna di daftar prompt.

## Workflow Utama

### Prompt Variable Composer

Aplikasi otomatis mengenali placeholder seperti:

```text
[TOPIK]
[NAMA]
[TONE]
[JUMLAH KATA]
```

Ketika prompt dibuka, UI menghasilkan form otomatis:

```text
Topik       [________________]
Nama        [________________]
Tone        [Formal        ▼]
Jumlah kata [800____________]
```

Hasil prompt diperbarui secara langsung. Pengguna dapat memilih:

- Copy Result
- Copy Original
- Reset Variables

Fitur ini menjadi pembeda utama antara Prompt Workspace dan prompt library biasa.

### Quick Capture

Tombol `+ New` membuka editor kecil dari sisi kanan, bukan modal besar. Field awal hanya:

- Judul
- Prompt

Category, tags, model, dan notes ditempatkan di bagian **More details**. Pengguna tetap dapat menyimpan prompt dengan cepat.

### Favorites, Recent, dan Usage Count

Setiap kali prompt disalin:

- `lastUsedAt` diperbarui.
- `usageCount` bertambah.
- Prompt masuk ke Recently Used.
- Prompt populer otomatis muncul di Frequently Used.

Dengan demikian, dashboard disusun berdasarkan aktivitas nyata, bukan hanya jumlah prompt.

### Drag-and-Drop Organization

Prompt dapat dipindahkan ke collection lain menggunakan drag-and-drop.

Interaksi yang disarankan:

- Drag preview transparan.
- Placeholder pada posisi tujuan.
- Collection memberikan highlight ketika menjadi target.
- Undo toast setelah pemindahan.
- Collection dapat diurutkan ulang di sidebar.

### Version History

Saat prompt diedit, versi sebelumnya disimpan secara lokal:

- Melihat perubahan.
- Restore versi lama.
- Membandingkan dua versi.
- Membatasi jumlah versi agar ukuran data tetap ringan.

## Motion System

Animasi harus terasa premium tetapi tidak mengganggu produktivitas.

### Page Entrance

- Topbar fade turun: sekitar 180 ms.
- Sidebar fade dari kiri: sekitar 220 ms.
- Card muncul staggered dengan selisih 25–35 ms.
- Preview panel muncul setelah daftar siap.

Interaksi rutin sebaiknya tidak menggunakan animasi lebih dari sekitar 400 ms.

### Card Interaction

Ketika card dipilih:

- Border glow tipis bergerak menuju card.
- Card aktif sedikit naik dan melebar.
- Konten preview menggunakan crossfade.
- Gunakan shared-element transition antara judul card dan judul preview jika didukung.

### Copy Animation

Ketika tombol Copy ditekan:

1. Icon copy berubah menjadi check.
2. Background tombol berubah dari accent menjadi hijau.
3. Teks berubah menjadi `Copied`.
4. Tombol kembali normal setelah sekitar dua detik.

Toast tambahan tidak diperlukan untuk setiap copy karena perubahan tombol sudah memberikan feedback yang cukup.

### Modal dan Drawer

- Editor masuk dari kanan sebagai drawer.
- Overlay menggunakan blur.
- Drawer memakai spring ringan tanpa pantulan berlebihan.
- Saat ditutup, drawer mengikuti arah gerakan masuk.
- Pada mobile, drawer berubah menjadi bottom sheet.

### Filtering dan Sorting

Ketika filter berubah:

- Card yang tidak sesuai mengecil dan memudar.
- Card tersisa berpindah posisi menggunakan FLIP animation.
- Empty state masuk melalui fade dan scale lembut.

### Sync Animation

Status sinkronisasi harus informatif:

- **Saved:** centang hijau yang tenang.
- **Syncing:** gradient bergerak pada garis tipis.
- **Offline:** cloud outline.
- **Error:** indikator merah dengan tombol retry.

Hindari pulse tanpa henti ketika aplikasi sedang tidak melakukan proses.

## Visual Direction: Midnight Editorial Workspace

- Background menggunakan charcoal gelap, bukan hitam murni.
- Surface sedikit lebih terang dengan border tipis.
- Accent utama menggunakan electric indigo atau violet.
- Hijau hanya digunakan untuk success.
- Merah hanya digunakan untuk destructive action.
- Font UI menggunakan `DM Sans`.
- Font prompt dan code menggunakan `DM Mono`.
- `Playfair Display` hanya digunakan untuk heading besar atau empty state.

Glass effect sebaiknya digunakan pada topbar, command palette, dan drawer. Hindari penggunaan glass pada semua card agar tampilan tidak terlalu ramai.

## Mobile Workflow

Pada layar kecil:

- Sidebar berubah menjadi navigation drawer.
- Preview menjadi halaman penuh.
- Editor menjadi bottom sheet.
- Gunakan bottom navigation: Library, Recent, Favorites, dan New.
- Long press pada prompt membuka quick actions.
- Swipe kanan untuk favorite.
- Swipe kiri untuk archive.

## Accessibility dan Performance

- Hormati `prefers-reduced-motion`.
- Sediakan opsi Reduced Motion pada settings.
- Gunakan animasi transform dan opacity agar tetap ringan.
- Jangan menjalankan banyak animasi infinite secara bersamaan.
- Semua action utama harus dapat digunakan dengan keyboard.
- Focus state harus terlihat jelas.
- Pastikan kontras teks dan tombol memenuhi standar aksesibilitas.
- Gunakan skeleton hanya saat memang menunggu data, bukan sebagai dekorasi.

## Tahapan Implementasi

### Tahap 1 — Struktur dan Workflow

- Sidebar baru.
- Hilangkan tab yang duplikat.
- Compact prompt cards.
- Preview panel kanan.
- Favorite, recent, dan usage count.
- Responsive mobile navigation.

### Tahap 2 — Rich Interaction

- Variable composer.
- Command palette.
- Quick capture drawer.
- Smooth filter dan reorder animation.
- Drag-and-drop collection.

### Tahap 3 — Premium Polish

- Version history.
- Keyboard shortcuts.
- View density settings.
- Skeleton loading dan sync states.
- Reduced-motion mode.
- Light theme yang konsisten.

## Prioritas Rekomendasi

Tiga fitur yang paling berdampak:

1. **Preview panel** — menjaga pengguna tetap berada dalam konteks daftar.
2. **Variable composer** — mempercepat penyesuaian dan penggunaan prompt.
3. **Command palette** — mempercepat seluruh navigasi dan workflow.

Kombinasi ketiganya akan mengubah aplikasi dari tempat menyimpan prompt menjadi workspace untuk menemukan, menyesuaikan, dan menggunakan prompt dengan cepat.
