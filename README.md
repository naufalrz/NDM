# Nusa Download Manager

Pengelola unduhan untuk Windows 10 dan 11 (64-bit). Gratis, tanpa akun, tanpa iklan, dan tanpa telemetri.

**[Unduh versi terbaru](https://github.com/naufalrz/NDM/releases/latest)**, lalu pilih berkas yang berakhiran `-installer.exe`.

![Jendela utama Nusa Download Manager](gambar/utama.png)

## Yang bisa dilakukan

- Mengunduh lebih cepat dengan beberapa koneksi sekaligus.
- Melanjutkan unduhan yang terputus, selama servernya mendukung.
- Mengambil unduhan langsung dari Chrome, Edge, dan Brave: klik unduhannya, lalu pilih mau disimpan di mana.
- Menampilkan kecepatan, sisa waktu, dan tiap koneksi di jendela tersendiri, lalu menawarkan membuka berkasnya setelah selesai.
- Menyimpan unduhan di beberapa antrean, masing-masing dengan jadwalnya sendiri.
- Membatasi kecepatan semua unduhan atau satu unduhan saja.
- Mengunduh banyak berkas bernomor atau dari daftar tautan sekaligus.
- Tetap berjalan di dekat jam saat jendelanya ditutup.
- Memeriksa versi baru sekali sehari dan memperbarui lewat satu tombol.

## Memasang

1. Buka [halaman rilis](https://github.com/naufalrz/NDM/releases/latest) dan unduh `NusaDM-…-installer.exe`.
2. Jalankan, lalu klik **Lanjut** sampai selesai. Tidak perlu hak administrator.
3. Ikuti panduan yang muncul untuk memasang ekstensi browser. Cukup sekali.

Windows dapat menampilkan peringatan "Windows melindungi PC Anda", karena installernya belum mempunyai sertifikat penandatanganan. Pastikan Anda mengunduhnya dari halaman ini dan SHA-256-nya sama dengan yang tertulis di halaman rilis. Setelah itu pilih **Info selengkapnya**, lalu **Tetap jalankan**.

Untuk melihat SHA-256 berkas yang sudah diunduh, buka PowerShell di foldernya:

```powershell
Get-FileHash .\NusaDM-*-installer.exe
```

Ingin memakai tanpa memasang? Unduh berkas ZIP, ekstrak, lalu jalankan `nusa-dm.exe`.

## Memperbarui

Aplikasi memberi tahu bila ada versi baru, lalu memasangnya setelah Anda menekan **Perbarui sekarang**. Untuk memeriksa sendiri, klik nomor versi di kanan bawah jendela. Daftar unduhan dan pengaturan tidak berubah.

Versi 0.3.0 dan sebelumnya belum mempunyai fitur ini, jadi pasang versi terbaru sekali secara manual.

## Privasi

Aplikasi hanya terhubung ke alamat yang Anda unduh, dan ke GitHub untuk memeriksa versi baru. Pemeriksaan itu tidak mengirim data pribadi atau daftar unduhan, dan dapat dimatikan di **Pengaturan**.

## Keterbatasan

- Hanya HTTP dan HTTPS. Video dari situs streaming tidak ditangkap.
- Ekstensi browser dipasang lewat mode pengembang, karena belum ada di toko ekstensi.
- Ekstensi Firefox tersedia di folder program, tetapi belum diuji.
- Belum diuji di Windows 10.

Panduan lengkap ada di `README.md` di folder program.

## Lisensi

Lisensi aplikasi ini belum ditetapkan. Lisensi pustaka pihak ketiga yang dipakainya ada di `THIRD-PARTY-LICENSES.md` di folder program.

Aplikasi ini dibuat secara independen dan tidak berhubungan dengan Internet Download Manager atau Tonec Inc.
