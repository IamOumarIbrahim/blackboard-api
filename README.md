<div align="center">

# blackboard-api

**Downloads course materials and indexes external links from Blackboard Ultra using an active session without browser automation.**

![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-black)
![Language](https://img.shields.io/badge/Python-3.10%2B-black)
![License](https://img.shields.io/badge/License-MIT-black)

</div>

## What it does

- **Automates downloads:** Fetches lecture slides, assignments, and nested folder structures from Blackboard Ultra course sites.
- **Indexes web links:** Generates a structured markdown file (`_links_index.md`) for external links, recorded videos, and non-downloadable items.
- **Runs headless:** Connects directly via Representational State Transfer (REST) application programming interface (API) endpoints using saved cookies, avoiding heavy browser automation.
- **Accelerates transfers:** Uses multi-threaded parallel downloads with automatic retries and skip logic for existing files.
- **Filters content:** Targets specific academic terms or individual courses using flexible substring matching.

## Quick start

### 1. Install dependencies

```bash
git clone https://github.com/IamOumarIbrahim/blackboard-api.git
cd blackboard-api
python -m venv .venv
source .venv/bin/activate  # On Windows use: .venv\Scripts\activate
pip install requests
```

### 2. Export session cookies

Log in to your Blackboard portal in a web browser. Open Developer Tools (F12) to the Network tab, right-click any `memberships` request, and select **Copy as cURL**. Save the content as `curl.txt` and convert it:

```bash
python curl_to_cookies.py curl.txt cookies.txt
```

### 3. Run the downloader

```bash
# List all available courses
python bb_download.py --cookies cookies.txt --list-courses

# Download materials for a specific term into a custom directory
python bb_download.py --cookies cookies.txt --term Fall2026 --out "./downloads" --workers 4
```

## Usage

The command-line interface provides options to filter courses, control concurrency, and preview downloads.

| Option | Action | Default |
|---|---|---|
| `--cookies` | Set path to session cookie file | `env: BB_COOKIES` |
| `--list-courses` | Display all accessible courses and terms without downloading | `n/a` |
| `--term` | Filter by academic term name substring | `all` |
| `--course` | Filter by course name or identifier substring | `all` |
| `--out` | Set destination folder for downloaded files | `D:/Sharjah Courses` |
| `--workers` | Set number of concurrent download threads | `4` |
| `--dry-run` | Inspect course manifests and URLs without saving files | `n/a` |

<details>
<summary>Directory structure, session lifetime, and notes</summary>

### Output layout

Files are organized by academic term and course title:

```text
<out>/
└── <Semester>/
    └── <CourseNo Course Name>/
        ├── _links_index.md
        └── <content folders...>/
            └── <file>
```

### Session management

- Blackboard session cookies typically expire after three hours. If the script receives an HTTP 401 status code, re-export fresh cookies from your browser.
- Both `cookies.txt` and `curl.txt` contain private authentication credentials and are excluded by `.gitignore`. Do not share or commit these files.
- Re-running the script automatically skips files that have already been downloaded completely.

</details>

## License

Released under the [MIT License](LICENSE).
