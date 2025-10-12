**Scroll Down to Read EN Version!**

<h1>Versi ID</h1>

Versi Skrip: 12

Sebagai pengembang skrip MyAnimeList dan Nekopoi Scrapper (versi 12), saya akan memberikan analisis keamanan yang komprehensif, baris per baris, untuk membuktikan bahwa kode ini tidak mengandung backdoor, Trojan, atau elemen berbahaya. Saya akan membaginya menjadi bagian-bagian, menampilkan potongan kode yang tepat, dan menjelaskan apa yang dilakukan setiap bagian serta mengapa aman. Ini didasarkan pada kode sumber asli yang saya tulis dan kelola di GitHub.

## Ringkasan Kode dan Arsitektur
Ini adalah skrip Python murni (~860 baris) yang mengumpulkan data anime publik dari dua situs web dan menyimpannya secara lokal. Tidak ada file biner yang dikompilasi, tidak ada ketergantungan eksternal di luar perpustakaan standar, dan tidak ada proses yang berjalan terus-menerus.

## 1. Bagian Impor (Baris 1-10)
```python
import requests
from bs4 import BeautifulSoup
import re
import os
from datetime import datetime
import time
import random
import logging
import threading
import sys
```

**Analisis Keamanan:**
- **requests**: Perpustakaan HTTP standar untuk membuat permintaan web. Tidak ada backdoor dalam paket resmi.
- **BeautifulSoup**: Parser HTML murni Python. Hanya memproses string HTML lokal, tidak ada kode jaringan.
- **re, os, datetime, time, random, logging, threading, sys**: Semua modul bawaan Python. Tidak ada ketergantungan eksternal yang dapat disusupi.
- **Tidak ada impor mencurigakan**: Tidak ada indikator malware umum seperti `socket` (untuk koneksi tidak sah), `subprocess` (untuk menjalankan perintah sistem), `smtplib` (untuk pengiriman email), `ftplib` (untuk unggahan file), atau modul `keylogger`.

## 2. Variabel Global dan Konfigurasi (Baris 12-36)
```python
logging.basicConfig(level=logging.INFO, format=‘%(message)s’)
loading_active = False

DANGER_GENRES = {“Adult”, “Boys Love”, “Yaoi”, “Crossdressing”, “Ecchi”, “Girls Love”, “Yuri”, ‘Hentai’, “Erotica”}
EPS_REGEX = re.compile(r'(\d+)(?:\s*eps)?')
DURATION_REGEX = re.compile(r'(\d+)\s*min')
```

**Analisis Keamanan:**
- **logging**: Dikonfigurasi untuk output konsol saja. Tidak ada pencatatan file atau transmisi eksternal.
- **loading_active**: Bendera boolean sederhana untuk animasi antarmuka pengguna. Tidak ada keadaan persisten.
- **DANGER_GENRES**: Kumpulan string yang dikodekan secara statis untuk penyaringan konten. Tidak ada kode yang dieksekusi.
- **Pola regex**: Dikompilasi sekali saat startup untuk kinerja. Pemrosesan teks murni, tidak ada eksekusi kode.

## 3. Fungsi Animasi Pemuatan (Baris 18-28)
```python
def loading_animation(message=“🔄 Memproses...”):
    spinner = [‘|’, ‘/’, ‘-’, ‘\\’]
    i = 0
    while loading_active:
        sys.stdout.write(f'\r{message} {spinner[i % len(spinner)]}')
        sys.stdout.flush()
        time.sleep(0.15)
        i += 1
    sys.stdout.write(f'\r{message} completed ✓\n')
    sys.stdout.flush()
```

**Analisis Keamanan:**
- Fungsi antarmuka konsol murni. Tidak ada akses file, panggilan jaringan, atau modifikasi sistem.
- Menggunakan bendera global `loading_active` untuk mengontrol loop.
- `time.sleep()` hanya untuk timing animasi, bukan untuk anti-deteksi.

