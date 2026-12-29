# Handoff — Claudia Hart AR apps

Context document for continuing work on this repo in a new chat. Written 2026-12-29.

## Project

Kelly Su (git user `keiiwia`) maintains browser-based AR apps for artist **Claudia Hart**, replacing her dead 8th Wall apps. The apps accompany a printed retrospective catalog (OÖ Linz Kulturbuch); visitors scan QR codes in the book, point their phone at artwork/catalog pages, and AR video plays over the tracked image.

- **Repo:** `/Users/kellysu/Documents/GitHub/claudia-hart-ar`, branch `main`
- **Deploy:** GitHub Pages — `https://keiiwia.github.io/claudia-hart-ar/<app>/` (push to main = deploy, no build step)
- **Stack:** MindAR.js 1.2.5 + A-Frame 1.5.0, one self-contained `index.html` per app, assets in each app's folder
- **Reference PDF:** catalog at `/Users/kellysu/Downloads/Latest-OOE-Linz-Kulturbuch_Claudia-Hart_10_korr.pdf`
- **Artist site:** https://claudiahart.com/Linz-Retrospective

## Apps (7)

| App | Targets | Notes |
|---|---|---|
| `digital-combines/` | 4 (og-6, og-8, og-15, og-16) | "Hermitage" wallpaper; English audio |
| `ruins/` | multiple | B&W wallpaper |
| `machiavelli/` | 9 (1.mp4–9.mp4) | watch for vignette cross-matching (plaid borders) |
| `russian-roulette/` | 1 (9×9 wallpaper block) | special block-stepping logic, see below |
| `alice-xr/` | — | |
| `alice-walking/` | — | no QR in catalog |
| `nue-morte/` | 1 (pre-compiled, 1500×1500) | green-screen video + chroma-key shader, see below |

Root `index.html` is a menu page linking all apps.

## Shared patterns (all apps)

- `mindar-image` params: `filterMinCF: 0.001; filterBeta: 0.01; warmupTolerance: 2; missTolerance: 10; maxTrack: 1`
- **`play-on-target`** component: plays video on `targetFound`, pauses on `targetLost`. Plays unmuted first, falls back to muted:
  ```js
  const tryPlay = () => {
    if (!video || !visible || !window.arUserReady) return;
    video.muted = false;
    const p = video.play();
    if (p) p.catch(() => { video.muted = true; video.play().catch(() => {}); });
  };
  ```
