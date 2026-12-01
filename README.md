# GD&T Virtual Lab — simulator + interactive instruction video

**Live site:** https://nabilkhalil.github.io/GDT-VirtualLab/

| Path | What it is |
|---|---|
| `/` | Interactive instruction video: 10 chapters, synced transcript, subtitles, checkpoint questions, one-click links into each lab |
| `/GDT_VirtualLab_instruction.mp4` | The full 7 min 08 s video, 1920×1080, with narration and captions |
| `/lab/` | The GD&T Virtual Lab simulator (v1.0.0-rc.1) — `lab/?lab=assembly`, `datum`, `position`, `gage`, `form`, `ind`, `assess`, add `&embed=1` for iframes |
| `/captions.vtt` | Subtitles |
| `/poster.jpg` | Cover frame |

## How to use it

1. Open the site, watch or pick a chapter on the left.
2. Click any transcript line to jump to that moment.
3. Press **Checkpoints** to switch the quiz questions on or off; the video pauses at the end of each chapter.
4. **Try lab N →** opens the matching module of the simulator so students can follow along.

## Notes

- Everything is static: no build step, no server, no login.
- All numbers shown in the video and in the simulator are calculated by the engineering model — nothing is staged.
- Units are millimetres; the tolerancing concepts follow ASME Y14.5 (educational model, not a substitute for the standard).
- `.nojekyll` is present so GitHub Pages serves the folder as-is.
