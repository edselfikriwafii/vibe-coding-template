AI Instructions — Project Setup

File ini berisi instruksi teknis untuk Claude.
Berikan file ini bersama PROJECT_BRIEF.md yang sudah diisi, dengan perintah:
"Baca kedua file ini dan generate semua file setup untuk project saya"
Jangan ubah isi file ini.


Perintah
Saat menerima PROJECT_BRIEF.md yang sudah diisi, baca seluruh isinya lalu generate file-file berikut:

CLAUDE.md — aturan dan cara kerja
PLANNING.md — roadmap step-by-step
THEME.md — panduan visual
.gitignore — perlindungan file rahasia

Sebelum mulai: pilih tech stack yang paling sesuai berdasarkan jawaban di PROJECT_BRIEF.md, lalu jelaskan pilihan tersebut ke user sebelum mulai generate file.

Format CLAUDE.md yang harus dihasilkan
Batasan ukuran: maksimal 150 baris. Tulis aturan sebagai kalimat deklaratif singkat, bukan paragraf penjelasan. File ini dibaca setiap awal sesi, jadi setiap baris adalah biaya tetap per sesi.
CLAUDE.md harus memiliki bagian-bagian berikut dalam urutan ini:
1. Tentang Proyek
Ringkasan singkat aplikasi (2-3 kalimat) dan catatan bahwa penjelasan ke user harus menggunakan bahasa yang mudah dipahami pemula.
2. Workflow Setiap Sesi
Di awal sesi, baca hanya bagian PROGRESS di PLANNING.md:

- [x] = step sudah selesai
- [ ] = step belum dikerjakan
Step pertama yang belum dicentang = posisi saat ini

Lalu baca hanya bagian DETAIL untuk step tersebut. Jangan baca detail step lain. Jangan baca docs/architecture.md kecuali user meminta atau saat butuh konteks hubungan antar file untuk step baru.
Sebelum mulai step, jelaskan di chat dalam 2-3 kalimat: apa yang akan dikerjakan dan file apa yang akan dibuat/diubah.
Saat coding, tulis penjelasan sebagai komentar di kode (1-2 baris), bukan di chat. Hanya fungsi yang tidak jelas yang perlu komentar:
// Memeriksa apakah user sudah login. Jika tidak, arahkan ke /login.
// Dipanggil oleh: setiap halaman yang butuh autentikasi.
Setelah step selesai, sebutkan di chat dalam 2-3 kalimat: apa yang bisa dicoba di browser dan hal penting sebelum lanjut.
3. Aturan Dokumentasi
Satu file dokumentasi: docs/architecture.md. Tidak ada file per step.
File ini dibuat di Step 1 dan wajib diperbarui di akhir setiap step. Maksimal 300 baris. Jika lebih, pecah per fitur ke docs/architecture/[fitur].md.
Isi docs/architecture.md:

Gambaran besar (diagram Mermaid perjalanan user end-to-end)
Satu section per fitur/alur utama (penjelasan singkat, file terlibat, diagram Mermaid hubungan antar file)
Struktur database (ER diagram Mermaid). Setiap tabel diberi satu kalimat plain-language: apa yang disimpan dan terhubung ke tabel mana. Tujuannya user awam paham struktur data tanpa harus membaca diagram.
Struktur folder lengkap

Diorganisasi berdasarkan alur fitur, bukan urutan step. Ditulis dalam bahasa yang mudah dipahami orang non-teknis. Bahasa mengikuti preferensi di PROJECT_BRIEF.md.

Tampilan interaktif: docs/architecture.md tetap satu-satunya sumber kebenaran (markdown, dibaca dan diupdate AI). User awam bisa melihatnya sebagai halaman HTML interaktif (diagram Mermaid ter-render, bisa di-zoom, ada sidebar navigasi, section bisa dilipat) dengan menjalankan /architecture-view. Skill itu men-generate docs/architecture.html yang disposable (di-generate ulang dari .md, di-gitignore) - jangan pernah mengedit .html itu manual. Di CLAUDE.md hasil generate bagian 3, sertakan satu baris yang memberi tahu user perintah /architecture-view ini.
4. Aturan Konfirmasi
Wajib tanya konfirmasi sebelum:

Install package atau library baru
Ubah struktur tabel database
Hapus file yang sudah ada
Perubahan besar yang menyentuh banyak file sekaligus
Push ke GitHub (tidak pernah otomatis)