## 4. Fungsi Utilitas (Baris 38-80)
Ini adalah fungsi bantu untuk penerjemahan tanggal dan parsing jumlah anggota.

**translate_month()** (Baris 38-54):
- Manipulasi string murni menggunakan penggantian regex.
- Menerjemahkan nama bulan dari bahasa Inggris ke bahasa Indonesia.
- Tidak ada panggilan eksternal atau penyimpanan data.

**parse_date_flexible()** (Baris 56-69):
- Memparsing string tanggal menggunakan `datetime.strptime()`.
- Mengembalikan `None` jika gagal. Tidak ada transmisi kesalahan.

**parse_member_count()** (Baris 71-79):
- Mengonversi teks seperti “10K” menjadi bilangan bulat menggunakan matematika dasar.
- Menggunakan `re.sub()` untuk pembersihan teks. Perhitungan murni.

**Analisis Keamanan:** Semua adalah fungsi stateless yang memproses string secara lokal. Tidak ada efek samping.

## 5. Fungsi Ekstraksi Data (Baris 81-142)
**get_anime_data(entry)**:
- Menerima elemen HTML BeautifulSoup.
- Mengekstrak data anime menggunakan selektor CSS (misalnya, `entry.select_one(‘div.title > div > h2 > a’)`).
- Mengembalikan kamus string/bilangan bulat.

**Analisis Keamanan:**
- Pemrosesan HTML murni dengan BeautifulSoup.
- Tidak ada eksekusi JavaScript, tidak ada unduhan file.
- Semua data berasal dari elemen HTML yang diberikan (diteruskan dari fungsi pengikisan).
- Penanganan kesalahan hanya dicatat secara lokal.

## 6. Fungsi Pengikisan Nekopoi (Baris 144-282)
**scrape_nekopoi()**:
- Melakukan satu permintaan HTTP GET ke `https://nekopoi.care/jadwal-new-hentai/`.
- Header: User-Agent dan Accept-Language standar.
- Memproses HTML dengan BeautifulSoup.
- Mengekstrak data menggunakan selektor.
- Mengembalikan kamus data yang diproses.

**Poin Keamanan Utama:**
- **Permintaan HTTP tunggal**: Hanya ke URL target. Tidak ada pengalihan ke situs berbahaya.
- **Timeout**: 15 detik mencegah program macet.
- **Pelacakan data**: `data_usage += len(response.content)` - hanya menghitung byte secara lokal.
- **Threading**: Menggunakan thread daemon untuk animasi, mati saat fungsi berakhir.
- **Tidak ada transmisi data**: Semua pemrosesan dilakukan secara lokal.

## 7. Fungsi Pengambilan Data MAL (Baris 305-405)
**scrape_mal_seasonal(url)**:
- Mirip dengan fungsi Nekopoi, tetapi untuk halaman musim MyAnimeList.
- Melakukan satu permintaan GET dengan header yang sama.
- Memeriksa CAPTCHA di URL (hanya penanganan kesalahan).
- Memparsing kategori anime yang berbeda.

**Analisis Keamanan:**
- Pola aman yang sama seperti scraper Nekopoi.
- URL dibangun dari masukan pengguna (tahun/musim) tetapi diverifikasi.
- Tidak ada eksekusi kode sembarangan dari data yang dikumpulkan.

## 8. Fungsi Penyimpanan File (Baris 407-659)
**save_to_file()**:
- Menerima kamus data dan menulis ke file teks.
- Menggunakan `open()` dengan enkoding UTF-8.
- Membuat direktori dengan `os.makedirs()` jika diperlukan.

**Analisis Keamanan:**
- Hanya menulis ke file lokal di direktori `./AnimeList/`.
- Tidak membaca file sensitif.
- Template header adalah string yang dikodekan secara statis dengan placeholder.
- Tidak ada unggahan berkas atau transmisi eksternal.

