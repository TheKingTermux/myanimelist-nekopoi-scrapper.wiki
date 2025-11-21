# Selamat Datang di Wiki MyAnimeList & Nekopoi Scrapper

Selamat datang di wiki resmi untuk **MyAnimeList dan Nekopoi Scrapper**! Ini adalah alat sederhana dan aman yang dirancang untuk mengumpulkan data anime dari situs web populer seperti MyAnimeList (MAL) dan Nekopoi. Skrip ini membantu Anda mendapatkan informasi tentang anime musiman, jadwal hentai, dan data terkait lainnya dengan mudah.

Proyek ini sepenuhnya open-source dan transparan, dibuat dengan Python murni tanpa elemen berbahaya. Mari kita jelajahi fitur-fitur terbaru dan cara menggunakannya! Wiki ini berfungsi sebagai pusat dokumentasi resmi untuk proyek **MyAnimeList & Nekopoi Scrapper**, sebuah alat berbasis Python untuk mengumpulkan data anime publik dari situs web MyAnimeList dan Nekopoi. Di sini Anda akan menemukan panduan lengkap, analisis keamanan, instruksi penggunaan, dan informasi pemecahan masalah.

## Apa Itu MyAnimeList dan Nekopoi Scrapper?

Bayangkan Anda ingin tahu anime apa saja yang akan tayang di musim tertentu, atau jadwal rilis hentai terbaru. Biasanya, Anda harus membuka situs web satu per satu dan mencatatnya manual. Skrip ini melakukan itu untuk Anda secara otomatis!

- **MyAnimeList (MAL)**: Situs database anime terbesar di dunia. Kami ambil data musiman seperti judul anime, genre, jumlah episode, dan rating.
- **Nekopoi**: Situs yang fokus pada konten hentai. Kami ambil jadwal rilis terbaru.

Data dikumpulkan dari situs publik dan disimpan di komputer Anda sebagai file teks, JSON, CSV, atau PDF. Tidak ada data yang dikirim ke server lain – semuanya lokal dan pribadi.

## Fitur Utama (Termasuk Fitur Baru di Versi 13)

Versi 13 membawa banyak peningkatan untuk membuat pengalaman lebih mudah dan fleksibel. Berikut adalah fitur-fitur utama:

### 1. **Pengumpulan Data Otomatis**
   - Ambil data anime dari MAL berdasarkan tahun dan musim (Spring, Summer, Fall, Winter).
   - Ambil jadwal hentai dari Nekopoi.
   - Filter berdasarkan jumlah anggota (misalnya, anime dengan lebih dari 10.000 anggota).
   - Data termasuk judul, genre, tanggal rilis, durasi, dan skor.

### 2. **Antarmuka Baru: GUI Desktop (Fitur Baru!)**
   - Tidak suka command line? Gunakan antarmuka grafis yang mudah dengan jendela dan tombol.
   - Dibuat dengan Tkinter, library standar Python.
   - Input mudah: Pilih tahun, musim, dan ambang anggota.
   - Lihat pratinjau data sebelum menyimpan.
   - Progress bar untuk melihat kemajuan pengumpulan data.

### 3. **Dukungan Multi-Bahasa (Fitur Baru!)**
   - Antarmuka tersedia dalam 9 bahasa: Indonesia, Inggris, Jepang, Spanyol, Cina, Korea, Prancis, Jerman, dan Portugis.
   - Ganti bahasa kapan saja tanpa restart.
   - Header file output juga diterjemahkan sesuai bahasa pilihan.

### 4. **Ekspor Multi-Format (Fitur Baru!)**
   - Simpan data sebagai TXT (teks biasa), JSON (untuk programmer), CSV (untuk spreadsheet), atau PDF (untuk cetak).
   - Pilih format yang Anda inginkan saat menyimpan.

### 5. **Pencarian dan Penyaringan (Fitur Baru!)**
   - Cari anime berdasarkan judul, genre, studio, atau jumlah anggota.
   - Filter real-time di GUI untuk menemukan anime yang Anda cari.

### 6. **Penanganan Error yang Lebih Baik**
   - Retry otomatis dengan backoff eksponensial jika koneksi gagal.
   - Dukungan proxy opsional untuk menghindari blokir dari situs web.
   - Timeout 15 detik untuk mencegah skrip macet.

