# Claudia Hart AR

Browser-based AR experiences replacing broken 8th Wall links. Works directly in a mobile browser via camera (works better on iOS Safari vs Chrome) Built with [MindAR.js](https://hiukim.github.io/mind-ar-js-doc/) + A-Frame.

## Live apps

| App | URL |
|---|---|
| Machiavelli | `/machiavelli/` |
| Russian Roulette | `/russian-roulette/` |
| Alice XR | `/alice-xr/` |
| Digital Combines | `/digital-combines/` |
| Alice Walking | `/alice-walking/` |
| The Looking Glass | `/the-looking-glass/` |

## Procedure! (Enter with the URLs directly)

Each app:
1. Opens the device camera automatically
2. Detects printed target images from the catalog/book
3. Plays an MP4 video overlay on top of the target

Tracking is limited to one target at a time (`maxTrack: 1`) so neighboring catalog pages don't trigger overlapping augments; all video overlays use a consistent horizontal (landscape) plane. A `keep-upright` component counter-rotates each overlay to the nearest 90° of the tracked print's on-screen angle, so augments always read horizontally even when a wallpaper tile or compiled target is rotated. Videos found before the sound tap start playing on the tap (`ar-user-ready` event) instead of staying black. The tap also play()+pause()s every asset video to satisfy iOS's per-element gesture rule — without this, only the first trackable found plays with audio and later ones stall silent, because iOS only allows unmuted scripted playback on elements that have played inside a user gesture.

## Folder structure

```
<app-name>/
  index.html                  ← AR experience (self-contained, no build step)
  image-targets/
    targets.mind              ← compiled MindAR target file (all targets combined)
    <name>.mind               ← individual compiled targets (for reference)
    <name>_target.jpeg        ← source images used for compilation
  src/assets/                 ← video files (MP4)
  videos/                     ← video files for digital-combines
```

## Targeting key

### Machiavelli (9 targets)
Image targets compiled in order `1_target` → `9_target`. Videos: `src/assets/1.mp4` – `9.mp4`.

### Russian Roulette (1 wallpaper target, 8 videos)
One target: a full catalog page of the Russian Roulette wallpaper. The medallion pattern repeats, so per-medallion targets cross-matched against every repeat (overlapping, rotated augments); a single large target spanning several repeats avoids this. Each `targetFound` plays a random video from `rr-english/src/assets/` — the roulette.

The deployed `targets.mind` is compiled from `wallpaper_target_print.jpg`, a 9×9-medallion square block (980×980) cut from a perspective-rectified photo of the actual printed catalog page 53 — not from the digital artwork (`wallpaper_target.png`, kept for reference). The augment is a square (1×1 target unit) quote video over one block; the `video-roulette` component also steps the video a whole block at a time when its center drifts off-screen (the repeating pattern lets MindAR's tracker swim between identical blocks without ever firing `targetLost`, so panning along a wall would otherwise never change the quote) — each block step spins a new quote. Because the pattern is self-similar, MindAR only matches when the target's appearance is very close to what the camera sees: a target compiled from the digital file matched only screens/other digital copies and never the physical print (halftone + lighting shift every descriptor, and the ratio test rejects ambiguous repeats). The print-photo compile matches both the physical book (even at an oblique angle) and the digital render. If tracking degrades for a future print run, re-shoot one frontal photo of the printed page, rectify, recompile.
To switch language: change video paths in `index.html` to `rr-chinese/` or `rr-silent/`.
The old 8 per-medallion compiled targets remain at `russianroulette/image-targets/0*.mind`.

### Nue Morte (1 target, green-screen video)
The video is green-screen footage; a `chroma-video` ShaderMaterial keys out the green (greenness = g − max(r,b), smoothstep alpha, despill) so the sculpture floats over the round plate with a transparent background.

- **Target:** compiled from `image-targets/nue-morte_target.jpeg`, a 930px square cut from inside the plate (diameter 1325px; artwork from `targets/digital-combines-hermitage-image-targets/nue-morte-round-dish_original.jpeg`). The first target included the plate's rim on a black background, which doesn't exist on a real table, so tracking kept dropping and the video flickered. Keep the rim and background out of any recompile.
- **Size:** the `scale` on the overlay. 1.29 makes the wreath 85% as wide as the plate; 1.52 would match the plate.
- **Rotation:** `keep-upright` here only turns once the viewer is 60° round, not 45°, so the video doesn't flip back and forth near a diagonal.
- **Lens correction:** same `LENS_DEGREES` patch as The Looking Glass.
- **Video:** `nue-morte_superCompressed.mp4` (HEVC, 3 MB) plays where supported, otherwise `nue-morte.mp4` (H.264).

### Alice XR (4 targets)
| Target | Video |
|---|---|
| linear-leather | 9square.mp4 |
| paint-effects-bamboo | miniature-horse.mp4 |
| paint-effects-bamboo-inverted | eat-fb.mp4 |
| qr | cupcake.mp4 |

### The Looking Glass (6 plates: five 3D sculptures and the Nue Morte video)
Five square plates each get a 3D sculpture standing on them; the round Nue Morte plate gets its green-screen video. `image-targets/targets.mind` is all six targets merged, in this order (`linear-leather` and `qr` come from `alice-xr/`, `nue-morte` from `nue-morte/`, and the other three are kept as separate `.mind` files beside it):
| Target | Artwork | Alignment |
|---|---|---|
| linear-leather | models/linear-leather-still-life-guitar.glb | exact |
| emoji-tartan | models/matisse-still-life.glb | `side: 1.038; shift: 0.008 0` |
| mirror-glitch | models/henri.glb | exact |
| qr | models/flower-matrix.glb | exact |
| random-glitch | models/RandomGlitchPicassos_scale_app.glb | `turn: 270; side: 1.028; shift: 0 0.012` |
| nue-morte | videos/nue-morte_superCompressed.mp4 (fallback nue-morte.mp4) | – |

Each GLB carries a copy of its own plate's artwork, and the pairings match the original 8th Wall export. The two Alice XR bamboo patterns are not used here.

- **Swapping a model:** drop the `.glb` in `models/` and change `src` on its plate in `index.html`. The `plate-sculpture` component sizes it. If the GLB has a flat square of plate artwork (a material named `…plate…` or `…ground…`), that square is scaled to cover the printed plate exactly; otherwise the model is centred and fitted.
- **`turn`, `side`, `shift`:** line the GLB's plate artwork up with the compiled target when the two differ. The Picassos artwork is a quarter turn round from its target, and the emoji-tartan target is a slightly tight crop of the plate. Recompiling a target from a different crop or rotation means re-checking these.
- **`ground: keep` / `shadow`:** `keep` shows the GLB's own plate artwork (use when it matches the print). `shadow` hides it and casts a blue shadow on the real plate.
- **Lens correction:** MindAR assumes a 45° camera, but phones see about 63° along the longer side, which makes upright models lean and slide off the plate at an angle. `LENS_DEGREES` corrects this by patching MindAR's `_resize`, so re-check it if MindAR is ever upgraded from 1.2.5.
- **`filterBeta: 1`** (the video apps use 0.01) so artworks keep up as you walk around a plate. Lower it if they look shaky on a phone.
- **Nue Morte** uses the same video components, size and target as the standalone `nue-morte/` page (see below), which still works on its own. Changes to one need copying to the other, including a recompiled target.
- **Merging target files** without recompiling, in the browser with MindAR loaded: `const m = new MINDAR.IMAGE.Compiler(); m.data = [...a, ...b]; m.exportData()`, where `a` and `b` come from `new MINDAR.IMAGE.Compiler().importData(buffer)`.

### Alice Walking (11 targets)

### Digital Combines (10 targets)
Content taken from the original 8th Wall export (`digital-combines-hermitage-wallpaper-2021-plus-alice-dishes-2014`): wallpaper targets get video overlays, dish targets get 3D models.
| Target | Augment |
|---|---|
| ZigZagClothNoise | videos/og-15.mp4 |
| WeirdEastern | videos/og-8.mp4 |
| RedArp | videos/og-6.mp4 |
| QR_1000DPI | models/flower-matrix.glb |
| Random-Glitch-Plate | models/glitch-picassos.glb |
| MirrorGlitch_9.1inch | models/henri.glb |
| LinearLeather_9.1inch | models/linear-leather-still-life-guitar.glb |
| emoji-tartan | models/matisse-still-life.glb |
| JoyfulNoiseOrange | videos/og-16.mp4 |
| nue-morte-round-dish | models/nue-morte-round.glb |

Audio: the 8th Wall export shipped all four `og-*` videos with silent audio tracks. All four were replaced with Claudia's re-compressed English-voiced versions (Dec 2026, from `DigitalCombines_Very Compressed OG_6,8,15,16_ENG`). The Russian Roulette English set (`og2`–`og10`) and all nine Machiavelli videos were likewise replaced with her re-compressed versions (~1/5 the size, same aspect ratios), mapped by trackable number from `MachiavelliSuperComprs_Anim` and `RussianRoulette_Very Compressed OG_..._ENG`.


<!-- ## Testing locally

```bash
python3 -m http.server 8080
# Open http://localhost:8080/machiavelli/
``` -->


<!-- ## Deployment (GitHub Pages)

Push to `main`. Enable Pages at **Settings → Pages → Branch: main / root**. -->

Apps are live at `https://keiiwia.github.io/claudia-hart-ar/<app-name>/`.

<!-- ## QR code redirect

QR codes in printed catalogs were created via qr-code-generator.com (dynamic QR). Log in and update each code's destination URL to the corresponding GitHub Pages URL above. The printed QR code does not need to change. -->

## Video files & Git LFS

All `.mp4` files are stored in Git LFS (see `.gitattributes`).

```bash
ffmpeg -i input.mp4 -crf 28 -preset fast -movflags +faststart output.mp4
```