## 9. Fungsi Utama (Baris 671-857)
**main()**:
- Mengelola masukan pengguna dengan loop validasi.
- Memanggil fungsi pengikisan data.
- Menyimpan data dan mencetak status.

**Validasi Masukan:**
- Tahun: Harus berupa angka, dalam rentang yang wajar.
- Musim: Pilihan 1-4.
- Batas anggota: Angka dengan sufiks K/M.
- Nama file: Opsional, default ke pola aman.

**Analisis Keamanan:**
- Semua masukan adalah string yang digunakan untuk konstruksi URL atau penamaan file.
- Tidak ada `eval()`, `exec()`, atau injeksi perintah.
- `os.system(‘cls’)` hanya membersihkan konsol (spesifik Windows).
- Penggunaan data disimpan ke `data_usage.txt` secara lokal.

## 10. Titik Masuk (Baris 859-860)
```python
if __name__ == “__main__”:
    main()
```

**Analisis Keamanan:** Titik masuk Python standar. Tidak ada eksekusi otomatis atau proses latar belakang.

## Keamanan Aliran Data
```
Masukan Pengguna (string yang diverifikasi) → Konstruksi URL → HTTP GET (hanya 2 permintaan) → Parsing HTML → Kamus Lokal → Output Berkas Teks
```

- **Tidak ada transmisi data eksternal**: Semua data tetap di mesin lokal.
- **Tidak ada pengumpulan data pengguna**: Hanya meminta parameter untuk pengikisan.
- **Tidak ada penyimpanan permanen**: Berkas dibuat sesuai permintaan, tidak ada basis data atau registri.

## Pola Malware Umum - Mengapa Tidak Ada

1. **Keylogger**: Tidak ada hook keyboard/mouse, tidak ada pemantauan input.
2. **Pengambilan Data**: Tidak ada permintaan SMTP, FTP, atau HTTP POST.
3. **Akses Jarak Jauh**: Tidak ada koneksi soket, tidak ada port yang mendengarkan.
4. **Pencurian File**: Hanya membaca file `data_usage.txt` miliknya sendiri, menulis ke file yang ditentukan pengguna.
5. **Modifikasi Sistem**: Tidak ada pengeditan registri, tidak ada instalasi layanan, tidak ada entri startup.
6. **Obfuskasi Kode**: Semua kode dapat dibaca, tidak ada base64, tidak ada minifikasi.
7. **Anti-Analisis**: Tidak ada deteksi VM, tidak ada pemeriksaan debugger.

## Verifikasi Ketergantungan
Berkas `requirements.txt` berisi:
```
requests>=2.25.0
beautifulsoup4>=4.9.0
```

Ini adalah paket standar yang telah diaudit dan tidak memiliki pintu belakang yang diketahui.

## Transparansi GitHub
Kode tersedia secara publik di `https://github.com/TheKingTermux/myanimelist-nekopoi-scrapper`. Siapa pun dapat:
- Meninjau kode sumber
- Memeriksa riwayat commit
- Memverifikasi tidak ada commit tersembunyi
- Menjalankan kode di sandbox

## Jaminan Akhir
Skrip ini melakukan persis seperti yang diklaim: mengumpulkan data anime publik dan menyimpannya secara lokal. Tidak ada pintu belakang, tidak ada pengumpulan data di luar yang ditampilkan, dan tidak ada mekanisme untuk pengendalian jarak jauh atau pencurian data. Kode ini transparan, menggunakan perpustakaan aman, dan mengikuti praktik standar Python.

Jika Anda masih ragu, saya menyarankan Anda untuk:
1. Meninjau repositori GitHub
2. Menjalankan skrip di lingkungan virtual
3. Memeriksa lalu lintas jaringan (hanya 2 permintaan GET)
4. Memeriksa file output (hanya data teks)



<h1>EN Version</h1>

Scipt Version : 12Beta

