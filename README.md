# Buku Tamu Kampus

## Identitas
Nama dan NIM: (Adrikna Mona Izza dan A12.2025.07379)
Mata kuliah: Pemrograman Web Dasar (A12.76305), Sistem Informasi, UDINUS
Tema: Buku Tamu

## Tujuan dan batas
Aplikasi menerima tiga input (nama, email, pesan) lewat form, membacanya di server dengan PHP, memvalidasinya, lalu menampilkan respons sukses atau daftar kesalahan.

Batas aplikasi: tidak memakai database, data tidak disimpan permanen, dan tidak mengirim email.

## Cara menjalankan
Kebutuhan: XAMPP (Apache), PHP 8.x, ekstensi mbstring aktif.

1. Salin folder proyek ke `C:\xampp\htdocs\buku-tamu`.
2. Jalankan Apache dari panel kontrol XAMPP (MySQL tidak diperlukan).
3. Buka `http://localhost/buku-tamu/index.php`.

Jangan membuka berkas lewat `file:///` karena PHP tidak dijalankan.

## Ringkasan per minggu
| Minggu | Fokus | Berkas utama | Hasil |
|--------|-------|--------------|-------|
| 9 | Membangun form | `index.php`, `style.css` | Form tiga kolom berlabel, responsif |
| 10 | Menjalankan PHP dan penerima | `latihan.php`, `proses.php` | Server menjalankan PHP, tujuan form dapat dibuka |
| 11 | Membaca POST dan output | `proses.php` | Tiga input dibaca, di-trim, dan ditampilkan dengan encoding |
| 12 | Validasi dan pengujian | `proses.php`, `README.md` | Validasi server, daftar kesalahan, hasil uji |

---

## Minggu 9: Membangun form

### Yang dikerjakan
- Membuat `index.php` berisi form dengan `action="proses.php"` dan `method="post"`.
- Menambahkan tiga kolom: `nama` (text, maksimal 80), `email` (email, maksimal 120), `pesan` (textarea, maksimal 500). Semuanya `required`.
- Setiap `label` dihubungkan ke input lewat pasangan `for` dan `id`.
- Membuat `style.css` untuk tampilan terbatas lebar, responsif, dan fokus keyboard yang terlihat.

### Alasan teknis
`name` menentukan kunci kiriman (`nama`, `email`, `pesan`), sedangkan `id` hanya menghubungkan label dan elemen. `type="email"`, `required`, dan `maxlength` adalah pemeriksaan awal di browser.

### Uji
| ID | Tindakan | Harapan | Hasil aktual | Status |
|----|----------|---------|--------------|--------|
| W9-01 | Nama dikosongkan; lainnya valid; Kirim | Browser menahan, ada petunjuk | Kiriman tertahan, muncul balon "Please fill out this field" pada kolom Nama | L |
| W9-02 | Email `rani`; lainnya valid; Kirim | Browser menahan karena format email | Kiriman tertahan, muncul balon yang meminta tanda "@" pada email | L |
| W9-03 | Klik label Nama, Email, Pesan | Fokus pindah ke kendali masing-masing | Klik tiap label memindahkan kursor ke kolom yang sesuai | L |
| W9-04 | Tab sampai tombol Kirim | Urutan fokus wajar dan terlihat | Fokus berurutan Nama, Email, Pesan, Kirim, dengan garis fokus terlihat | L |
| W9-05 | Lebar viewport sekitar 360 px | Tanpa gulir horizontal | Semua kolom muat, tidak ada gulir horizontal | L |

Catatan: pada minggu ini `proses.php` belum ada, sehingga kiriman valid wajar memberi 404.

## Minggu 10: Menjalankan PHP dan penerima

### Yang dikerjakan
- Membuat `latihan.php` untuk percobaan variabel, `echo` (`<?= ?>`), dan percabangan `if`.
- Membuat `proses.php` versi sementara sebagai tujuan form. Halaman ini belum membaca isian.
- Memeriksa ketersediaan mbstring dengan `cek-lingkungan.php` (alat bantu lokal).

