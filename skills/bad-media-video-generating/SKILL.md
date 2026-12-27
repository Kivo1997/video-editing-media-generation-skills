---
name: bad-media-video-generating
description: >-
  Turns imperfect raw phone photos and handheld videos into high-energy, agency-grade
  event and institutional videos using 100% free macOS tools (Swift, CoreGraphics,
  Apple Vision person segmentation, and FFmpeg). Use when producing social or screen
  videos from rough phone footage, applying layered kinetic typography, or iterating
  on video edits with previews-first quota control.
---

# Bad Media Video Generating

End-to-end production workflow for elevating imperfect phone footage and mixed
vertical/horizontal photos into joyful, polished, brand-aligned videos using
100% free local tools.

## 1. Hard Guardrails
- **Originals Untouched:** Always **COPY** raw media into `01_Raw-Media/{videos,photos}` — never move, rename, or alter originals in source folders (e.g., `~/Downloads`).
- **Privacy & Compliance First:** Build contact sheets of all photos and videos before editing. Exclude unrelated shots and any patients, clinical monitors, or sensitive data without explicit approval.
- **100% Free & Licensed Only:** Use only free local tools (`ffmpeg`, `swift`, macOS CoreGraphics/Vision) and free commercial/institutional music (e.g., Mixkit Stock Music Free License). Always save a `LICENSE_*.txt` record in `03_Audio-Music/`.
- **Aspect Ratio & Versioning:** Confirm target orientation (`16:9` vs `9:16`) before rendering. Never overwrite prior exports (`_v1`, `_v2`, `_v3`).

## 2. Previews-First Workflow (Save Quota)
Never run a full render on a new visual/text direction without approval:
1. **Audit & Select:** Generate contact sheets (`swift` + `AVFoundation` / `ImageIO`), verify relevance/privacy, and document rankings in `07_Review-Feedback/SHOT-LIST.md`.
2. **Preview Pass:** Render **3–4 still preview frames** (one per text style on real shots) + **one 6–8s animated sample clip** with music in `07_Review-Feedback/previews-<ver>/`.
3. **Visual Self-Check & STOP:** Inspect every preview image with `read_file`, then **stop and wait for user approval** before running the full render.
4. **Reuse Clean Assets:** Between versions, reuse already-stabilized B-roll clips instead of re-encoding them.

## 3. Elevating Rough Phone Media
- **Video Stabilization:** Apply `deshake=edge=mirror:rx=16:ry=16` (`rx`/`ry` MUST be multiples of 16) + ~5% crop-in to hide border artifacts.
- **Vertical Footage in 16:9 (Never Black Bars):**
  - Prefer **Editorial Split** (vertical media on left or right + blurred atmospheric backdrop + stacked kinetic text on the opposite side).
  - For B-roll without text, use **Blurred Pillarbox** (`boxblur=26:5,eq=brightness=-0.10` behind centered `scale=-2:1080`).
- **Photo Motion & Orientation:** Load HEIC/JPG via macOS `ImageIO` with `kCGImageSourceCreateThumbnailWithTransform: true` (preserves orientation & P3 color). Animate smooth Ken Burns (`1.00 → 1.08–1.10`) in Swift CoreGraphics or upscale 2× before FFmpeg `zoompan` to eliminate shimmer.
- **Color Grade:** Bright, warm, natural polish: `eq=brightness=0.04:contrast=1.08:saturation=1.16:gamma=1.03,unsharp=5:5:0.45:5:5:0.0`.

## 4. Energy, Music & Rotating Kinetic Typography
- **Music:** Avoid slow corporate tracks. Use upbeat, joyful pop (`120–140 BPM`, e.g., Mixkit `Happy Times` / `Feeling Happy`), normalized to `-14 LUFS` (`True Peak -1.0 dBTP`) with clean fade-in/out.
- **Typography Invariants:**
  - **No gray/dark boxes** behind text.
  - Consistent bold typeface (`Montserrat Black`), event/brand colors only (e.g., White `#FFFFFF` + Brand Red `#E61C26` with crisp white outer stroke on red + soft drop shadow).
  - Never cover faces; keep `≥ 90px` safe margin from frame edges.
  - One phrase at a time: words enter on the beat, hold readable `~0.8–1.2s`, exit cleanly.
- **Rotate All 4 Styles Matched to Shot Type:**
  1. **Style A — Rise-From-Behind-People (Wide Group Shots ONLY):** Isolate foreground people with native macOS **Apple Vision (`VNGeneratePersonSegmentationRequest`, `.accurate`)**. Start giant words hidden behind torsos/shoulders and animate them **rising bottom-to-top from behind the foreground people layer**, settling cleanly slightly above/behind heads so **100% of every letter is instantly readable**, with 3-layer parallax.
  2. **Style B — Editorial Split (Vertical/Medium Shots in 16:9):** Alternate photo right/left with bold stacked kinetic words + vertical brand accent bar.
  3. **Style C — Big Single-Word Pops (Close/Activity Shots):** Place bold popping words in open zones (lower foreground/upper corners) without touching faces.
  4. **Style D — Multi-Position Framing (Wide Venue/Landmark Shots):** Place words in 4 balanced corners framing the central subject.
- **Kinetic End Card:** Smooth `0.70s` cross-dissolve into an animated brand-colored wave + fading/rising official logo + word-by-word closing message.

## 5. Critical FFmpeg & Swift Technical Rules
- **Prevent Subprocess Hang:** Always pass `"-nostdin"` AND `standardInput = FileHandle.nullDevice` when calling `ffmpeg` from Swift/Python, or `ffmpeg` pauses in TTY `T` state.
- **Prevent `xfade` Truncation:** Never feed a `-c copy` concatenated file into `xfade`. Use the filtergraph `concat=n=N:v=1:a=0,fps=30,settb=1/30000,format=yuv420p` directly into `xfade` with matching `settb=1/30000` on the End Card so duration is exact.
- **FFmpeg 9+ Flags:** Use `-fps_mode vfr` (not `-vsync vfr`) and `-update 1` when exporting single-frame QA JPEGs.
- **Export Spec (`16:9`):** `1920×1080`, `30 fps`, `H.264 High` (`14–16 Mbps`, `bt709`), `AAC 48 kHz 320 kbps`, `+faststart`.

## 6. Mandatory Verification Before Reporting Done
1. Run `ffprobe` to verify exact `duration`, `width×height`, `r_frame_rate`, audio stream, and file size.
2. Extract an 8-frame QA contact sheet (`tile=4x2`) covering every style, a mid-rise & settled frame of Style A, and the End Card.
3. Visually inspect the QA sheet with `read_file` before reporting completion.
