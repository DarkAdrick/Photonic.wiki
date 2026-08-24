# 360° Photos

![360° Explorer](https://raw.githubusercontent.com/DarkAdrick/Photonic/main/screenshots/360Explorer.png)

Photonic detects panoramic photos automatically and opens them in an interactive viewer.

## Automatic detection

A photo is treated as 360° when:
- its camera make/model contains **THETA**, **Insta360** or **GoPro MAX**, *or*
- its aspect ratio is close to 2:1

Detected photos get a 🧭 compass badge in the [grid](Library-and-Photo-Grid).

## Viewing

- Panoramas open **directly in the interactive viewer** from the [detail view](Photo-Detail-View)
- **Drag** to look around, **mouse wheel** to adjust the field of view
- The compass button in the detail top bar toggles manually between flat and 360° rendering
- Rendered with Pannellum (WebGL) from the full-resolution file

> ⚠️ WebGL required — if you see *"This is a 360° photo but WebGL is disabled"*, enable hardware acceleration in your browser settings and restart.

## 360 videos

[360 videos](Videos) get the same treatment: drag = orientation, wheel = FOV (30–110°), looping playback.
