Scipt Version : 12*

_*The version **will change** according to the version currently being developed!_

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
