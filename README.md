# Beatin’ Da Block Podcast — Recovery & Relaunch Toolkit

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

This repo is a one-stop kit to resurrect and modernize the Beatin’ Da Block podcast feed from legacy WordPress posts and Internet Archive (Wayback Machine) snapshots. It outputs a clean, validated RSS feed ready for Apple Podcasts, Spotify, Amazon Music, and YouTube Music.

![Podcast Cover Art](https://i.imgur.com/8DC77306-D623-4139-A921-D9D7FE33AF68_4_5005_c.jpeg)

---

## 🚀 What’s Inside
*   **Wayback Harvester (`wayback_bdb.py`)**: Crawls the Internet Archive for beatindablock.com between 2007–2016 and extracts episodes.
*   **WordPress Scraper (`beatindablock_scraper.py`)**: Pulls posts and MP3s from your old WordPress site (e.g. oneseco.wordpress.com).
*   **Merger & Enricher (`bdb_enhance_merge.py`)**: Dedupe across sources, normalize dates, infer episode numbers, fill file sizes, optional duration probing.
*   **Duration Prober (`bdb_probe_durations.py`)**: Fills in missing episode lengths and durations even when hosts block metadata.
*   **RSS Builders (`rss_builder.py` & `rss_builder_plus.py`)**: Generate a podcast-ready `podcast.xml` feed with proper iTunes tags, length, duration, and cover art.
*   **Cover Art Spec (`cover_art_spec.md`)**: Apple/Spotify/YTM guidelines to design compliant podcast artwork.

---

## 🛠 Quick Start

1.  **Clone repo and install dependencies**
    ```bash
    git clone <this-repo-url>
    cd beatindablock-tools
    pip install requests beautifulsoup4
    brew install ffmpeg   # or use your package manager
    ```

2.  **Harvest episodes**

    *Wayback (2007–2016):*
    ```bash
    python3 wayback_bdb.py --domain https://beatindablock.com --start 2007 --end 2016 --out bdb_wayback
    ```

    *WordPress:*
    ```bash
    python3 beatindablock_scraper.py --base https://oneseco.wordpress.com --query BeatinDaBlock --out bdb_wp
    ```

3.  **Merge & enrich**
    ```bash
    python3 bdb_enhance_merge.py --probe-duration --out bdb_all_enriched.csv bdb_wayback/*.csv bdb_wp/*.csv
    ```

4.  **(Optional deeper probe)**
    ```bash
    python3 bdb_probe_durations.py --in bdb_all_enriched.csv --out bdb_all_enriched_with_durations.csv
    ```

5.  **Build final RSS**
    ```bash
    python3 rss_builder_plus.py \
      --csv bdb_all_enriched_with_durations.csv \
      --site https://beatindablock.com \
      --title "BeatinDaBlock" \
      --author "Kevo the Cybersoulja & MontoyisK" \
      --owner_name "BeatinDaBlock" \
      --email hello@beatindablock.com \
      --image https://beatindablock.com/podcast-cover.jpg \
      --category "Society & Culture" \
      --explicit yes \
      --out podcast.xml
    ```

6.  **Validate & publish**

    Upload `podcast.xml` to your site (e.g., `https://beatindablock.com/podcast.xml`) and test with [Podba.se](https://podba.se) or CastFeedValidator. Then submit to Apple/Spotify/Amazon/YouTube Music.

---

## 🎨 Cover Art Requirements
*   3000×3000 px JPEG/PNG, sRGB
*   Keep file <512 KB if possible
*   High contrast, no critical edges; readable at thumbnail size
*   Use `podcast-cover.jpg` at a stable URL

See `cover_art_spec.md` for details.

---

## ⚡ Tips
*   Always back up CSVs before merging or enriching.
*   Add new episodes manually to the CSV and rebuild RSS when you publish fresh content.
*   Keep feed URL stable — directories don’t like changing RSS endpoints.
*   Trailer first: directories index faster if your feed has a short intro/trailer episode.

---

This README + scripts make the whole Beatin’ Da Block catalog portable, future-proof, and podcast directory compliant.

---

## License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.