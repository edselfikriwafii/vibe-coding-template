# CLAUDE.md — Repo Template Vibe Coding

## Tentang Repo
Repo ini adalah "pabrik template", bukan aplikasi. Produk yang dikembangkan di sini adalah template setup project: [AI_INSTRUCTION.md](AI_INSTRUCTION.md), [PROJECT_BRIEF.md](PROJECT_BRIEF.md), [WORKFLOW.html](WORKFLOW.html), dan folder [skills/](skills/) (skill sub-project). Tujuannya menyempurnakan template agar setiap project baru yang di-generate Claude punya setup yang konsisten dan berkualitas.

## Tiga Pilar (setara Claude Projects)
- Instructions = file ini, dibaca otomatis tiap awal sesi.
- Memory = folder memory/ + MEMORY.md, menyimpan rationale desain template antar sesi.
- Files = [AI_INSTRUCTION.md](AI_INSTRUCTION.md), [PROJECT_BRIEF.md](PROJECT_BRIEF.md), [WORKFLOW.html](WORKFLOW.html), dan [skills/](skills/) sebagai sumber kebenaran template. Skill di skills/ adalah sumber; salinan aktif dipasang user ke ~/.claude/skills/ (lihat WORKFLOW.html). WORKFLOW.html sengaja HTML (dokumen visual untuk manusia, bukan dibaca AI untuk eksekusi).

## Aturan Auto-Update (inti repo ini)
Ketika sebuah perbaikan template disepakati dalam chat:
1. Langsung tulis perubahan ke file template terkait. Jangan biarkan improvement berhenti di chat saja.
2. Setelah menulis, ringkas perubahan dalam 1-2 kalimat di chat.
3. Jika perubahan menyangkut keputusan desain non-obvious (alasan, bukan sekadar isi), catat ke memory.
4. Jangan commit otomatis. Tunggu user minta commit.

## Workflow Tiap Sesi
- Baca MEMORY.md untuk konteks keputusan desain yang sudah ada.
- Jangan mengulang membahas keputusan yang sudah tercatat di memory; rujuk saja.
- Saat mengubah template, jaga konsistensi antara [AI_INSTRUCTION.md](AI_INSTRUCTION.md) dan [PROJECT_BRIEF.md](PROJECT_BRIEF.md). Keduanya harus saling cocok.

## Git
- Tiap kelompok perbaikan template = satu commit dengan pesan jelas (apa yang diperbaiki + kenapa).
- Git adalah changelog evolusi template. Riwayat inilah yang tidak dimiliki Claude Projects.
- Push hanya saat user minta.

## Prinsip Edit Template
- Perubahan bedah: sentuh hanya bagian yang relevan dengan perbaikan yang diminta.
- Jaga peran tiap file: [AI_INSTRUCTION.md](AI_INSTRUCTION.md) = instruksi teknis untuk Claude; [PROJECT_BRIEF.md](PROJECT_BRIEF.md) = form yang diisi user. Jangan campur peran keduanya.
- Bahasa template: Bahasa Indonesia.
- Saat mengusulkan perbaikan, jelaskan trade-off dan beri rekomendasi, jangan cuma daftar opsi.

## Format Komunikasi
- Tanpa emoji kecuali diminta. Tanpa em-dash (gunakan - atau kurung).
- Markdown link untuk referensi file, bukan backticks.
- Output ringkas, tanpa basa-basi pembuka/penutup.
