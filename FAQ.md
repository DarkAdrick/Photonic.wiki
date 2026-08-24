# FAQ

## Does Photonic upload my photos anywhere?

**No.** Everything runs locally: the server binds to `127.0.0.1` only, the database and thumbnails live inside the app folder, and your originals are never modified unless you explicitly rotate or delete them. The only outbound requests are OpenStreetMap tiles (map view), flag images, and a GitHub release check at startup (optional anonymous launch ping).

## A 360° photo shows "WebGL is disabled"

Enable hardware acceleration in your browser (Edge/Chrome: *Settings → System → Use hardware acceleration*) and restart. See [360° Photos](360-Photos).

## A video won't play

The browser can't decode every original file directly. Photonic auto-transcodes problematic videos to H.264 MP4 in the background — this requires **ffmpeg** on your PATH and happens while the original already streams. See [Videos](Videos).

## I removed a folder — did it delete my photos?

No. Removing a folder in **Settings → Folders** only stops future scans; items already indexed remain in the library (and on disk). See [Settings](Settings).

## What's the difference between Duplicates and Similar in Cleaning?

- **Duplicates**: byte-identical files (same MD5 hash) — safe to delete copies
- **Similar**: visually near-identical shots (perceptual hash) — review before deleting

See [Cleaning](Cleaning).

## Can I use it on Linux/macOS?

Photonic targets Windows (packaged as `.exe`, window controls, Explorer integration), but the stack is Python + FastAPI: running from source with `python run.py` generally works on other OSes — unsupported, but welcome to try.

## Where does the country data come from?

GPS coordinates of your photos are reverse-geocoded offline against GeoNames during scanning — no API key, no requests.

## How do I update?

- **From source**: `git pull` then `pip install -r requirements.txt`
- **Standalone**: download the latest `Photonic.exe` from [Releases](https://github.com/DarkAdrick/Photonic/releases)

Photonic also checks for updates at startup — see the badge in the header and **Settings → Application**.
