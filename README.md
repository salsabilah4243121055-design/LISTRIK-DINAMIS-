# Petualangan Listrik Dinamis (game edukasi mobile)
Game platformer dengan tokoh teknisi listrik humanoid yang berlari, lompat ganda, dan menginjak percikan nakal. Tiap level punya 3 stasiun berurutan:
📘 Materi (konsep, prediksi, rumus rapi, contoh soal, sumber) → 📝 Kuis interaktif (berwaktu, kombo, soal isian) → 🧪 Simulasi (tantangan) → 🏁 pintu keluar.
Jalankan: ekstrak zip lalu buka index.html (HP/laptop, tanpa internet). Kontrol: tombol layar, atau keyboard (panah/A,D,W/Spasi).
Login: nama + kelas (data tersimpan di perangkat). Rekap nilai per level: tombol 📊 di menu. Guru: tombol "Laman Guru" di halaman login, PIN default 1234 (bisa diubah di laman guru). Fitur: ringkasan kelas, grafik rata-rata per level, filter/cari, KKM, rincian siswa, CSV, dan impor berkas .json dari HP siswa.
Video: tambahkan video pilihan per level di content.js dengan field `yt:[['Judul','ID_VIDEO_YOUTUBE']]` pada objek level.
Edit materi dan soal di content.js. Progres tersimpan di browser (localStorage).
