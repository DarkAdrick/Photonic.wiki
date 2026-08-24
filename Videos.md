# Videos

![Video Playback](https://raw.githubusercontent.com/DarkAdrick/Photonic/main/screenshots/Video.png)

Photonic isn't just for photos — videos live alongside them in the same library.

## Supported formats

`.mp4` · `.mov` · `.avi` · `.mkv` · `.webm`

Videos are indexed like photos: thumbnail extracted from the first frame, dimensions and dates read from the file.

## In the app

- Grid: ▶ badge on the card
- [Detail view](Photo-Detail-View): built-in player with native controls, autoplay loop

## Playback & transcoding

Browsers can't decode every file directly. Photonic handles it smartly:

1. Streamable files (WebM, MP4/MOV with faststart metadata) play as-is
2. Problematic files start streaming immediately while being **transcoded in the background to H.264 MP4** (ffmpeg, cached) — rotation is applied automatically

> ⚠️ Transcoding requires **ffmpeg** available on your PATH.

---

Related: [360° Photos](360-Photos) · [Library & Photo Grid](Library-and-Photo-Grid)
