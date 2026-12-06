# X-AutoScraper

Web application for automated X (Twitter) data scraping with parallel worker support, batch keyword queuing, smart hashtag expansion, and CSV export.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat-square&logo=selenium&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

---

## Features

- **Web Interface**: Browser-based UI (`http://localhost:5000`) — no CLI scripting required.
- **Parallel Scraping**: Multiprocessing support with configurable worker modes (Safe 1-worker or Aggressive up to 5 workers).
- **Smart Search**: Discovers related hashtags to expand search coverage.
- **Batch Input & Queue**: Queue multiple comma-separated keywords with optional CSV auto-merge.
- **Rich Output**: Extracts likes, retweets, replies, URLs, and timestamps.

## Getting Started

1. Clone the repository and install dependencies:
   ```bash
   git clone https://github.com/FerryCalvin/X-AutoScraper.git
   cd X-AutoScraper
   pip install -r requirements.txt
   ```
2. Create `cookies_config.json` (gitignored, never commit credentials):
   ```json
   {
     "auth_token": "your_auth_token",
     "ct0": "your_ct0_token"
   }
   ```
3. Run the application:
   ```bash
   python app.py
   ```

> **Usage Note**: Use Safe Mode (1 Worker) with reasonable delays to avoid rate-limiting or account restrictions.

## License

This project is licensed under the [MIT License](LICENSE).
