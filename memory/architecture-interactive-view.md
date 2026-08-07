---
name: architecture-interactive-view
description: Kenapa architecture tetap markdown + viewer HTML interaktif digenerate on-demand lewat skill, bukan HTML murni atau dual hand-maintained.
metadata:
  type: project
---

# Architecture View Interaktif

Ditambahkan saat user minta dokumentasi struktur (terutama struktur data) lebih mudah dipahami orang
awam. Pertanyaan asli: apakah docs/architecture.md sebaiknya HTML saja? Keputusan: tidak. Empat hal
non-obvious:

## 1. architecture.md tetap markdown karena dual-audience
Beda dari [WORKFLOW.html](../WORKFLOW.html) yang murni manusia (AI tak pernah membacanya untuk
eksekusi), architecture.md DIBACA AI saat butuh konteks hubungan antar file dan DIUPDATE AI tiap step.
HTML murni = lebih boros token tiap dibaca dan edit bedah jadi rawan. Maka markdown wajib dipertahankan
sebagai sumber kebenaran. Lihat [[subproject-content-workflow]] soal prinsip token-minimal yang sama.

## 2. Masalahnya rendering, bukan format
Markdown + Mermaid sudah menghasilkan diagram kotak-panah dan ER diagram. Yang hilang cuma: kalau .md
dibuka mentah, user awam lihat kode Mermaid, bukan gambar. Jadi solusi diarahkan ke cara me-render,
bukan ganti format.

## 3. HTML viewer = turunan disposable, digenerate on-demand lewat skill
docs/architecture.html digenerate ulang UTUH dari architecture.md tiap /architecture-view dipanggil,
lalu di-gitignore. Karena wholesale (tak pernah diedit tangan), tidak ada drift dan tidak ada beban
per-step. Ditolak: (a) HTML murni dirawat tiap step, (b) dua file md+html dirawat tangan paralel - dua
duanya melahirkan drift / dobel kerja. Prosedur dikemas SKILL (lazy-loaded) supaya biaya token per-sesi
nyaris nol, konsisten dengan keputusan skill di [[subproject-content-workflow]].

## 4. Inline-embed, bukan fetch, demi double-click tanpa server
User awam cukup double-click file. Viewer yang fetch('architecture.md') kena blokir CORS di file://.
Maka isi markdown DITANAM inline di dalam <script type="text/markdown">, Mermaid + marked dari CDN.
Self-contained, jalan tanpa server lokal.

## Tambahan: ER diagram diberi kalimat plain-language
Tiap tabel di ER diagram wajib satu kalimat ("menyimpan apa, terhubung ke mana"). Menaikkan pemahaman
awam jauh lebih murah daripada menambah interaktivitas - berlaku di markdown maupun viewer.

Lihat juga: [AI_INSTRUCTION.md](../AI_INSTRUCTION.md) bagian 3, skills/architecture-view/SKILL.md.
