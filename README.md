<div align="left">

<img src="icon/logo2.jpg" alt="DanbuDL Logo" width="130" style="border-radius: 20px;">

# DanbuDL: Danbooru Downloader

**English** (You are here) | **ภาษาไทย**: [README.th.md](README.th.md)

[![Latest Release](https://img.shields.io/github/v/release/kjanard/DanbuDL?color=38bdf8)](https://github.com/kjanard/DanbuDL/releases)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![PyQt6](https://img.shields.io/badge/GUI-PyQt6-green.svg)](https://pypi.org/project/PyQt6/)
[![License: NC-SA 1.0](https://img.shields.io/badge/License-NC--SA_1.0-orange.svg)](LICENSE)
[![GitHub Repository](https://img.shields.io/badge/GitHub-kjanard%2FDanbuDL-181717.svg?logo=github)](https://github.com/kjanard/DanbuDL)

A modern Dark Mode desktop GUI for searching and downloading artworks from **Danbooru** (https://danbooru.donmai.us/), built with **Python** and **PyQt6**. Designed for polite API compliance, smooth background threading, pool/post URL downloads, and AI/LoRA dataset caption export.

[🛡️ API Compliance](#api-compliance) • [✨ Key Features](#key-features) • [🚀 Installation](#installation) • [📖 Usage Guide](#usage-guide) • [📁 Project Structure](#project-structure) • [Changelog](CHANGELOG.md) • [License](LICENSE)

---
</div>

<div align="center">
  <img src="assets/screenshot_initial.png" alt="DanbuDL Desktop GUI Interface Screenshot" style="border-radius: 12px; width: 100%; max-width: 950px; box-shadow: 0 8px 24px rgba(0,0,0,0.4);">
</div>

<br/>

> [!NOTE]
> **🛡️ Designed for Official Danbooru API Compliance**:  
> This application follows Danbooru's official guidelines from [Help:API](https://danbooru.donmai.us/wiki_pages/help:api) and [Help:User Scripts](https://danbooru.donmai.us/wiki_pages/help:user_scripts) to protect user accounts, prevent IP bans, and avoid overloading Danbooru servers.

---

## 🛡️ Danbooru API Compliance <a id="api-compliance"></a>

DanbuDL strictly follows Danbooru's official best practices:

1. **Standardized User-Agent Identification**:
   - Sends a descriptive custom `User-Agent` header such as `DanbuDownloader/1.2.1 (user: <username>; +https://danbooru.donmai.us/)` instead of spoofing a web browser.
2. **Thread-Safe Rate Limiting & Exponential Backoff**:
   - Coordinates request pacing (~1 request/second default) across worker threads using `threading.Lock()`.
   - Enforces a safe minimum delay of `0.5s` to reduce the risk of `HTTP 429 User Throttled`.
   - Automatically retries with exponential backoff on `HTTP 429`, `5xx` server errors, and transient network timeouts.
3. **Smart Autocomplete Debouncing & Caching**:
   - Debounces tag autocomplete queries by `450ms` while typing.
   - Uses a thread-safe in-memory cache (`_cache_lock`) to avoid redundant requests for repeated queries.
4. **Cursor Pagination (`page=b<id>`)**:
   - Uses cursor-based pagination (`page=b{post_id}`) for default `id_desc` searches to safely paginate deep results without hitting Danbooru's `HTTP 410 Gone` 1,000-page limit.
   - Preserves natural page ordering with numeric pagination for `pool:<id>` searches and custom `order:` tags.
5. **Secure Authentication (HTTP Basic Auth)**:
   - Sends credentials via **HTTP Basic Authentication** (RFC 7617) headers instead of exposing API keys in URL query parameters.
6. **Efficient Batch Queries**:
   - Queries collections via tag endpoints (`pool:...`) rather than sequentially scanning post IDs one by one.

---

## ✨ Key Features <a id="key-features"></a>

1. **Tag, Post URL & Pool Search**:
   - Search by tags with live **Autocomplete** color-coded by Danbooru tag category and backed by an in-memory cache.
   - Paste a direct post URL (e.g., `https://danbooru.donmai.us/posts/12345`).
   - Download entire **Danbooru Pools** by pasting a pool URL or entering `pool:31957` (ideal for manga chapters or artwork sets).
2. **Cursor Pagination (`page=b<id>`)**:
   - Fetch large result sets without running into `HTTP 410 Gone`.
   - Omits redundant `order:id_desc` on default searches so anonymous users do not waste a Danbooru tag slot.
3. **Full Content Rating Filters with "All" Toggle**:
   - One-click **All** master checkbox with bidirectional sync against individual rating checkboxes.
   - Individual options: **General (g)**, **Sensitive (s)**, **Questionable (q)**, **Explicit (e)** (also enforced for direct post URLs).
4. **Safety, Threading & Connection Pooling**:
   - Configurable Request Delay slider (`0.5s` – `3.0s`, default `1.0s`).
   - Thread-safe `HTTPAdapter` connection pooling across background fetch, download, preview, and autocomplete workers.
   - Queued Qt signal/slot worker threads (`QThread`) keep the UI responsive during network operations.
5. **Live Image Preview & Metadata Panel**:
   - Dynamic preview scaling (`resizeEvent`) when resizing the window or splitter, plus instant loading from local files once downloaded.
   - Displays Post ID, Rating badge, Artist, Character, Copyright, Resolution, File Size, Score, and Tags.
   - Quick buttons to view on Danbooru, copy tags to clipboard, and open downloaded files cross-platform (Windows, macOS, Linux).
6. **Sidecar Metadata Export (`.txt` / `.json`)**:
   - **`.txt`**: Comma-separated tag sidecar files ready for AI dataset / LoRA / Stable Diffusion workflows.
   - **`.json`**: Complete post metadata JSON returned by Danbooru.
7. **Queue & Search Management**:
   - Interrupt ongoing fetches with **Stop Search**, and control downloads with **Start**, **Pause / Resume**, and **Cancel**.
   - **Skip Existing** files for easy resuming, plus customizable `file_naming` patterns with safe fallback.
   - Right-click context menu on the queue table: **Open in Danbooru**, **Copy Post ID**, **Copy Tags**, and **Open Downloaded File**.
   - Real-time download progress bar, speed display, and activity log tab.
8. **Optional Danbooru Account Support**:
   - Enter your Danbooru Username and API Key to use your account's tag limit and permissions.

---

## 🚀 Installation & Quick Start <a id="installation"></a>

### 📋 Prerequisites
* **Python**: `3.10` or higher (tested with Python 3.10, 3.11, 3.12)
* **Git**: To clone the repository
* **OS**: Windows 10/11, macOS, or Linux (any OS supported by PyQt6)

### 📦 Step-by-Step Setup

#### 1. Clone the Repository
```bash
git clone https://github.com/kjanard/DanbuDL.git
cd DanbuDL
```

#### 2. Create & Activate a Virtual Environment (Recommended)
* **Windows (PowerShell / Command Prompt)**:
  ```powershell
  python -m venv .venv
  .venv\Scripts\activate
  ```
* **macOS / Linux**:
  ```bash
  python3 -m venv .venv
  source .venv/bin/activate
  ```

#### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

#### 4. Run the Application
```bash
python main.py
```

#### 5. Run the Test Suite (Optional)
Runs all 27 unit and integration tests (API client, rate limiter, config isolation, downloader workers, and PyQt6 UI components; live tests skip automatically if offline):
```bash
python -m unittest discover -s tests -p "test_*.py" -v
```

---

## 📖 Usage Guide <a id="usage-guide"></a>

### 1. 🔍 Tag Search & Autocomplete
* Type tags into the search box (e.g., `hatsune_miku`, `blue_archive`, `1girl`).
* **Smart Autocomplete** uses a `450ms` debounce and in-memory cache, color-coded by category:
  * 🟠 **Artist**
  * 🟢 **Character**
  * 🟣 **Copyright** (series / anime / game)
  * 🔵 **General**
  * ⚪ **Meta**
* Separate multiple tags with spaces *(note: Danbooru limits anonymous accounts to 2 tags per search)*.

### 2. 📚 Downloading Danbooru Pools
* Paste a pool URL directly into the search bar:
  ```text
  https://danbooru.donmai.us/pools/31957
  ```
* Or type `pool:31957` and press **Search Posts**. Pool order is preserved automatically when using the default sort order.

### 3. 🖼️ Downloading a Single Post URL
* Paste a post URL directly:
  ```text
  https://danbooru.donmai.us/posts/8512345
  ```
* The post metadata and preview load into the queue (respecting your selected rating filter).

### 4. 🎯 Content Rating Filters
* **All**: Toggle all four ratings at once with automatic sync.
* **General (g)**: Safe for all ages (SFW).
* **Sensitive (s)**: Mildly suggestive / swimwear.
* **Questionable (q)**: Suggestive / borderline content.
* **Explicit (e)**: Adult / NSFW (18+) content.

### 5. 🤖 Metadata Export for AI Datasets (LoRA / Stable Diffusion)
* Enable **Save Tags (.txt)** in the download settings panel and choose the format:
  * **`.txt format`**: Saves a matching `.txt` sidecar file containing comma-separated Danbooru tags (e.g., `tag1, tag2, tag3`) alongside each downloaded image.
  * **`.json format`**: Saves the full Danbooru post JSON payload.

### 6. ⚙️ Danbooru API Authentication (Optional)
* Works out of the box without logging in.
* If you have a Danbooru account (e.g., Gold/Platinum for higher tag limits):
  * Generate an API key in your [Danbooru User Profile](https://danbooru.donmai.us/profile).
  * Check **Use Danbooru Account**, enter your **Username** and **API Key**, and click **Save Auth**.
  * Credentials are stored locally in `config.json` (ignored by `.gitignore`) and sent over HTTP Basic Authentication (RFC 7617).

---

## 📁 Project Structure <a id="project-structure"></a>

```text
DanbuDownloader/
├── assets/
│   ├── check.svg              # Vector checkmark icon for UI checkboxes
│   └── screenshot_initial.png # Desktop GUI screenshot
├── icon/
│   ├── logo.jpg               # Application & window icon
│   └── logo2.jpg              # High-resolution logo artwork
├── core/
│   ├── api.py                 # Danbooru REST API client (Basic Auth, caching, pooling, retries)
│   ├── config.py              # Configuration persistence manager (config.json)
│   └── downloader.py          # Threaded FetchWorker & DownloadWorker + metadata export
├── tests/
│   ├── test_api.py            # Unit tests for DanbooruAPI
│   ├── test_config.py         # Unit tests for ConfigManager
│   ├── test_downloader.py     # Unit tests for FetchWorker & DownloadWorker
│   ├── test_ui.py             # Unit tests for PyQt6 UI & isolated config
│   └── test_integration.py    # Live Danbooru API integration tests (offline-safe)
├── ui/
│   ├── main_window.py         # Main window GUI, queue table & event handlers
│   ├── preview_panel.py       # Responsive preview panel & metadata view
│   ├── widgets.py             # Custom widgets (TagAutoCompleteLineEdit, RatingBadge)
│   └── styles.py              # Dark Mode QSS stylesheet
├── main.py                    # Application entry point
├── requirements.txt           # Python dependencies
├── config.example.json        # Example configuration template
├── .gitignore                 # Git ignore rules (excludes config.json, downloads, caches)
├── LICENSE                    # Custom Non-Commercial & Share-Alike License (NC-SA 1.0)
├── CHANGELOG.md               # Version release history
├── README.md                  # English documentation (default)
└── README.th.md               # Thai documentation
```

---

## 📝 Changelog <a id="changelog"></a>

See the full release history in [CHANGELOG.md](CHANGELOG.md).

* **v1.2.1**: Fixed true background worker threading for `PreviewLoader` and `AutocompleteWorker`, isolated `ConfigManager` in UI tests so `config.json` is never overwritten, added **Stop Search**, fixed the right-click context menu (`Copy Post ID` / `Copy Tags`), switched to cross-platform file/folder opening (`QDesktopServices`), fixed pool & custom `order:` pagination, wired `default_limit` and `file_naming` settings, formatted `.txt` sidecar tags as comma-separated values, added window/app icon, and enabled responsive preview scaling.
* **v1.2.0**: Rebranded to **DanbuDL: Danbooru Downloader**, added official logo (`icon/`), NC-SA 1.0 license, Rating "All" toggle, Danbooru Pool/Post URL support, cursor pagination (`b<id>`), thread-safe rate limiter & autocomplete caching, 27 automated tests, `.gitignore`, and full documentation.
* **v1.1.0**: Adopted Danbooru API guidelines (User-Agent, HTTP Basic Auth, exponential backoff).
* **v1.0.0**: Initial release with Dark Mode PyQt6 GUI, tag autocomplete, and multithreaded downloader.

---

## 🔮 Future Plan / Roadmap <a id="roadmap"></a>

1. **🖼️ Grid Thumbnail Gallery View**:
   - Add a toggleable thumbnail grid alongside the table view for faster visual browsing.
2. **🖱️ Expanded Right-Click Context Menu**:
   - Add more queue actions beyond the current menu (*download selected post only*, *copy post URL*, *copy artist tag*, *remove from queue*).
3. **📦 Standalone Portable Executable (`.exe`)**:
   - Package with PyInstaller including the app icon so Windows users can run it without installing Python.
4. **🔍 Advanced Search Filters**:
   - Filter results by minimum resolution (width/height), score range, and file extensions (`jpg`, `png`, `gif`, `mp4`, `webm`).
5. **🏷️ Custom Tag Blacklist / Exclude System**:
   - Global negative tag list to automatically hide or skip unwanted posts.

---

## 📜 License <a id="license"></a>

This project is released under the **Custom Non-Commercial & Share-Alike License (NC-SA 1.0)** — see [LICENSE](LICENSE) for full terms.

* 🟢 **Free for Personal & Educational Use**: Free to use, study, modify, and share for non-commercial purposes.
* 🚫 **No Commercial Use**: Selling, licensing, monetizing, or integrating into closed-source/commercial products is prohibited without written consent.
* 🔄 **Share-Alike**: Derivative works must remain open-source under the same license terms.
