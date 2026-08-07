---
name: subproject-init
description: Use when starting a content-heavy or design-exploration sub-project in an isolated folder. Triggers on "subproject init", "buat sub project", "/subproject-init", "mulai folder materi/konten", or when a feature needs editorial/design work isolated from the main codebase. Scaffolds a previewable, zero-build sub-project (editorial CLAUDE.md, THEME.md copy, on-theme HTML template) so Claude authors content and design without loading backend/frontend/database context.
---

# Sub-project Init

Tujuan: menyiapkan folder kerja terpisah untuk **menulis materi** dan/atau **prototyping desain**
sebuah fitur, tanpa memuat kode backend/frontend/database main project. Folder ini menghasilkan
**HTML mandiri yang bisa dipreview langsung di browser** (zero-build), dan HTML itu sekaligus jadi
spec konversi yang bersih saat diserahkan ke main project.

Jalankan skill ini di folder kosong/baru yang akan jadi sub-project.

## Kenapa folder terpisah

Iterasi editorial (apa yang ditulis, contoh, kedalaman, urutan) butuh banyak bolak-balik. Kalau
dilakukan di main project, tiap putaran ikut menyeret konteks kode -> mahal token, fokus buyar.
Folder terpisah dengan nol konteks engineering membuat iterasi mahal itu jadi murah.

## Langkah

### 1. Kumpulkan input (tanya bila belum diberikan)
- **Nama & tujuan fitur** (mis. "Panduan IELTS Writing Task 1").
- **THEME.md main project**: minta user menyalin filenya ke folder ini, atau memberi path absolutnya.
  Bila tidak ada, hentikan dan minta - tema wajib agar prototype on-theme sejak awal.
- **Content contract**: struktur data satu unit materi (mis. Modul = judul, level, sections[] dengan
  heading + body + contoh[] + tips[]). Bila belum ada, bantu user definisikan singkat dulu di sini.
- **Kosakata komponen yang sudah ada** (opsional, NAMA SAJA, jangan kodenya): mis.
  `Step, CriterionRow, TechniqueCard, ChipList, ModelAnswer, ExampleBox, StatCard, IconCard`.
  Bila main project sudah punya catatan komponen, minta daftarnya agar sub-project reuse nama.

### 2. Generate CLAUDE.md sub-project
Tulis `CLAUDE.md` di folder ini, isi placeholder `<...>` dari input langkah 1:

```
# CLAUDE.md — Sub-project: <fitur>

## Peran
Kamu penulis materi + prototyper desain untuk fitur "<fitur>". BUKAN engineer di sini.
Folder ini sengaja tanpa kode backend/frontend/database. Jangan minta, baca, atau buat kode itu.

## Output
- Prototype = HTML mandiri yang BISA DIPREVIEW langsung di browser (buka file, tanpa build).
- Satu blok <style> di atas; semua nilai = token THEME.md. TANPA inline style.
- Class semantik = kosakata komponen: <daftar komponen>. Pola visual baru = class baru bernama jelas.
- Materi mengikuti kontrak: <content contract>.

## Tema
Patuhi THEME.md (ada di folder ini). Warna/font/shadow retro flat/radius ambil dari sana.
Jangan mengarang nilai baru.

## Fokus
Bahas: isi materi, contoh, kedalaman penjelasan, urutan section, layout.
JANGAN bahas: state, API, database, routing - itu urusan main project.

## Handoff
Saat materi siap, jalankan /subproject-handoff.

## Format
Bahasa Indonesia. Tanpa emoji. Tanpa em-dash. Output ringkas.
```

### 3. Siapkan THEME.md
Pastikan `THEME.md` ada di folder (disalin user atau dari path yang diberikan). Bila user memberi
path, salin isinya ke `./THEME.md` agar sub-project mandiri.

### 4. Buat skeleton previewable
- Folder `prototype/`.
- File `prototype/_template.html`: dokumen HTML lengkap dengan satu blok `<style>` yang **digenerate
  dari THEME.md saat ini** (CSS variable = token THEME.md: warna, font DM Serif/DM Sans via Google
  Fonts, shadow retro flat, radius). Sertakan class semantik kosong untuk tiap nama di kosakata
  komponen (`.step`, `.card`, `.model`, `.chips`, dst) sehagai titik mulai. Tujuan: buka file ini di
  browser langsung tampil on-theme, dan token benar sejak awal (hindari drift).
- Folder `content/` (opsional, untuk catatan/draft teks).

### 5. Tutup
Beri tahu user, ringkas:
- Cara preview: buka `prototype/_template.html` (atau file prototype baru) di browser, refresh tiap edit.
- Aturan inti: tanpa inline style, class semantik = nama komponen, nilai dari THEME.md.
- Saat siap: jalankan `/subproject-handoff` untuk paket serah-terima ke main project.

## Yang MASUK vs TIDAK (jaga token minimal)

MASUK: THEME.md (token), content contract, CLAUDE.md editorial mini, nama kosakata komponen,
satu HTML referensi bila ada pola visual baru.

TIDAK: kode backend/API/database, implementasi komponen main project (cukup nama), PLANNING.md /
architecture.md main project, file .env / secrets apa pun.

## Aturan emas

- Sub-project tidak pernah memuat kode aplikasi. Kalau butuh tahu "bagaimana cara render di app",
  itu tanda batas terlampaui - kembalikan ke fokus konten/desain.
- Drift terhadap THEME.md (mis. shadow 5px vs 4px) akan dinormalkan di sisi main project saat konversi.
  Tetap usahakan pakai token THEME.md persis agar minim koreksi.
