# Tugas Rutin 1 — Hello World Flutter

## Identitas Mahasiswa

- **Nama:** Syuhada Simbolon
- **NIM:** 4243550016
- **Kelas:** PSIK 24D
- **Mata Kuliah:** Pemrograman Mobile
- **Perguruan Tinggi:** Universitas Negeri Medan

## Deskripsi Aplikasi

Proyek ini merupakan latihan pengenalan **Flutter dan Dart** dengan membuat aplikasi sederhana bertema **Hello UNIMED**. Aplikasi menampilkan sapaan *Hello World!*, identitas mahasiswa, dan tombol interaktif untuk menampilkan pesan singkat.

## Fitur Utama

1. Menampilkan judul **Pemrograman Mobile — Pertemuan 1** pada `AppBar`.
2. Menampilkan teks **Hello World!** dan identitas mahasiswa (nama, NIM, kelas, universitas).
3. Menampilkan ikon pendidikan dan tombol **Sapa Saya**.
4. Menampilkan pesan **Halo, Syuhada! Semangat belajar Flutter!** melalui `SnackBar` ketika tombol ditekan.
5. Menggunakan `SingleChildScrollView` agar konten bisa digulir jika tinggi layar terbatas.

## Konsep Flutter yang Digunakan

- `MaterialApp`: pengaturan aplikasi, judul, dan tema.
- `Scaffold` dan `AppBar`: kerangka halaman serta judul.
- `StatelessWidget`: penyusunan widget `MyApp` dan `HalamanProfil`.
- `Column`, `Center`, `Padding`, `SizedBox`: tata letak komponen.
- `Text` dan `Icon`: penampilan informasi serta ikon.
- `ElevatedButton` dan `ScaffoldMessenger`: interaksi tombol dan notifikasi `SnackBar`.

## Cara Menjalankan

1. Pastikan Flutter SDK sudah terpasang dan perangkat/emulator tersedia.
2. Buka direktori proyek ini menggunakan VS Code atau terminal.
3. Jalankan perintah berikut:

```bash
flutter pub get
flutter run
```

Untuk memeriksa kode tanpa menjalankan aplikasi:

```bash
flutter analyze
```

## Skenario Pengujian Manual

1. Jalankan aplikasi dan pastikan teks **Hello World!**, nama, NIM, serta kelas tampil.
2. Tekan tombol **Sapa Saya** dan pastikan `SnackBar` muncul.
3. Coba pada layar dengan ukuran berbeda untuk memeriksa konten yang dapat digulir.

## Struktur Proyek

- `lib/main.dart`: kode tampilan utama dan interaksi aplikasi.
- `pubspec.yaml`: konfigurasi proyek dan dependensi Flutter.
- `test/`: direktori pengujian proyek.

## Catatan Dokumentasi

Kode aplikasi telah tersedia pada repository ini. Tangkapan layar hasil aplikasi dapat ditambahkan ke README setelah pengambilan screenshot dari perangkat atau emulator yang digunakan.