- **iOS audio unlock** (the big audio-lag fix, Dec 2026): iOS only allows unmuted scripted `play()` on elements previously played inside a user gesture. The start-button tap handler unlocks **every** asset video (`document.querySelectorAll('a-assets video')` — NOT `'video'`, which would pause MindAR's internal camera element): unmute, `play()`, `pause()` each, then set `window.arUserReady = true`. Without this, only the first trackable had audio and later ones lagged.
- **`keep-upright`** component: throttled tick, projects target X-axis to screen, snaps `rotation.z` to nearest 90° so videos always read horizontally however the wallpaper/page is approached.
- All videos re-compressed by Claudia (Dec 2026, ~1/5 size, English audio) and already swapped in + committed.

## Russian Roulette — 9×9 block tracking (special case)

Catalog pages 52–53 show a repeating quote-medallion wallpaper. Requirement from Kelly: *the augment must fit over a 9×9-medallion square block, and panning to the next block plays the next quote.*

Key findings (hard-won, do not regress):

1. **Target must be compiled from the print's own appearance, not the digital artwork.** Self-similar wallpaper makes MindAR's kNN ratio test reject near-ambiguous matches, so a digitally-compiled target matches only near-identical pixels (screens) and never the physical print. Deployed `russian-roulette/russianroulette/image-targets/targets.mind` is compiled from `wallpaper_target_print.jpg` — a 980×980 9×9-medallion crop from a perspective-rectified photo of the actual printed page 53.
2. **`targetLost` never fires on repeating wallpaper** (tracker "swims" between identical blocks). The `video-roulette` component's `tick` handles this: every 300ms it projects the plane center to NDC; when `|x|` or `|y|` exceeds 1.05 it solves the camera-space affine for the target axes, rounds to whole target units (1 block = 1 unit), re-positions the plane by whole blocks toward view center, and spins the next quote.
3. Plane is 1×1 (square block), 8 quote videos `#v0–#v7`.

Verified in simulation (fake-camera pan rig); **not yet phone-tested on the printed book** — that's the real proof. Tuning knob if stepping is too eager/lazy: the `1.05` NDC bound in `video-roulette`'s tick.

## Nue Morte (newest app)

- Target pre-compiled by Kelly (`targets.mind`, 1 target, 1500×1500) — **no source image in repo**, so if phone tracking is weak against the physical piece, recompile from a frontal photo of the actual artwork (same recipe as RR).
- Video `videos/nue-morte.mp4` is green-screen (512×512, 29s, sound). Rendered via `chroma-video` component — THREE.ShaderMaterial on a 1×1 plane, scale 1.1:
  ```glsl
  float greenness = c.g - max(c.r, c.b);
  float alpha = 1.0 - smoothstep(0.1, 0.3, greenness);
  c.g = min(c.g, max(c.r, c.b) + 0.08); // despill
  if (alpha < 0.02) discard;
  ```
- Verified: clean keying, no green fringe, zero console errors, assets serve correctly.

## Testing technique (no phone needed)

Fake-camera rig: override `navigator.mediaDevices.getUserMedia` to return `canvas.captureStream(30)` drawing a still photo (or an animated pan over a tiled wall), then load the real app page. Lets the full MindAR pipeline run in a desktop browser. Scratchpad rigs from this session are volatile (`/private/tmp/...`) and may be gone — rebuild as needed. A local node static server (with Range support for video) was run via `.claude/launch.json` entry `ar-site`; that entry points at a scratchpad path and is intentionally uncommitted.

In-browser MindAR compiling: `import 'https://cdn.jsdelivr.net/npm/mind-ar@1.2.5/dist/mindar-image.prod.js'` in a `type="module"` script → `new MINDAR.IMAGE.Compiler()` → `compileImageTargets` → `exportData()`. Validate a `.mind` with `new MINDAR.IMAGE.Controller({inputWidth, inputHeight}).addImageTargets(url)` (returns dimensions). The Controller `detect`/`match` debug API is unusable — rely on the end-to-end rig.

Other tooling notes: no ffmpeg/poppler on this Mac; `brew install` and `npx` have been denied; use `mdls`, `sips`, `avconvert`, and browser-based pipelines. jsQR must load from `cdn.jsdelivr.net/npm/jsqr@1.4.0/dist/jsQR.js` (cdnjs 404s) and getImageData regions must be `Math.floor`'d.

## Known issues / open threads

- **Phone tests outstanding (the only real proof):**
  - Russian Roulette against printed pages 52–53: block lock + quote change when panning a block over.
  - Nue Morte against the physical artwork (target was supplied pre-compiled).
- **Duplicate catalog QR codes:** the book has 5 QR codes but pages 36, 40, and 52 share ONE printed code (`qrco.de/bdjgkc` → russian-roulette). Page 36 should be digital-combines, 40 should be ruins — likely why Claudia reported "one doesn't work at all". Fixes: new codes in a reprint, or repoint `qrco.de/bdjgkc` to a chooser landing page (Kelly said "Not now" to building one). Page 46 (`qrco.de/be5jDY` → machiavelli) and 64 (`qrco.de/bg9DE1` → alice-xr) are correct. alice-walking has no QR at all.
- **Machiavelli vignette cross-matching:** if targets confuse each other on the wall, recompile without the plaid borders.
- `.claude/launch.json` is local-only dev config; leave uncommitted.

## State at handoff

Everything is committed and pushed (working tree clean). Recent commits: `23ed386` neue morte project, `2316036` 9x9 RR tracking, `2e7069d` audio/video swaps (recompressed), `c7895a5` audio fixes for Ruins, `69b1262` rotation bugfix. README.md documents the audio fix, the RR print-compiled target + block-stepping, and the Nue Morte chroma setup.
