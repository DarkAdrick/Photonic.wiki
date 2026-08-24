# Cleaning

![Cleaning](https://raw.githubusercontent.com/DarkAdrick/Photonic/main/screenshots/Cleaning.png)

The **Cleaning** sidebar view finds problems in your library. Click **Analyze** to start — progress is shown live (counting → analyzing → done).

## Four tabs

| Tab | What it detects | Badges |
|---|---|---|
| **Duplicates** | Exact copies — identical MD5 hash, grouped by content | — |
| **Blurry** | Out-of-focus shots (sharpness score < 50) | *Very blurry* (< 15) / *Blurry* |
| **Similar** | Near-duplicates via perceptual hashing (burst shots, re-edits) | — |
| **Bad** | Quality defects | *Black* / *White* / *Underexposed* / *Overexposed* |

Each group shows its size ("N identical files — X.X MB each").

## Deleting results

1. **Check** the items you want gone
2. Right-click → **Delete Selected**
3. Confirm: *"This action cannot be undone. The N files will be permanently removed."*

Deletion removes the file from disk, the thumbnail cache and the database.

> 💡 Deleting duplicates of large videos can free a lot of disk space — check **Total Size** in [Statistics](Statistics) before and after.

---

Related: [Statistics](Statistics)
