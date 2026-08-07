---
name: subproject-content-workflow
description: Rationale workflow sub-project untuk fitur berat-konten - format previewable, pengemasan skill, dan kosakata komponen.
metadata:
  type: project
---

# Workflow Sub-Project untuk Fitur Berat-Konten

Ditambahkan saat memperluas template agar mendukung fitur yang berat di konten/materi atau perlu
eksplorasi desain (mis. modul teori di aplikasi belajar). Empat keputusan non-obvious:

## 1. Sub-project menulis HTML previewable, BUKAN MDX
Pertimbangan awal condong ke MDX (konten terpisah dari presentasi, reuse maksimal). Ditolak karena
user mensyaratkan output **bisa dipreview di dalam sub-project**. MDX butuh build/renderer untuk
preview; HTML mandiri bisa dibuka langsung di browser tanpa node_modules. Previewability di folder
zero-build mengalahkan keuntungan abstraksi MDX. Konversi ke komponen/MDX dipindah ke sisi MAIN
project, bukan sub-project.

## 2. Prosedur dikemas sebagai skill, bukan ditaruh di CLAUDE.md
Fokus user: token minimal. Skill bersifat lazy-loaded - instruksi verbose hanya termuat saat
`/subproject-init` atau `/subproject-handoff` dipanggil, jadi biaya token per-sesi nyaris nol.
Kalau ditaruh di CLAUDE.md, biayanya dibayar tiap awal sesi dan menekan budget 150 baris.

## 3. Class semantik di HTML = kosakata komponen (konvergen antar fitur)
HTML handoff memakai class semantik (`.step`, `.model`, `.crit`) yang dipetakan 1:1 ke nama komponen
React di main project. Efeknya: main project menerjemahkan, bukan menafsirkan. Seiring waktu kosakata
konvergen - sub-project berhenti menemukan ulang pola yang sama, main project tinggal mengisi materi
baru ke komponen yang sudah ada. Inline style dilarang justru karena merusak pemetaan class->komponen.

## 4. Content contract didefinisikan dulu di main project sebelum authoring
Struktur data satu unit materi (mis. Modul = judul, level, sections[]...) disepakati lebih dulu di
main project. Inilah jembatan antara kedua project: sub-project mengisi materi mengikuti struktur ini,
main project membangun rendering untuk struktur ini, tanpa perlu saling membaca isi.

## Drift THEME.md
Sub-project bisa menyimpang tipis dari THEME.md (mis. shadow 5px vs 4px, padding 26/28 vs p-6).
Diterima, dengan mitigasi: blok `<style>` digenerate dari THEME.md saat init, dan aturan handoff
mewajibkan normalisasi ke token THEME.md saat konversi di main. Jangan pertahankan drift piksel.

Lihat juga: [WORKFLOW.html](../WORKFLOW.html), [AI_INSTRUCTION.md](../AI_INSTRUCTION.md) bagian 8.
