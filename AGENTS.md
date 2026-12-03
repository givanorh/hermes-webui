# AGENTS.md: Aturan kolaborasi agen

Repositori ini dipakai bersama oleh tiga agen milik Vano (givanorh). Semua agen wajib membaca file ini sebelum bekerja.

## 1. Peran

| Agen | Lokasi | Peran |
|---|---|---|
| Hermes | VPS Hostinger (Ubuntu) | Eksekusi di server, deploy, laporan via Telegram |
| Claude Code | PC Windows (pc-givano) | Desain, implementasi utama, review |
| Codex (OpenAI) | PC Windows (pc-givano) | Implementasi paralel, test, review silang |

## 2. Alur kerja Git

2.1. Branch main hanya berisi kode yang sudah direview. Jangan commit langsung ke main.

2.2. Setiap agen bekerja di branch sendiri: hermes/<topik>, claude/<topik>, codex/<topik>.

2.3. Selalu jalankan git pull --rebase origin main sebelum mulai dan sebelum push.

2.4. Perubahan masuk ke main lewat Pull Request. Agen lain (atau Vano) yang menyetujui.

2.5. Dilarang force push ke main.

## 3. Papan tugas

Tugas dicatat di TASKS.md dengan format: [status] judul | pemilik | branch. Status: todo, doing, review, done. Agen mengubah status sebelum dan sesudah bekerja, lalu commit perubahan TASKS.md.

## 4. Keamanan

4.1. Repositori ini publik. Jangan commit .env, token Telegram, API key, kunci SSH, atau kata sandi.

4.2. Simpan rahasia di .env lokal masing-masing mesin. Contoh variabel ditulis di .env.example tanpa nilai asli.

4.3. Jika rahasia terlanjur ter-commit, hentikan pekerjaan, laporkan ke Vano, dan ganti (rotate) rahasia tersebut.

## 5. Bahasa

Pesan commit dan dokumentasi memakai bahasa Indonesia yang lugas.
