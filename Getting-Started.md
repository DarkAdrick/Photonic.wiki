# Getting Started

## Install & run

Requirements: **Python 3** on Windows.

```bash
git clone https://github.com/DarkAdrick/Photonic.git
cd Photonic
pip install -r requirements.txt
python run.py
```

The browser opens automatically at `http://127.0.0.1:8765`.

Prefer an installer? Download the standalone `Photonic.exe` from the [Releases](https://github.com/DarkAdrick/Photonic/releases) page — no Python required.

## Add your first folder

On first launch you'll see:

> *Welcome to Photonic — Your photos, beautifully organized. Add a folder to get started.*

1. Click **Add Folder** (bottom of the sidebar or center screen)
2. Pick a folder — scanning is **recursive**
3. Watch the progress bar in the status bar (you can cancel anytime)

Supported formats:

| Type | Extensions |
|---|---|
| Images | `.jpg` `.jpeg` `.png` `.webp` `.tif` `.tiff` `.bmp` `.gif` |
| Videos | `.mp4` `.mov` `.avi` `.mkv` `.webm` |

During the scan Photonic extracts EXIF metadata (camera, lens, GPS, dates…), computes hashes and generates thumbnails.

## Where is my data?

Everything stays local:

| Folder | Content |
|---|---|
| `data/` | SQLite database (`photonic.db`) |
| `cache/thumbnails/` | Generated thumbnails (small / medium / large) |

Your original files are **never modified** (except explicit rotations and deletions you trigger).

## Next steps

- [Interface Overview](Interface-Overview) — tour of the app
- [Tags & Collections](Tags-and-Collections) — organize your library
- [Settings](Settings) — themes and preferences