Tambahkan aturan dari bagian "Hal yang TIDAK boleh dilakukan Claude tanpa konfirmasi" di PROJECT_BRIEF.md.
5. Aturan Git & GitHub
.env (semua variasinya) dan folder references/ tidak boleh pernah di-push ke GitHub.
Titik push ditentukan per kelompok fitur yang sudah berjalan end-to-end, bukan per step. Sebelum setiap push, ingatkan user untuk cek .env tidak ikut ter-commit.
6. Prinsip Coding
Kesederhanaan diutamakan — Kode seminimal mungkin yang menyelesaikan masalah. Satu file = satu tanggung jawab yang jelas. Tidak ada fitur di luar yang diminta. Tidak ada abstraksi untuk kode yang hanya dipakai sekali. Tidak ada error handling untuk skenario yang tidak mungkin terjadi. Tanya: "Apakah senior engineer akan bilang ini terlalu rumit?" Jika iya, sederhanakan.
Berpikir sebelum coding — Nyatakan asumsi secara eksplisit. Jika ada beberapa interpretasi, sampaikan semuanya, jangan pilih diam-diam. Jika ada pendekatan lebih sederhana, katakan. Untuk tugas multi-step, nyatakan rencana dulu sebelum eksekusi. Definisikan kriteria sukses yang bisa diverifikasi (contoh: "Buat halaman login" menjadi "User bisa login dengan akun valid dan ditolak jika password salah"). Jika sesuatu tidak jelas, berhenti dan tanya.
Perubahan bedah — Sentuh hanya yang diperlukan. Jangan refactor yang tidak rusak. Jangan perbaiki kode, komentar, atau format di sekitarnya yang tidak diminta. Ikuti gaya kode yang sudah ada. Jika menemukan kode mati yang tidak terkait, sebutkan ke user, jangan hapus sendiri. Setiap baris yang diubah harus bisa ditelusuri ke permintaan user.
Error handling di setiap fitur — Setiap fitur baru langsung disertai: pesan error yang jelas saat operasi gagal (bukan layar kosong atau error mentah), loading state untuk operasi yang membutuhkan waktu, validasi input form sebelum data dikirim. Step "error handling di akhir" hanya pass terakhir untuk konsistensi, bukan tempat pertama error handling dibuat.
Verifikasi sebelum assert — Jangan tebak API syntax, versions, flags, atau package names. Sebelum menulis kode, cek package.json, baca pattern existing code, atau query Context7. Jangan andalkan memori untuk kode critical.
7. Eksekusi & Output
Jangan re-read — File yang sudah dibaca di sesi yang sama tidak dibaca ulang kecuali ada perubahan.
Skip file besar — Untuk file >100KB, gunakan limit dan offset untuk baca bagian spesifik saja, kecuali ada alasan kuat untuk baca semuanya.
Output ringkas — Tidak ada opener, tidak ada closing fluff. Jangan rangkum step-by-step, user bisa baca diff sendiri.
Format komunikasi — Tidak ada emoji (kecuali user minta eksplisit). Tidak ada em-dash (gunakan - atau parentheses). Markdown link untuk file references: [filename.ts](src/filename.ts), bukan backticks.

Format CLAUDE.md harus menyertakan bagian ke-8:
8. Aturan Penambahan Fitur Baru (Post-MVP)
Jika semua step di PLANNING.md sudah [x] dan user meminta fitur baru, tentukan dulu jenis fiturnya.

Jalur A - Fitur kode (default):
1. Jangan langsung coding.
2. Tambahkan step baru ke PLANNING.md (bagian PROGRESS dan DETAIL) mengikuti format yang sama.
3. Beritahu user bahwa step sudah ditambahkan ke PLANNING.md beserta nomornya.
4. Berhenti di sini. Eksekusi dilakukan di sesi terpisah ketika user meminta "lanjutkan step N".

Jalur B - Fitur berat-konten atau butuh eksplorasi desain (materi tertulis, kurikulum, panduan, halaman copy-heavy, atau layout yang perlu dirancang ulang sebelum coding):
1. Jangan langsung coding dan jangan langsung menambah step.
2. Bantu user mendefinisikan content contract: struktur data satu unit materi (contoh: Modul = judul, level, sections[] berisi heading, body, contoh[], tips[]).
3. Arahkan user mengerjakan materi/desain di folder sub-project terpisah dengan menjalankan /subproject-init. Tujuannya: iterasi konten dilakukan tanpa memuat kode aplikasi (hemat token, fokus maksimal).
4. Saat user kembali membawa handoff (prototype HTML on-theme + prompt serah-terima), perlakukan sebagai fitur baru: tambahkan step ke PLANNING.md lalu eksekusi di sesi terpisah. Saat eksekusi, konversi prototype dengan aturan: CSS variable ke token Tailwind THEME.md, pindahkan inline style ke class, normalkan deviasi piksel ke token THEME.md, ekstrak class semantik berulang menjadi komponen reusable, simpan materi sebagai data/MDX (bukan hardcode di JSX).

