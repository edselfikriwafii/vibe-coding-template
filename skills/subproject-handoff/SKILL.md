---
name: subproject-handoff
description: Use when a content/design sub-project is ready to hand its prototype back to the main project. Triggers on "subproject handoff", "/subproject-handoff", "serahkan ke main project", "materi sudah siap dikirim". Produces a single paste-ready package - a handoff prompt, the list of HTML/content files to attach, the new component classes introduced, and explicit conversion rules - so the main project rebuilds the feature theme-consistently with minimal tokens.
---

# Sub-project Handoff

Jalankan di dalam sub-project saat prototype HTML sudah siap. Skill ini TIDAK push, TIDAK build, dan
TIDAK menyentuh main project. Tugasnya hanya menghasilkan satu **paket serah-terima** yang user paste
ke sesi main project, beserta daftar file yang dilampirkan.

Prinsip: prototype HTML adalah sumber kebenaran KONTEN sekaligus SPEC VISUAL. Karena dibangun di atas
THEME.md main project, konversinya mekanis - main project menerjemahkan, bukan menafsirkan.

## Langkah

### 1. Pindai prototype
- Daftar semua file `prototype/*.html` (dan file `content/*` bila ada) yang akan dilampirkan.
- Ekstrak daftar **class semantik** yang dipakai di prototype (mis. `.step`, `.crit`, `.model`,
  `.chips`, `.card`, `.pill`, `.stat`, `.example`).

### 2. Hitung komponen baru
- Bandingkan class yang dipakai dengan **kosakata komponen yang sudah dikenal** (dari CLAUDE.md
  sub-project / yang user beri). Yang BELUM ada = komponen baru yang harus dibuat main project.
- Buat map `class -> nama komponen` (mis. `.step -> Step`, `.crit -> CriterionRow`, `.model -> ModelAnswer`).

### 3. Periksa kebersihan (peringatkan bila perlu)
- Bila masih ada `style="..."` inline di prototype, sebutkan ke user: idealnya dipindah ke class dulu
  agar handoff bersih, tapi tetap bisa lanjut (main project akan menormalkan).
- Bila ada nilai yang menyimpang dari THEME.md (shadow/padding/radius), catat - akan dinormalkan di main.

### 4. Cetak paket serah-terima
Tampilkan ke user blok ini, placeholder terisi:

```
Aku menyerahkan satu fitur berat-konten dari sub-project ke project ini.

Fitur: <nama fitur>
Halaman/route tujuan: <mis. /panduan/ielts-task1>
Lampiran: <daftar file .html> (+ <file konten> bila ada)

Prototype HTML ini adalah sumber kebenaran KONTEN sekaligus SPEC VISUAL,
sudah dibangun di atas THEME.md project ini.

JANGAN langsung coding. Lakukan urut:
1. Tambah step baru ke PLANNING.md (PROGRESS + DETAIL) sesuai bagian 8. Sebutkan nomornya.
2. Saat eksekusi step, konversi prototype dengan aturan:
   - CSS var -> token Tailwind THEME.md (var(--primary)->primary, var(--retro)->shadow-retro,
     DM Serif Display->font-serif, radius 8px->rounded-lg).
   - Pindahkan SEMUA inline style ke class; tanpa nilai arbitrer.
   - Normalkan deviasi piksel ke token THEME.md (jangan pertahankan drift sub-project).
   - Ekstrak class semantik berulang jadi komponen reusable: <map class -> nama komponen>.
   - Simpan materi sebagai data/MDX, jangan hardcode di JSX.
   - Komponen baru yang perlu dibuat: <daftar komponen baru>.
3. Verifikasi di browser sesuai bagian Test.
```

### 5. Tutup
Ingatkan user untuk **melampirkan file HTML (dan konten)** ke sesi main project bersama prompt di atas,
dan menjalankannya di sesi main project yang bersih (bukan di sub-project ini).

## Catatan
- Jangan menyalin isi prototype ke dalam prompt - cukup lampirkan filenya. Prompt hanya instruksi konversi.
- Bila tidak ada komponen baru (semua class sudah ada di kosakata), tulis "Komponen baru: tidak ada,
  reuse semua" - ini sinyal bagus bahwa vocabulary sudah konvergen.