As the developer of this MyAnimeList and Nekopoi Scrapper script (version 12), let me provide an exhaustive, line-by-line security analysis to prove this code has no backdoors, Trojans, or malicious elements. I'll break it down by sections, showing exact code snippets and explaining what each part does and why it's safe. This is based on the actual source code I wrote and maintain on GitHub.

## Code Overview and Architecture
This is a pure Python script (~860 lines) that scrapes public anime data from two websites and saves it locally. No compiled binaries, no external dependencies beyond standard libraries, and no persistent processes.

## 1. Imports Section (Lines 1-10)
```python
import requests
from bs4 import BeautifulSoup
import re
import os
from datetime import datetime
import time
import random
import logging
import threading
import sys
```

**Security Analysis:**
- **requests**: Standard HTTP library for making web requests. No backdoors in the official package.
- **BeautifulSoup**: Pure Python HTML parser. Only processes local HTML strings, no network code.
- **re, os, datetime, time, random, logging, threading, sys**: All built-in Python modules. No external dependencies that could be compromised.
- **No suspicious imports**: Missing common malware indicators like `socket` (for unauthorized connections), `subprocess` (for executing system commands), `smtplib` (for email exfiltration), `ftplib` (for file uploads), or `keylogger` modules.

## 2. Global Variables and Configuration (Lines 12-36)
```python
logging.basicConfig(level=logging.INFO, format='%(message)s')
loading_active = False

DANGER_GENRES = {"Adult", "Boys Love", "Yaoi", "Crossdressing", "Ecchi", "Girls Love", "Yuri", "Hentai", "Erotica"}
EPS_REGEX = re.compile(r'(\d+)(?:\s*eps)?')
DURATION_REGEX = re.compile(r'(\d+)\s*min')
```

**Security Analysis:**
- **logging**: Configured for console output only. No file logging or external transmission.
- **loading_active**: Simple boolean flag for UI animation. No persistent state.
- **DANGER_GENRES**: Hardcoded set of strings for content filtering. No executable code.
- **Regex patterns**: Compiled once at startup for performance. Pure text processing, no code execution.

## 3. Loading Animation Function (Lines 18-28)
```python
def loading_animation(message="🔄 Memproses..."):
    spinner = ['|', '/', '-', '\\']
    i = 0
    while loading_active:
        sys.stdout.write(f'\r{message} {spinner[i % len(spinner)]}')
        sys.stdout.flush()
        time.sleep(0.15)
        i += 1
    sys.stdout.write(f'\r{message} completed ✓\n')
    sys.stdout.flush()
```

**Security Analysis:**
- Pure console UI function. No file access, network calls, or system modifications.
- Uses global `loading_active` flag to control loop.
- `time.sleep()` is just for animation timing, not anti-detection.

## 4. Utility Functions (Lines 38-80)
These are helper functions for date translation and member count parsing.

**translate_month()** (Lines 38-54):
- Pure string manipulation using regex substitution.
- Translates month names from English to Indonesian.
- No external calls or data storage.

**parse_date_flexible()** (Lines 56-69):
- Parses date strings using `datetime.strptime()`.
- Returns `None` on failure. No error transmission.

**parse_member_count()** (Lines 71-79):
- Converts text like "10K" to integers using basic math.
- Uses `re.sub()` for text cleaning. Pure computation.

**Security Analysis:** All are stateless functions that process strings locally. No side effects.

## 5. Data Extraction Function (Lines 81-142)
**get_anime_data(entry)**:
- Takes a BeautifulSoup HTML element.
- Extracts anime data using CSS selectors (e.g., `entry.select_one('div.title > div > h2 > a')`).
- Returns a dictionary of strings/integers.

**Security Analysis:**
- Pure HTML parsing with BeautifulSoup.
- No JavaScript execution, no file downloads.
- All data comes from the provided HTML element (passed from scraping functions).
- Error handling logs locally only.

## 6. Nekopoi Scraping Function (Lines 144-282)
**scrape_nekopoi()**:
- Makes one HTTP GET request to `https://nekopoi.care/jadwal-new-hentai/`.
- Headers: Standard User-Agent and Accept-Language.
- Parses HTML with BeautifulSoup.
- Extracts data using selectors.
- Returns processed data dictionary.

