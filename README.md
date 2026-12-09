# MediaSyncView

**Compare AI images & videos with perfectly synchronized zoom and playback.**

## ▶ [Open MediaSyncView online](https://rogala.github.io/MediaSyncView/MediaSyncView.html)

Runs right in your browser, on a computer or a phone: nothing to download or install. Your files are not uploaded anywhere; they are opened locally in the browser.

Prefer to work offline? The whole app is a single HTML file plus the bundled `p5.min.js`: no server, no build step (see [How to use](#how-to-use)).

Based on [MediaSyncer by WhatDreamsCost](https://github.com/WhatDreamsCost/MediaSyncer), GPL-3.0.

---

## What it does

Drop multiple images or videos into the window. Everything stays in sync — playback, scrubbing, zoom, and pan apply to all files at once. Useful for comparing AI model outputs, render iterations, or video takes side by side.

- Synchronized playback and frame-stepping across all loaded videos
- Synchronized zoom and pan — zoom in on one detail, all files follow (zoom follows the cursor; files of different resolutions stay aligned)
- Split View for two-file comparison with a draggable divider
- Difference mode — highlights pixel differences between two files; amplify ×1–×20 and heatmap view
- Overlay mode — blend file B over file A with adjustable opacity
- Hold `X` to instantly swap A and B (quick flicker comparison)
- Tile comparison — 2×2 / 3×3 / 4×4 checkerboard of two files; hover a tile to peek at the other one
- Loupe — circular magnifier (4×) for a single file
- Annotation — draw over the view with a pencil (9 colors, adjustable size)
- Save screen — export the current view (with drawings) as PNG
- Focus mode — middle-click a file to expand it to the full canvas
- Grid layout from 1 to 4 rows or automatic, up to 32 files at once; drag files to reorder
- Playback speed control (0.1× to 2×), looping, global and per-video mute
- Generation info — reads prompt, seed, steps, CFG, sampler, model, LoRA… from PNG files made in Automatic1111 / Forge / ComfyUI / Fooocus and highlights what differs between files
- Per-video trim — shift a clip by frames to line up videos that start at different moments
- A–B loop — repeat any part of the timeline
- Record the comparison (including drawings) to MP4 / WebM
- Paste images from the clipboard (Ctrl+V)
- Touch: pinch to zoom, drag the split divider, draw with a finger or pen
- File details on hover — resolution, megapixels, file size, format; duration and FPS for videos
- Automatic FPS: read exactly from MP4/MOV headers, otherwise measured during playback
- Offline-capable — `p5.min.js` is included in the repository
- Dark and light themes
- UI language auto-detected from browser settings (9 languages)

---

https://github.com/user-attachments/assets/bcd13bc7-c193-42d2-a133-2462f99c12b8

## How to use

**Online (fastest):** open https://rogala.github.io/MediaSyncView/MediaSyncView.html: it starts immediately, also on phones. Files stay on your device.

**Local / offline:** Download `MediaSyncView.html` and `p5.min.js` (v2.4.0, included in this repository) into the same folder and open the HTML file in any modern browser. If `p5.min.js` is missing, the page loads it from the official CDN automatically (internet required):
```
https://cdn.jsdelivr.net/npm/p5@2.4.0/lib/p5.min.js
```

The UI fonts are loaded from Google Fonts. Without internet the page still works, using fallback system fonts.

**Loading files:** drag & drop files onto the canvas, click the empty canvas, press `O`, use the Open button, or paste an image with Ctrl+V.

### Mouse
| Action | Result |
|--------|--------|
| Scroll | Zoom (synchronized) |
| Drag a file | Reorder in the grid |
| `x` in the top-right corner of a file | Remove that file |
| Speaker icon in the bottom-right corner of a video | Mute / unmute that video |
| Middle click | Focus mode on / off |
| Drag the green divider | Move the split in Split View |
| Click a value in Generation info | Copy it |

### Phone / tablet
The layout adapts to phones: the transport bar (seek, frame step, play, time) is on top, and all tools are in one row you scroll sideways; menus open as bottom sheets. On a phone with no video loaded, only the tools row is shown.

| Gesture | Result |
|--------|--------|
| Tap the empty screen | Open files |
| Double tap a file | Focus mode on / off |
| Pinch | Zoom |
| Two-finger drag | Move the zoomed picture |
| Drag a file | Reorder in the grid |
| Hold the **A ⇄ B** button | Swap A and B |
| **A–B** button | Set loop points and trim the last touched video |

https://github.com/user-attachments/assets/b1ba0b5e-fc57-48ec-ac05-063f7ac86946

---

## Supported formats

**Images:** JPEG, PNG, WebP, AVIF, GIF (static), BMP, SVG, ICO, APNG

**Video containers:** MP4, WebM, Ogg, MKV, MOV (H.264)

**Video codecs:** H.264 (AVC), VP8, VP9, AV1, H.265 (HEVC — hardware support required)

**Audio codecs:** AAC, MP3, Opus, Vorbis, FLAC, PCM (WAV)

Browser support for specific codecs varies. MP4/H.264 and WebM/VP9 have the widest compatibility.

---

https://github.com/user-attachments/assets/3c3ec736-a75d-4366-97ba-30734cb4bfe8

## Keyboard shortcuts

### Playback
| Key | Action |
|-----|--------|
| `Space` | Play / Pause all |
| `←` `→` or `,` `.` | Step one frame |
| `Home` / `End` | Go to start / end (or A / B of the loop) |
| `[` / `]` | Set A–B loop start / end |
| `\` | Clear A–B loop |
| `-` / `=` | Trim the video under the cursor by one frame (`Shift` — 10 frames); in comparison modes — file B |
| `Backspace` | Reset trim of the video under the cursor |
| `6` | Loop |
| `7` | Playback speed |
| `0` | Mute / unmute all |

### View
| Key | Action |
|-----|--------|
| `Scroll` | Zoom |
| `1` `2` `3` `4` | Grid rows |
| `8` | Loupe (single file only) |
| `F` / `F11` | Fullscreen |
| `P` | Toggle panel |
| `Middle click` | Focus on one file |
| `Esc` | Exit annotation / loupe / focus, close dialogs |

### Compare (2 files)
| Key | Action |
|-----|--------|
| `9` | Split view |
| `D` | Difference (amplify / heatmap in its menu) |
| `Q` | Tile comparison |
| `B` | Overlay with opacity |
| `X` (hold) | Swap A and B |

### Other
| Key | Action |
|-----|--------|
| `I` | Generation info (PNG metadata) |
| `A` | Annotation / pencil |
| `S` | Save screen as PNG |
| `R` | Start / stop video recording |
| `Ctrl+V` | Paste image |
| `O` | Open files |
| `5` | Clear all |
| `T` | Dark / light theme |
| `H` | Help (press again to close) |

Shortcuts are ignored while Ctrl, Alt or Cmd is held, so browser shortcuts (Ctrl+F, Ctrl+S, …) keep working.

---

## Localization

The UI language is detected automatically from the browser. Supported languages:

| Code | Language |
|------|----------|
| `en` | English |
| `uk` | Ukrainian |
| `de` | German |
| `fr` | French |
| `es` | Spanish |
| `it` | Italian |
| `pt` | Portuguese (including pt-BR) |
| `zh` | Chinese (Simplified) |
| `ja` | Japanese |

To add a new language: copy any block in the `I18N` object inside the HTML file, change the key (e.g. `ko`), translate the values.

---

## About p5.min.js

`p5.min.js` is the graphics engine that powers MediaSyncView. It handles canvas rendering, synchronized drawing, zoom, and pan.

- Developer: [Processing Foundation](https://p5js.org) (non-profit, USA)
- Version: 2.4.0 (unmodified)
- License: [LGPL 2.1](https://github.com/processing/p5.js/blob/main/license.txt) — p5.js is distributed under its own license, separate from MediaSyncView's GPL-3.0
- Size: ~1 MB
- The library runs entirely in the browser — no data collection. On start, p5.js 2.x tries to load its own error-message translations (`./<language>.json`, then from the jsDelivr CDN); a missing file is harmless

MediaSyncView first looks for `p5.min.js` in the same folder. If not found, it loads from the official CDN automatically.

---

### Key Updates:

**09.12.2026 — v4.0.3**
* Fooocus: shows the prompts you typed (not the style-expanded ones) and no longer lists LoRAs twice. Tested on a real Fooocus v2.5.5 image.

**09.12.2026 — v4.0.2**
* Generation info now also reads **Fooocus** PNGs (its own JSON format and the A1111-style one).

**03.12.2026 — v4.0.1**
* **Fixed:** tapping the empty screen on a phone did not open the file picker. The hidden drawing layer was lying over the picture and catching all taps (gestures on files did not work either); it now appears only while drawing.
* Phone tool row keeps the same button order as on desktop.
* Arrows at the edges of the phone tool row show that it scrolls; tap them to scroll.
* Phones always use the dark theme. No Open, Help and Theme buttons on phones (tap the empty screen to open files; shortcuts need a keyboard), and Help no longer pops up on the first visit from a phone.

**03.12.2026 — v4.0**
* **Phone layout:** the panel no longer disappears below the screen (the browser address bar was covering it). Transport on top, scrollable tool row with 42 px buttons, menus as bottom sheets, safe areas for notches.
* **Gestures:** double tap for focus, two-finger pan, drag to reorder, tap the speaker / `x` on a file.
* **New buttons:** A–B loop and trim menu (also on desktop), hold-to-swap A ⇄ B and Fullscreen on touch screens.
* iPhone: videos play inline and the sound buttons work (`muted` instead of volume).
* **p5.js updated from 1.9.4 to 2.4.0** (mouse and touch handling adapted to the new pointer-event API).
* Help shows a touch gestures section on touch screens. On narrower desktop windows the panel wraps to a second row instead of scrolling.

**03.12.2026 — v3.0.1**
* Generation info and Record buttons now have their own colors (indigo / red).

**03.12.2026 — v3.0**
* **Generation info (I):** prompt, negative prompt, seed, steps, CFG, sampler, scheduler, model, LoRA, size from Automatic1111 / Forge / ComfyUI / Fooocus PNGs, side by side, with differences highlighted; click to copy.
* **Difference mode:** amplify ×1–×20 and heatmap.
* **Overlay mode (B):** blend two files with adjustable opacity. **Hold X** to swap A and B in any view.
* **Per-video trim (− / =)** to align clips, and **A–B loop ([ / ])**; videos stay in sync during playback.
* **Record video (R):** saves what is on the canvas, including drawings, as MP4 (or WebM).
* **Paste images (Ctrl+V)**, **Home / End**, **, / .** for frame steps, a notice when the 32-file limit is reached.
* Difference, tile and overlay modes follow zoom and pan.
* Touch support: pinch to zoom, split divider and drawing work with fingers and pens.
* New round per-video sound button.


**03.12.2026 — v2.2**
* **Zoom follows the cursor** in every grid cell and in Split View; pan stays consistent across files of different resolutions.
* **File details on hover:** resolution, megapixels, size and format; duration and FPS for videos (localized in all 9 languages).
* **Exact FPS from MP4/MOV** headers, with playback-based measurement as a fallback; the FPS field accepts fractional values (23.976, 29.97…).
* Based on ideas and code from [PR #1](https://github.com/Rogala/MediaSyncView/pull/1) by [Pablo Gil](https://github.com/pgilfernandez) — thank you!

**03.12.2026 — v2.1.1**
* Tile comparison is now a true checkerboard for 2×2 and 4×4 grids (was vertical stripes).

**03.12.2026 — v2.1 (fixes)**
* Drag & drop of files onto the canvas works again (it was lost in v2.0).
* Keyboard shortcuts no longer hijack browser shortcuts such as Ctrl+F / Ctrl+S / Ctrl+A.
* Stepping or seeking to the last frame while paused no longer jumps back to the start.
* One wheel tick now zooms one step (was applied twice).
* Loupe now shows the correct area when zoomed in.
* Saved PNG keeps drawings aligned on high-DPI / scaled displays.
* Shortcuts keep working after using the speed or seek slider.
* Translations proofread: restored accents (de/fr/es/it/pt), fixed Spanish text in Portuguese, localized remaining strings.
* License file corrected to GPL-3.0 to match the upstream MediaSyncer project.

**12.04.2026 — v2.0**
* **Difference mode (D):** pixel-difference view of two files.
* **Tile comparison (Q):** 2×2 / 3×3 / 4×4 checkerboard of two files with hover preview of the opposite file.
* **Annotation (A):** pencil drawing over the view with color and size options.
* **Save screen (S):** export the current view as PNG, including drawings.
* **Loupe (8):** circular magnifier for a single file.
* Help is shown automatically on the first visit.

**08.04.2026**
* **Media Focus Mode:** Added the ability to expand media to full canvas using the middle mouse button. Seamless exit via Escape or toggle click, with automatic focus reset upon media removal.
* **Automatic FPS Detection:** Implemented an intelligent detection algorithm using `requestVideoFrameCallback` to analyze and set the correct frame rate upon video loading.
* **UI/UX Overhaul:** Significant interface improvements, including larger buttons, icons, and fonts for better accessibility. Optimized high-contrast themes (pure black/white text) and improved visual feedback for active zoom levels.
* **Localization & Refactoring:** Standardized Ukrainian localization to `uk` code, removed hardcoded UI strings, and updated tooltips across all 8 supported languages.
* **Enhanced Monitoring:** Redesigned frame counter and timer displays for improved visibility and precision during playback.

https://github.com/user-attachments/assets/f2dd5764-9ec7-461d-808e-d5aa63d0d529

---

## License

GPL-3.0

Based on [MediaSyncer](https://github.com/WhatDreamsCost/MediaSyncer) by [WhatDreamsCost](https://github.com/WhatDreamsCost).
