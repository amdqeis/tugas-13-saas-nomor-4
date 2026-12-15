# Keputusan teknis

- Gunakan demo Daftar Tugas dengan penyimpanan JSON lokal. Soal meminta penerapan tiga prinsip pada frontend dan backend, sehingga database terpisah akan menambah langkah instalasi untuk penguji.
- Gunakan proxy Vite saat pengembangan dan sajikan hasil build melalui Express. Frontend tetap memakai URL relatif `/api` pada kedua cara menjalankan aplikasi, sehingga URL backend dapat diubah melalui konfigurasi proxy pengembangan.