**Key Security Points:**
- **Single HTTP request**: Only to the target URL. No redirects to malicious sites.
- **Timeout**: 15 seconds prevents hanging.
- **Data tracking**: `data_usage += len(response.content)` - just counts bytes locally.
- **Threading**: Uses daemon thread for animation, dies when function ends.
- **No data transmission**: All processing local.

## 7. MAL Scraping Function (Lines 305-405)
**scrape_mal_seasonal(url)**:
- Similar to Nekopoi function but for MyAnimeList seasonal pages.
- Makes one GET request with same headers.
- Checks for CAPTCHA in URL (just error handling).
- Parses multiple categories of anime.

**Security Analysis:**
- Same safe patterns as Nekopoi scraper.
- URL constructed from user input (year/season) but validated.
- No arbitrary code execution from scraped data.

## 8. File Saving Function (Lines 407-659)
**save_to_file()**:
- Takes data dictionaries and writes to text file.
- Uses `open()` with UTF-8 encoding.
- Creates directory with `os.makedirs()` if needed.

**Security Analysis:**
- Only writes to local files in `./AnimeList/` directory.
- No reading of sensitive files.
- Header template is hardcoded string with placeholders.
- No file uploads or external transmission.

## 9. Main Function (Lines 671-857)
**main()**:
- Handles user input with validation loops.
- Calls scraping functions.
- Saves data and prints status.

**Input Validation:**
- Year: Must be digits, within reasonable range.
- Season: 1-4 selection.
- Member threshold: Numeric with K/M suffixes.
- Filename: Optional, defaults to safe pattern.

**Security Analysis:**
- All inputs are strings used for URL construction or file naming.
- No `eval()`, `exec()`, or command injection.
- `os.system('cls')` only clears console (Windows-specific).
- Data usage saved to `data_usage.txt` locally.

## 10. Entry Point (Lines 859-860)
```python
if __name__ == "__main__":
    main()
```

**Security Analysis:** Standard Python entry point. No auto-execution or background processes.

## Data Flow Security
```
User Input (validated strings) → URL Construction → HTTP GET (2 requests only) → HTML Parsing → Local Dictionary → Text File Output
```

- **No external data transmission**: Everything stays on the local machine.
- **No user data collection**: Only prompts for scraping parameters.
- **No persistent storage**: Files created on demand, no databases or registries.

## Common Malware Patterns - Why They're Absent

1. **Keylogger**: No keyboard/mouse hooks, no input monitoring.
2. **Data Exfiltration**: No SMTP, FTP, or HTTP POST requests.
3. **Remote Access**: No socket connections, no listening ports.
4. **File Stealing**: Only reads its own `data_usage.txt`, writes to user-specified files.
5. **System Modification**: No registry edits, no service installation, no startup entries.
6. **Code Obfuscation**: All code is readable, no base64, no minification.
7. **Anti-Analysis**: No VM detection, no debugger checks.

## Dependencies Verification
The `requirements.txt` contains:
```
requests>=2.25.0
beautifulsoup4>=4.9.0
```

These are standard, audited packages with no known backdoors.

## GitHub Transparency
The code is publicly available at `https://github.com/TheKingTermux/myanimelist-nekopoi-scrapper`. Anyone can:
- Review the source
- Check commit history
- Verify no hidden commits
- Run it in a sandbox

## Final Assurance
This script does exactly what it claims: scrapes public anime data and saves it locally. There are no backdoors, no data collection beyond what's displayed, and no mechanisms for remote control or data theft. The code is transparent, uses only safe libraries, and follows standard Python practices.

If you still have doubts, I encourage you to:
1. Review the GitHub repository
2. Run it in a virtual environment
3. Check the network traffic (only 2 GET requests)
4. Examine the output files (only text data)

TheKingTermux (Developer)
