# Panduan mengganti isi website

Masukkan file pribadi ke folder `assets` dengan nama berikut:

- `foto-utama.jpeg` — foto hero/utama (disarankan rasio portrait, minimal 800×1000 px)
- `momen-1.jpeg`, `momen-3.jpeg` — foto timeline (JPG/PNG/WebP)
- `video-kita.mp4` — video kenangan untuk kartu kedua (MP4 paling kompatibel, disarankan 10–60 detik)
- `video-poster.jpeg` — thumbnail sebelum video diputar (opsional)
- `lagu-kita.mp3` — musik latar (opsional; browser biasanya baru mengizinkan audio setelah tombol diklik)

## Mengubah semua isi

Buka `script.js`, lalu edit objek `CONFIG` di bagian paling atas:

- `name`: nama/panggilan pasangan
- `intro`, `finalText`, `surprise`: pesan-pesan personal
- `newYear`: target countdown dalam format `YYYY-MM-DDTHH:mm:ss`
- `heroImage` dan `music`: nama file asset
- `memories`: tanggal, judul, cerita, dan nama foto untuk tiap kartu
- `reasons`: daftar alasan (bisa tambah atau kurangi)

Website ini tidak memerlukan framework atau instalasi. Klik dua kali `index.html` untuk membukanya. Untuk membagikan ke pasangan, upload seluruh folder ini ke hosting statis seperti GitHub Pages, Netlify, atau Vercel.
