PANDUAN MEMASANG WEB SEKOLAH (GRATIS)

Isi folder ini:
  index.html          halaman web (semua teks ada di sini)
  logo.png            lambang sekolah
  foto/beranda-1.jpg  foto latar beranda (bergerak)

== CARA 1: NETLIFY DROP (paling mudah, tanpa akun teknis) ==
1. Buka app.netlify.com/drop dan masuk/daftar gratis.
2. Seret seluruh folder ini ke halaman itu.
3. Web langsung aktif dengan alamat acak. Alamat bisa diganti di
   Site configuration > Change site name, misalnya sdn01situjuah.netlify.app.

== CARA 2: GITHUB PAGES ==
1. Buat akun di github.com, lalu buat repositori baru (Public).
2. Unggah semua isi folder ini ke repositori.
3. Settings > Pages > Source: pilih branch main, folder /(root), Save.
4. Alamat: https://NAMAAKUN.github.io/NAMAREPO/

== CARA 3: CLOUDFLARE PAGES ==
Workers & Pages > Create > Pages > Upload assets, unggah folder ini.

== MENGGANTI ISI ==
- Berita: cari tulisan "berita" di bagian <script type="application/json" id="data">
  lalu ubah judul, tanggal (format 2026-12-15), dan isinya.
- Foto beranda: taruh foto baru di folder foto/, lalu di data yang sama ubah
  "heroes" menjadi daftar, contoh:
  "heroes":[{"img":"foto/beranda-1.jpg"},{"img":"foto/beranda-2.jpg"}]
- Galeri: taruh foto di folder foto/, lalu isi "img" tiap item galeri,
  contoh: {"id":"g1","ket":"Apel pagi","img":"foto/apel.jpg"}.
  Bagian galeri tampil otomatis setelah ada foto.
- Nomor telepon: ubah teks "Nomor telepon sekolah" di bagian bawah (kontak).
- Selalu minta izin orang tua atau wali sebelum memasang foto anak.

== ALAMAT RESMI ==
Untuk alamat .sch.id, tanyakan syaratnya ke penyedia domain sch.id atau
Dinas Pendidikan setempat. Setelah punya domain, Netlify, GitHub Pages,
dan Cloudflare Pages semuanya bisa memakainya (menu Custom domain).
