FO CAMPING GUIDE - FLIPBOOK V3
==============================

Versi ini dibuat agar tampilan HP/desktop lebih mirip FlipHTML5:
- Default selalu 2 halaman / spread, termasuk di HP.
- Ada efek buka halaman.
- Ada sound effect suara kertas dibalik.
- Ada thumbnail, daftar isi, fullscreen, share, dan download PDF.

CATATAN PENTING UNTUK HP:
- Agar tampil besar seperti contoh FlipHTML5, sarankan peserta membuka link dalam mode landscape.
- Di mode portrait tetap 2 halaman, tapi otomatis jadi lebih kecil supaya dua halaman muat di layar.
- Browser mobile biasanya baru mengizinkan suara setelah user melakukan tap/klik pertama. Jadi suara flip aktif setelah peserta tap halaman/tombol sekali.

CARA UPDATE KE GITHUB PAGES
===========================

Kalau repository sudah dibuat dan GitHub Pages sudah aktif:

1. Extract ZIP ini.
2. Masuk ke folder: fo-campmeet-guide-site
3. Upload/replace file di repository GitHub:
   - index.html
   - assets/pages/*
   - assets/thumbs/*
   - assets/camping-guide-fo-campmeet-1.pdf
   - README_UPLOAD.txt

Kalau sebelumnya file sudah ada, cukup replace semuanya.

STRUKTUR YANG BENAR DI ROOT REPOSITORY:
index.html
README_UPLOAD.txt
assets/
  camping-guide-fo-campmeet-1.pdf
  pages/
  thumbs/

Jangan upload folder fo-campmeet-guide-site sebagai folder di dalam repository.
Yang di-upload adalah isi foldernya.

Setelah upload/commit:
- Buka tab Actions di GitHub.
- Tunggu sampai deploy centang hijau.
- Buka link GitHub Pages:
  https://the4dsquad.github.io/FO-Camping-Guide/

TROUBLESHOOTING
===============

1. Website masih tampilan lama
   - Tunggu 1-5 menit.
   - Hard refresh browser: Ctrl + F5 di laptop.
   - Di HP, buka incognito/private tab atau clear cache.

2. Gambar tidak muncul
   - Pastikan folder assets ikut ter-upload.
   - Pastikan posisi assets sejajar dengan index.html.

3. Suara tidak keluar
   - Tap/klik halaman atau tombol Sound sekali.
   - Pastikan tombol Sound aktif.
   - Pastikan HP tidak silent mode dan volume media menyala.

4. Tampilan 2 halaman terlalu kecil di HP
   - Putar HP ke landscape.
   - Ini konsekuensi karena dipaksa 2 halaman di layar kecil.

