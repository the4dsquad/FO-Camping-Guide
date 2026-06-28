PANDUAN PUBLISH CAMPING GUIDE FLIPBOOK KE GITHUB PAGES
======================================================

ISI PAKET
---------
1. index.html
   Website buku digital dengan efek buka halaman.

2. assets/pages/page-01.jpg s.d. page-14.jpg
   Gambar halaman buku digital.

3. assets/thumbs/page-01.jpg s.d. page-14.jpg
   Thumbnail kecil untuk navigasi halaman.

4. assets/camping-guide-fo-campmeet-1.pdf
   PDF asli untuk tombol download.

FITUR DI VERSI INI
------------------
- Efek buka lembar halaman seperti buku digital.
- Thumbnail halaman.
- Daftar isi.
- Tombol share.
- Tombol fullscreen.
- Zoom 100%, 115%, 130%.
- Progress halaman.
- Tombol download PDF.
- Mobile-friendly: di HP tampil 1 halaman, di laptop/desktop bisa tampil seperti spread buku.

CATATAN TEKNIS
--------------
- Website ini adalah website statis: HTML + gambar + PDF.
- Tidak pakai database.
- Tidak pakai FlipHTML5.
- Tidak ada iklan.
- Efek flipbook memakai library PageFlip dari CDN jsDelivr, jadi saat dibuka peserta tetap butuh internet.

CARA PUBLISH KE GITHUB PAGES
============================

A. SIAPKAN AKUN GITHUB
----------------------
1. Buka https://github.com
2. Login atau buat akun baru.

B. BUAT REPOSITORY BARU
-----------------------
1. Klik tombol + di kanan atas.
2. Pilih New repository.
3. Isi Repository name, contoh:
   fo-campmeet-guide
4. Pilih Public.
5. Boleh centang Add a README file, boleh juga tidak.
6. Klik Create repository.

C. UPLOAD FILE WEBSITE
----------------------
1. Masuk ke repository yang baru dibuat.
2. Klik Add file.
3. Pilih Upload files.
4. Buka folder hasil extract ZIP ini.
5. Upload file/folder berikut ke repository:
   - index.html
   - folder assets
   - README_UPLOAD.txt
6. Pastikan posisi index.html ada di ROOT repository, bukan di dalam folder lain.

Contoh struktur yang benar:

fo-campmeet-guide/
├── index.html
├── README_UPLOAD.txt
└── assets/
    ├── camping-guide-fo-campmeet-1.pdf
    ├── pages/
    └── thumbs/

Contoh struktur yang salah:

fo-campmeet-guide/
└── fo-campmeet-guide-site/
    ├── index.html
    └── assets/

Kalau salah seperti contoh di atas, website biasanya tidak langsung kebuka di link utama.

D. COMMIT FILE
--------------
1. Setelah upload selesai, scroll ke bawah.
2. Isi commit message, contoh:
   Upload camping guide flipbook
3. Klik Commit changes.

E. AKTIFKAN GITHUB PAGES
------------------------
1. Masuk ke tab Settings di repository.
2. Di sidebar kiri, klik Pages.
3. Pada bagian Build and deployment:
   - Source: Deploy from a branch
   - Branch: main
   - Folder: /root
4. Klik Save.

F. AMBIL LINK WEBSITE
---------------------
1. Tunggu sekitar 1-5 menit.
2. Refresh halaman Settings > Pages.
3. Nanti muncul link seperti:
   https://usernamegithub.github.io/fo-campmeet-guide/
4. Klik link tersebut.
5. Kalau sudah tampil, link itu bisa dibagikan ke peserta.

TROUBLESHOOTING
===============

1. Link 404 / Not Found
-----------------------
Penyebab paling sering:
- index.html tidak berada di root repository.
- GitHub Pages belum selesai proses deploy.
- Branch/folder Pages belum dipilih main dan /root.

Solusi:
- Cek struktur file.
- Tunggu 1-5 menit.
- Buka Settings > Pages dan pastikan source sudah benar.

2. Website tampil, tapi gambar tidak muncul
------------------------------------------
Penyebab paling sering:
- Folder assets belum ikut ter-upload.
- Nama folder berubah.
- File masuk ke folder dobel.

Solusi:
- Pastikan ada assets/pages dan assets/thumbs.
- Pastikan index.html sejajar dengan folder assets.

3. Efek flipbook tidak aktif
----------------------------
Penyebab paling sering:
- Koneksi internet memblokir CDN jsDelivr.
- Browser terlalu lama/versi lama.

Solusi:
- Coba buka dari Chrome/Safari terbaru.
- Pastikan koneksi internet normal.

4. Mau update isi PDF atau gambar halaman
----------------------------------------
Solusi:
- Replace file di folder assets.
- Commit changes ulang.
- Tunggu GitHub Pages deploy ulang.