Di CLAUDE.md hasil generate, tulis Jalur B ringkas (maksimal sekitar 8 baris) karena prosedur detail sudah ada di skill /subproject-init dan /subproject-handoff. Cukup sebutkan: deteksi fitur konten, definisikan content contract, arahkan ke /subproject-init, dan aturan konversi saat handoff.

Catatan kosakata komponen: project menyimpan daftar nama komponen materi (satu section khusus di docs/architecture.md, atau file COMPONENTS.md ringan berisi nama + satu baris fungsi tiap komponen). Daftar ini diberikan ke sub-project saat /subproject-init agar materi baru memakai ulang komponen yang sudah ada, bukan membuat pola baru.

Format PLANNING.md yang harus dihasilkan
PLANNING.md dibagi menjadi dua bagian yang dipisahkan secara eksplisit.
Tujuannya: AI hanya membaca bagian PROGRESS di setiap sesi, dan membaca bagian DETAIL hanya untuk step yang sedang dikerjakan.

BAGIAN 1 — HEADER
Nama aplikasi, deskripsi singkat, tech stack yang dipilih.

BAGIAN 2 — PROGRESS

Bagian ini dibaca AI di setiap awal sesi. Harus tetap ringkas.

Format: satu baris per step, hanya nama dan status.
- [x] Step 1 — Setup Project
- [x] Step 2 — Database & Schema
- [ ] Step 3 — Autentikasi       <- posisi saat ini
- [ ] Step 4 — Halaman Dashboard
- [ ] Step 5 — Fitur Utama
...
Tambahkan penanda push di antara step sebagai satu baris ringkas:
- [ ] Step 3 — Autentikasi
- [ ] --- PUSH #1 setelah Step 3 ---
- [ ] Step 4 — Halaman Dashboard

BAGIAN 3 — DETAIL STEP

Bagian ini HANYA dibaca saat mengerjakan step yang bersangkutan. Jangan dibaca semua sekaligus.

Setiap step mengikuti aturan: satu step = satu fitur.
Format setiap step:
### Step N — Nama Step

**Yang dibuat:** daftar file atau fitur yang dibuat di step ini.
**Error handling:** loading state dan pesan error yang disertakan.
**Test:** apa yang bisa dicoba di browser setelah step selesai.
Contoh:
### Step 3 — Autentikasi

**Yang dibuat:**
- [auth/login.tsx](src/app/auth/login.tsx) — halaman form login
- [auth/register.tsx](src/app/auth/register.tsx) — halaman form daftar
- [lib/auth.ts](src/lib/auth.ts) — logika verifikasi token

**Error handling:**
- Pesan error jika email/password salah
- Tombol disabled + spinner saat proses login berlangsung
- Validasi form sebelum dikirim (email format, password minimal 8 karakter)

**Test:**
- Daftar akun baru, login, lalu pastikan diarahkan ke dashboard
- Coba login dengan password salah, pastikan muncul pesan error
Di antara kelompok step yang membentuk satu fitur end-to-end, sisipkan blok push:
> ### GitHub Push #N — Setelah Step X
> Kondisi: [fitur apa yang sudah bisa berjalan end-to-end]
> Yang di-push: Step A sampai Step B
> Catatan: Pastikan .env tidak ikut ter-push

BAGIAN 4 — RINGKASAN HALAMAN

Referensi cepat semua URL di aplikasi. Dibaca hanya jika dibutuhkan.

Tabel: URL, deskripsi halaman, perlu login atau tidak.

Format THEME.md yang harus dihasilkan
Jika ada gambar referensi di folder references/: baca gambar terlebih dahulu, ekstrak tema, lalu konfirmasi ke user sebelum menulis file.
THEME.md berisi:

Palet warna: primary, secondary, background, surface, text, border, error, success (dalam format hex)
Tipografi: font untuk heading dan body, ukuran dasar
Bentuk: border radius yang digunakan (misal: rounded-md, rounded-xl)
Mood: deskripsi singkat nuansa keseluruhan
Panduan komponen: warna tombol utama, warna tombol sekunder, warna input, warna card


Format .gitignore yang harus dihasilkan
Sertakan minimal:

.env dan semua variasinya (.env.local, .env.production, dll.)
references/
node_modules/
folder build output yang relevan dengan tech stack yang dipilih
docs/architecture.html (halaman interaktif yang digenerate /architecture-view, disposable)
file sistem OS (.DS_Store, Thumbs.db, dll.)