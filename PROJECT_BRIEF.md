Project Brief

Isi file ini sebelum memulai project baru, lalu berikan ke Claude bersama file AI_INSTRUCTIONS.md dengan perintah:
"Baca kedua file ini dan generate semua file setup untuk project saya"
Claude akan otomatis membuat:

CLAUDE.md — aturan dan cara kerja
PLANNING.md — roadmap step-by-step
THEME.md — panduan visual
.gitignore — perlindungan file rahasia (.env, references/, dll)
folder references/ — siap diisi gambar referensi visual

Untuk referensi visual, simpan gambar/screenshot ke folder references/ lalu tulis path-nya di bagian Tema Visual.
Folder references/ tidak akan di-push ke GitHub (sudah diatur otomatis di .gitignore).


Tentang Aplikasi
Nama aplikasi:
Deskripsi singkat (apa yang bisa dilakukan user di aplikasi ini):
Target pengguna (siapa yang akan memakai aplikasi ini):

Kebutuhan Aplikasi

Jawab pertanyaan di bawah sesuai kebutuhan — Claude akan memilih tech stack terbaik berdasarkan jawaban Anda dan menjelaskan pilihannya sebelum mulai coding.

Apakah aplikasi perlu menyimpan data pengguna? (riwayat, preferensi, konten yang dibuat user)
[ ] Ya
[ ] Tidak
Apakah aplikasi perlu sistem login / akun pengguna?
[ ] Ya
[ ] Tidak
Seberapa banyak pengguna yang diperkirakan?
[ ] Hanya saya sendiri / tim kecil (< 10 orang)
[ ] Puluhan hingga ratusan pengguna
[ ] Bisa ribuan pengguna atau lebih
Apakah aplikasi menggunakan AI?
[ ] Ya → sebutkan kegunaan AI di aplikasi ini: _______________
[ ] Tidak
Jika pakai AI, provider mana yang API key-nya Anda punya?
[ ] Claude (Anthropic)
[ ] Gemini (Google)
[ ] OpenAI
[ ] Tidak pakai AI
Di mana aplikasi akan diakses pengguna?
[ ] Web browser (laptop/desktop)
[ ] Web browser (mobile/hp)
[ ] Keduanya
Apakah aplikasi akan punya banyak materi/konten tertulis (kurikulum, panduan, artikel, materi belajar)?
[ ] Ya → fitur seperti ini paling efisien dikerjakan lewat sub-project terpisah
[ ] Tidak
Apakah ada kebutuhan khusus lain? (opsional, misal: upload file, pembayaran, notifikasi email):

Fitur Utama

Ceritakan perjalanan user dari pertama buka aplikasi sampai selesai menggunakannya.
Tulis seperti bercerita — tidak perlu istilah teknis. Claude akan mengekstrak fitur-fitur yang perlu dibuat dari cerita Anda.
Contoh:
"User membuka aplikasi, mendaftar akun, lalu memilih soal latihan dari daftar.
Setelah memilih soal, user menulis jawabannya di area teks yang tersedia.
Setelah selesai, user klik submit dan menunggu AI menilai tulisannya.
Hasil penilaian muncul lengkap dengan skor dan feedback.
User bisa melihat riwayat semua latihan yang pernah dilakukan di halaman dashboard."

Ceritakan alur aplikasi Anda:

Tema Visual

Ada dua cara mengisi bagian ini — pilih salah satu atau kombinasi keduanya:
Jalur 1 — Dari gambar referensi (direkomendasikan):
Simpan screenshot atau gambar inspirasi ke folder references/, lalu isi path-nya di bawah.
Claude akan membaca gambar tersebut dan mengekstrak warna, gaya, dan mood secara otomatis.
Bagian warna dan nuansa di bawah boleh dikosongkan.
Jalur 2 — Isi manual:
Kosongkan referensi visual, isi bagian warna dan nuansa secara manual.

Referensi visual (path ke gambar di folder references/, boleh lebih dari satu):

Mode tampilan:
[ ] Terang (light)
[ ] Gelap (dark)
[ ] Keduanya (ada toggle)
[ ] Sesuaikan dari gambar referensi
Warna utama (kosongkan jika pakai gambar referensi):

Nuansa / mood (kosongkan jika pakai gambar referensi):
[ ] Profesional & serius (seperti aplikasi bisnis)
[ ] Bersih & minimal (seperti Notion)
[ ] Ramah & santai (seperti aplikasi belajar)
[ ] Lainnya: _______________
Catatan tambahan tentang tampilan (opsional):


Preferensi Coding
Bahasa komentar di kode:
[ ] Bahasa Indonesia
[ ] English
Hal yang TIDAK boleh dilakukan Claude tanpa konfirmasi:

 Install package/library baru
 Ubah struktur database (schema)
 Hapus file yang sudah ada
 Push ke GitHub
 Lainnya: _______________

Preferensi lain (opsional):