### 7. **Pelacakan Penggunaan Data**
   - Lihat berapa banyak data yang diunduh (dalam byte).
   - Data disimpan di file `data_usage.txt` untuk sesi berikutnya.

### 8. **Keamanan dan Transparansi**
   - Kode open-source di GitHub.
   - Tidak ada backdoor atau malware.
   - Semua operasi lokal, tidak mengirim data ke luar.

## Cara Instalasi (Mudah untuk Pemula)

Jangan khawatir jika Anda bukan programmer! Instalasi sangat sederhana. Ikuti langkah-langkah ini:

### Langkah 1: Unduh Skrip
- Kunjungi repositori GitHub: `https://github.com/TheKingTermux/myanimelist-nekopoi-scrapper`
- Klik "Download ZIP" atau clone dengan Git jika Anda tahu caranya.

### Langkah 2: Jalankan Start.bat
- Di folder skrip, klik dua kali file `Start.bat`.
- Ini akan memeriksa dan menginstal Python serta dependencies secara otomatis.
- Jika Python belum terinstal, skrip akan mengunduhnya untuk Anda.

### Langkah 3: Pilih Mode
- Setelah instalasi, pilih antara CLI (command line) atau GUI (antarmuka grafis).

### Dependencies yang Dibutuhkan
File `requirements.txt` berisi library yang diperlukan:
```
requests>=2.25.0
beautifulsoup4>=4.9.0
pandas>=1.3.0
reportlab>=3.6.0
```
Ini semua library standar dan aman, diinstal otomatis oleh `Start.bat`.

## Cara Penggunaan

### Mode CLI (Command Line Interface)
1. Jalankan `Start.bat` dan pilih "CLI Mode".
2. Masukkan tahun (misalnya, 2023).
3. Pilih musim: 1 (Spring), 2 (Summer), 3 (Fall), 4 (Winter).
4. Masukkan ambang anggota (misalnya, 5K untuk 5.000 anggota).
5. Pilih sumber: MAL saja, Nekopoi saja, atau keduanya.
6. Tunggu proses selesai – ada animasi loading yang menyenangkan!
7. Data disimpan di folder `AnimeList/` sebagai file TXT.

### Mode GUI (Graphical User Interface) – Baru di Versi 13!
1. Jalankan `Start.bat` dan pilih "GUI Mode".
2. Jendela akan terbuka dengan form input.
3. Isi tahun, musim, ambang anggota.
4. Pilih bahasa jika ingin ganti (default Indonesia).
5. Klik "Scrape Data" – lihat progress bar!
6. Pratinjau data di tabel.
7. Cari atau filter jika perlu.
8. Pilih format ekspor (TXT, JSON, CSV, PDF) dan simpan.

### Contoh Output
File output akan terlihat seperti ini (dalam bahasa Indonesia):
```
Data Anime Musim Fall 2023
Anggota Minimal: 5000

Judul: Spy x Family Season 2
Genre: Action, Comedy
Episode: 12 eps
Durasi: 24 min
Tanggal: 2023-10-07
Skor: 8.5 (Planned)
Anggota: 250000 (Planned)
```

## Keamanan dan Privasi

Kami sangat peduli dengan keamanan. Berikut penjelasan sederhana:

- **Tidak Ada Malware**: Kode sepenuhnya transparan dan dapat diperiksa di GitHub. Tidak ada virus, Trojan, atau backdoor.
- **Data Lokal Saja**: Semua data tetap di komputer Anda. Tidak dikirim ke internet kecuali permintaan ke MAL dan Nekopoi.
- **Proxy Opsional**: Jika situs blokir IP Anda, gunakan proxy untuk mengubah alamat IP sementara. Proxy tidak disimpan atau dibagikan.
- **Tidak Mengumpulkan Data Anda**: Skrip hanya ambil data publik dari situs web, bukan data pribadi Anda.

Jika ragu, jalankan di virtual machine atau periksa kode sendiri.

## FAQ (Pertanyaan Umum)

**Q: Apakah ini legal?**
A: Ya, karena mengambil data publik yang tersedia gratis. Jangan gunakan untuk tujuan komersial tanpa izin.

**Q: Mengapa butuh Python?**
A: Skrip ditulis dalam Python, bahasa pemrograman populer. `Start.bat` menginstalnya otomatis.