### Alasan teknis
PHP dijalankan oleh Apache di server, bukan oleh browser. Browser hanya menerima HTML hasilnya, yang dapat dibandingkan lewat View Page Source.

### Uji
| ID | Perubahan | Harapan | Hasil aktual | Status |
|----|-----------|---------|--------------|--------|
| W10-01 | jumlah 1, status aktif | Jumlah pesan: 1; Form siap | Halaman menampilkan "Jumlah pesan: 1" dan "Form siap." | L |
| W10-02 | jumlah diubah ke 3 | Jumlah pesan: 3; Form siap | Halaman menampilkan "Jumlah pesan: 3" dan "Form siap." | L |
| W10-03 | jumlah 3, status tutup | Jumlah pesan: 3; Form ditutup | Halaman menampilkan "Jumlah pesan: 3" dan "Form ditutup." karena `"tutup" === "aktif"` bernilai false, sehingga cabang else dijalankan | L |

Hasil pemeriksaan mbstring: tersedia (`cek-lingkungan.php` menampilkan "mbstring: tersedia"), versi PHP: (isi versi yang tampil di halaman, misalnya 8.2.x).
Hasil form menuju `proses.php`: setelah menekan Kirim, browser berpindah ke `localhost/buku-tamu/proses.php` dan menampilkan "Halaman penerima sudah terbuka". Isian belum ditampilkan karena `$_POST` belum dibaca.

---

## Minggu 11: Membaca POST dan output

### Yang dikerjakan
- Mengganti `proses.php` agar menolak metode selain POST (status 405) dan menolak isian yang bukan teks (status 400).
- Membaca `$_POST["nama"]`, `$_POST["email"]`, `$_POST["pesan"]` dengan `?? ""`, lalu `trim`.
- Menampilkan ketiga nilai lewat `htmlspecialchars` dengan `ENT_QUOTES | ENT_SUBSTITUTE` dan `UTF-8`.
- Pesan memakai class `pesan` (`white-space: pre-wrap`) agar baris baru tetap terlihat.

### Alasan teknis
`trim` hanya membuang spasi tepi, sedangkan `htmlspecialchars` menyiapkan teks agar aman sebagai HTML. Keduanya punya tugas berbeda. Pada tahap ini belum ada validasi isi.

### Uji
| ID | Tindakan | Harapan | Hasil aktual | Status |
|----|----------|---------|--------------|--------|
| W11-01 | Nama `Rani`; lainnya valid | Nama: Rani | Halaman respons menampilkan "Nama: Rani" | L |
| W11-02 | Nama `" Rani "` | Spasi tepi hilang | Halaman menampilkan "Nama: Rani" tanpa spasi di tepi, karena `trim` membuangnya | L |
| W11-03 | Buka `proses.php` lewat address bar | GET ditolak, 405 | Muncul "Gunakan form untuk mengirim data."; status 405 | L |
| W11-04 | `name="nama"` diubah ke `nama_lengkap` | Nama kosong (versi belajar), lalu dipulihkan | Nama tampil kosong karena kunci `nama` tidak terkirim dan `?? ""` memberi string kosong; setelah `name="nama"` dipulihkan, nama tampil lagi | L |
| W11-05 | Pesan `Halo kampus` | Tiga nilai tampil sesuai isian | Nama, email, dan pesan tampil sesuai isian | L |
| W11-06 | Pesan `<b>Halo</b>` | Tag tampil sebagai teks | Teks `<b>Halo</b>` tampil apa adanya, tidak menjadi tebal | L |
| W11-07 | Pesan dua baris | Baris baru tetap terlihat | Pesan tampil dalam dua baris karena class `pesan` memakai `white-space: pre-wrap` | L |
| W11-08 | Buka ulang `proses.php` lewat address bar | GET tetap ditolak | Muncul "Gunakan form untuk mengirim data."; status 405 | L |
---

## Minggu 12: Validasi dan pengujian

