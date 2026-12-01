# GD&T Virtual Lab — simulator + interactive instruction video

**Live site:** https://nabilkhalil.github.io/GDT-VirtualLab/

| Path | What it is |
|---|---|
| `/` | Interactive instruction video: 10 chapters, synced transcript, subtitles, checkpoint questions, one-click links into each lab |
| `/hls/` | The instruction video, streamed as short HLS segments (7 min 08 s, 1920×1080, narrated, captions burned in) |
| `/lab/` | The GD&T Virtual Lab simulator (v1.0.0-rc.1) — `lab/?lab=assembly`, `datum`, `position`, `gage`, `form`, `ind`, `assess`; add `&embed=1` for iframes |
| `/captions.vtt` | Subtitles (toggle with CC) |
| `/poster.jpg` | Cover frame |

## How to use it

1. Open the site, then watch or pick a chapter on the left.
2. Click any transcript line to jump to that moment.
3. **Checkpoints** switches the quiz questions on or off; the video pauses at the end of each chapter.
4. **Try lab N →** opens the matching module of the simulator in a new tab, so students can follow along.

## Notes

- Everything is static: no build step, no server, no login.
- The video is segmented (HLS) so each file stays small in the repository; any modern browser plays it through `hls.min.js`.
- All numbers shown in the video and in the simulator are calculated by the engineering model — nothing is staged.
- Units are millimetres; tolerancing follows ASME Y14.5 as an educational model, not a substitute for the standard.
- `.nojekyll` is present so GitHub Pages serves the folder as-is.