**Q: Bagaimana jika koneksi lambat?**
A: Ada retry otomatis dan proxy support. Jika masih gagal, coba lagi nanti.

**Q: Bisakah saya kontribusi?**
A: Tentu! Fork repo di GitHub dan buat pull request.

**Q: Ada versi mobile?**
A: Belum, tapi GUI desktop sudah cukup mudah.

## Dukungan dan Kontak

- **GitHub Issues**: Laporkan bug atau minta fitur di `https://github.com/TheKingTermux/myanimelist-nekopoi-scrapper/issues`

Terima kasih telah menggunakan MyAnimeList dan Nekopoi Scrapper! Nikmati menjelajahi dunia anime dengan mudah. 🚀

## Bagian Wiki

### 🔒 Informasi Keamanan
Kami sangat serius dengan keamanan. Kode kami open-source dan diaudit secara teratur. Jika Anda memiliki kekhawatiran keamanan, silakan baca analisis keamanan detail kami:

#### Pilih Bahasa Anda:
- **Bahasa Indonesia**: [Masalah Keamanan? Silakan baca ini!](https://github.com/TheKingTermux/myanimelist-nekopoi-scrapper/wiki/Masalah-Keamanan%3F-Silakan-baca-ini!)
- **English**: [Security Concern? Please read this!](https://github.com/TheKingTermux/myanimelist-nekopoi-scrapper/wiki/Security-Concern%3F-Please-read-this!)

### 🆕 Changelog
- https://github.com/TheKingTermux/myanimelist-nekopoi-scrapper/blob/main/CHANGELOG.md


## Dukungan

- **Masalah**: [GitHub Issues](https://github.com/TheKingTermux/myanimelist-nekopoi-scrapper/issues)
- **Diskusi**: [GitHub Discussions](https://github.com/TheKingTermux/myanimelist-nekopoi-scrapper/discussions)

---

**Penafian**: Alat ini hanya untuk penggunaan edukasi dan pribadi. Hormati syarat layanan situs web dan hukum setempat. Pengembang tidak bertanggung jawab atas penyalahgunaan.

*Terakhir diperbarui: November 2025 | Dikelola oleh TheKingTermux*

---

# Welcome to MyAnimeList & Nekopoi Scrapper Wiki

This wiki serves as the official documentation hub for the **MyAnimeList & Nekopoi Scrapper** project, a Python-based tool for scraping public anime data from MyAnimeList and Nekopoi websites. Here you'll find comprehensive guides, security analyses, usage instructions, and troubleshooting information.

## What is this Script?

The MyAnimeList & Nekopoi Scrapper is a command-line and GUI application that collects seasonal anime data from MyAnimeList (normal and hentai anime) and hentai schedules from Nekopoi. It saves the data locally in various formats (TXT, JSON, CSV, PDF) for personal use.

**Key Features (Version 13):**
- CLI and GUI interfaces
- Multi-language support (9 languages)
- Proxy support for anti-blocking
- Retry logic with exponential backoff
- Data export in multiple formats
- Real-time filtering and search

## Wiki Sections

### 🔒 Security Information
We take security seriously. Our code is open-source and regularly audited. If you have security concerns, please read our detailed security analyses:

#### Choose Your Language:
- **Bahasa Indonesia**: [Masalah Keamanan? Silakan baca ini!](https://github.com/TheKingTermux/myanimelist-nekopoi-scrapper/wiki/Masalah-Keamanan%3F-Silakan-baca-ini!)
- **English**: [Security Concern? Please read this!](https://github.com/TheKingTermux/myanimelist-nekopoi-scrapper/wiki/Security-Concern%3F-Please-read-this!)

### 🆕 Changelog
- https://github.com/TheKingTermux/myanimelist-nekopoi-scrapper/blob/main/CHANGELOG.md

## Support

- **Issues**: [GitHub Issues](https://github.com/TheKingTermux/myanimelist-nekopoi-scrapper/issues)
- **Discussions**: [GitHub Discussions](https://github.com/TheKingTermux/myanimelist-nekopoi-scrapper/discussions)

---

**Disclaimer**: This tool is for educational and personal use only. Respect website terms of service and local laws. The developers are not responsible for misuse.

*Last updated: November 2025 | Maintained by TheKingTermux*