### Aturan input
- Nama: wajib, maksimal 80 karakter setelah trim.
- Email: format valid (`FILTER_VALIDATE_EMAIL`), maksimal 120 karakter.
- Pesan: wajib, maksimal 500 karakter setelah trim.

### Yang dikerjakan
- Menambahkan `$errors = []` dan tiga pemeriksaan terpisah (`mb_strlen` untuk panjang) setelah `trim`.
- Jika `$errors` berisi, server memberi status 422 dan menampilkan "Periksa kembali isian" beserta daftar pesan. Jika kosong, ditampilkan "Data berhasil diterima".
- Setiap pesan kesalahan juga di-encode dengan `htmlspecialchars`.

### Cara menguji validasi server
Agar browser tidak menahan input salah, `novalidate` dipasang sementara pada pembuka form dan `maxlength` dilepas untuk uji batas. Status HTTP dilihat lewat DevTools tab Network. Setelah pengujian, `novalidate` dihapus, `maxlength` (80, 120, 500) dipulihkan, `required` tetap ada, lalu satu kiriman normal diuji ulang.

### Hasil uji aktual
| ID | Input | Harapan | Hasil aktual | Status |
|----|-------|---------|--------------|--------|
| W12-01 | Rani; rani@gmail.com; haloword | Sukses, 200 | "Data berhasil diterima", tiga nilai tampil; status 200 | L |
| W12-02 | Nama 3 spasi; lainnya valid | Ditolak, 422 | Muncul "Periksa kembali isian" dan pesan nama; status 422 | L |
| W12-03 | Email `rani@`; lainnya valid | Ditolak, 422 | Muncul pesan email belum valid; status 422 | L |
| W12-04 | Pesan dikosongkan; lainnya valid | Ditolak, 422 | Muncul 1 pesan tentang pesan; status 422 | L |
| W12-05a | Nama 80 huruf A | Lolos | Sukses, nama tampil | L |
| W12-05b | Nama 81 huruf A | Ditolak, 422 | Muncul "Nama wajib diisi, maksimal 80 karakter."; status 422 | L |
| W12-06a | Pesan 500 huruf A | Lolos | Sukses, pesan tampil | L |
| W12-06b | Pesan 501 huruf A | Ditolak, 422 | Muncul pesan tentang panjang pesan; status 422 | L |
| W12-07a | Email 120 karakter | Lolos | Sukses, email tampil | L |
| W12-07b | Email 121 karakter | Ditolak, 422 | Muncul "Email belum valid atau terlalu panjang."; status 422 | L |
| W12-08 | Pesan `<b>Halo</b>` | Tag tampil literal | Teks `<b>Halo</b>` tampil apa adanya, tidak tebal; status 200 | L |
| W12-09 | GET langsung ke `proses.php` | Ditolak, 405 | Muncul "Gunakan form untuk mengirim data."; status 405 | L |
| Gabungan | Nama 3 spasi; email `rani@`; pesan Halo | 2 kesalahan, 422 | Daftar berisi 2 pesan (nama dan email), tanpa pesan sukses; status 422 | L |

Catatan: uji batas nama dan email (W12-05 dan W12-07) sempat dikirim bersamaan dalam satu kiriman. Data batas dibuat dengan `data-uji.php` (alat bantu lokal, tidak ikut dikumpulkan).

### Perbaikan
- Gejala: muncul balon browser "Please enter a part following '@'" dan halaman tidak berpindah ke `proses.php`.
- Dugaan penyebab: pemeriksaan bawaan `type="email"` menahan kiriman karena `novalidate` belum aktif.
- Pemeriksaan: membaca pembuka form di `index.php` dan memastikan berkas tersimpan.
- Perbaikan: menambahkan `novalidate` pada pembuka form, menyimpan, lalu memuat ulang form lewat address bar.
- Hasil uji ulang: kiriman sampai ke PHP, halaman "Periksa kembali isian" tampil dengan dua pesan, status 422.

---

## Luaran akhir
Tautan repository: https://github.com/Monaizza/buku_tamu
Tautan video: (isi setelah video direkam dan diunggah)
