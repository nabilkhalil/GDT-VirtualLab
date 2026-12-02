# GD&T Virtual Lab — simulator + interactive graphic guide

**Live site:** https://nabilkhalil.github.io/GDT-VirtualLab/

| Path | What it is |
|---|---|
| `/` | **Interactive graphic guide** — 10 chapters, 64 steps. Each step is a real screenshot with a numbered hotspot, a magnified close-up of that control and a one-line explanation. Click a hotspot or a step; arrow keys and swipes work too. |
| `/video.html` | The 7-minute narrated instruction video: 10 chapters, synced transcript, subtitles, checkpoint questions, one-click links into each lab |
| `/hls/` | The video, segmented for streaming (7 min 08 s, 1920×1080, captions burned in) |
| `/g/` | The guide's screenshots (WebP, 1600 px wide, one per screen) |
| `/lab/` | The GD&T Virtual Lab simulator (v1.0.0-rc.1) — `lab/?lab=assembly`, `datum`, `position`, `gage`, `form`, `ind`, `assess`; add `&embed=1` for iframes |
| `/captions.vtt` | Video subtitles (toggle with CC) |
| `/poster.jpg` | Video cover frame |

## How to use the guide

1. Pick a chapter on the left (on a phone: the drop-down at the top).
2. Each chapter opens on the whole screen, then walks through its controls one hotspot at a time.
   The highlighted control is ringed, the rest of the screen dims, and the close-up panel on the right
   shows that control magnified so nothing is too small to read.
3. `←` `→` move between steps, `↑` `↓` between chapters; on a phone, swipe the screenshot.
4. **Open this lab →** opens the matching module of the simulator, at the same state the step describes.

Prefer narration? **video.html** has the same ten chapters as a 7-minute commentary track.

## Notes

- Everything is static: no build step, no server, no login.
- The guide images are WebP so the whole guide is about 2.4 MB; the video is segmented (HLS) so each file stays small.
- All numbers shown in the guide, the video and the simulator are calculated by the engineering model — nothing is staged.
- Units are millimetres; tolerancing follows ASME Y14.5 as an educational model, not a substitute for the standard.
- `.nojekyll` is present so GitHub Pages serves the folder as-is.
