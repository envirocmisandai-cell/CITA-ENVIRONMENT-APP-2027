# Cita Enviro

**Environmental Management System — CMI Site Sandai**

Repository ini menyimpan source code dan aset Cita Enviro.

## Isi repository saat ini

- `Index.html` — frontend Cita Enviro terbaru:
  - Mobile Modern dengan Bottom Navigation
  - Tombol tampil/sembunyikan NIK
  - Remember Login berbasis token lokal dengan validasi ulang ke backend
- `assets/cita-enviro-download-banner.png` — artwork banner identitas Cita Enviro

## Status paket

**Frontend-only sementara.** Source backend Google Apps Script (`.gs`) dan HTML pendukung lain belum disertakan. Tambahkan file-file tersebut dari proyek Apps Script untuk memperoleh backup aplikasi lengkap.

## Menjalankan aplikasi

Aplikasi menggunakan `google.script.run` dan backend Google Apps Script. Karena itu, `Index.html` tidak bisa dijalankan penuh secara langsung dari GitHub Pages. GitHub Pages dapat digunakan sebagai landing/download page yang mengarahkan pengguna ke URL Web App Google Apps Script.

## Upload ke GitHub

1. Buat repository bernama `cita-enviro`.
2. Sebaiknya pilih **Private** untuk source code internal.
3. Upload seluruh isi folder repository ini.
4. Commit perubahan.

Pengguna dapat mengunduh ZIP melalui tombol **Code → Download ZIP** di halaman repository.

## Keamanan

Jangan commit password, token sesi aktif, API key, credential, atau data pribadi. Jangan memasukkan data operasional sensitif ke repository publik.
