<div align="center">

# 🎬 Video Editing & Media Generation Skills for Antigravity

### **Turn rough, shaky phone photos & clips into agency-grade corporate, event, and social videos — 100% free, local, and automated.**

[![Antigravity Skill](https://img.shields.io/badge/Antigravity-Skill-6366F1?style=for-the-badge&logo=sparkles&logoColor=white)](https://github.com/Kivo1997/video-editing-media-generation-skills)
[![100% Free Stack](https://img.shields.io/badge/Cost-100%25%20Free-10B981?style=for-the-badge)](https://github.com/Kivo1997/video-editing-media-generation-skills)
[![macOS Native](https://img.shields.io/badge/macOS-Swift%20%2B%20Apple%20Vision%20%2B%20FFmpeg-000000?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/Kivo1997/video-editing-media-generation-skills)
[![License: MIT](https://img.shields.io/badge/License-MIT-E61C26?style=for-the-badge)](./LICENSE)

*Got a folder full of shaky handheld phone clips, crooked vertical photos, bad lighting, and zero budget for a video agency? This skill turns raw chaos into a polished, high-energy corporate highlight reel.*

</div>

---

## ✨ Why This Exists

Most real-world teams — hospitals, startups, schools, corporate comms, event organizers — don't have cinema cameras or Premiere Pro editors on standby. They have **50 raw iPhone HEIC photos and a dozen shaky vertical `.MOV` clips** dumped in `~/Downloads` an hour after an event.

**[`bad-media-video-generating`](./skills/bad-media-video-generating/SKILL.md)** teaches your **Antigravity AI agent** an end-to-end, battle-tested production pipeline that elevates imperfect phone media into broadcast-ready corporate & social videos using **100% free local macOS tools** (no subscriptions, no watermarks, no cloud upload limits).

---

## 🔥 From Raw Phone Dump → Agency-Grade Polish

| Raw Phone Reality | What This Skill Does Automatically |
| :--- | :--- |
| **Shaky handheld clips** | Applies FFmpeg `deshake` stabilization + clean 5% edge crop |
| **Mixed vertical clips & horizontal photos** | Eliminates ugly black bars via **Editorial Split** layouts & blurred atmospheric backdrops |
| **Static, lifeless photos** | Native macOS `ImageIO` orientation/P3 color handling + buttery **Ken Burns** zoom/pan motion |
| **Boring subtitle bars in gray boxes** | **4 rotating kinetic typography styles** — zero gray boxes, bold brand colors, beat-synced pops |
| **Flat, amateur depth** | **Apple Vision Person Segmentation** (`VNGeneratePersonSegmentationRequest`) makes giant words **rise bottom-to-top from behind foreground people** on wide group shots |
| **Elevator corporate music** | Sources upbeat, joyful **120–140 BPM** free commercial-licensed music (e.g., Mixkit) + EBU R128 `-14 LUFS` loudness mastering |
| **Burned AI quota on rejected renders** | Enforces a **Previews-First** gate: generates 3–4 still frames + one 6–8s sample clip and stops for approval before full render |
| **Risk of deleting originals or leaking private shots** | **Strict Copy-Only** ingestion + mandatory visual contact-sheet privacy/compliance audit before editing |

---

## 🎨 The 4 Rotating Kinetic Typography Styles

Instead of repeating one stale subtitle template across the whole video, the skill rotates 4 clean, editorial, brand-matched treatments assigned to the shot type each suits best:

1. **Rise-From-Behind-People (Wide Group Shots):** Uses native macOS **Apple Vision** to isolate the foreground team so giant bold words physically rise from behind shoulders/torsos and settle 100% readable above their heads with 3-layer parallax.
2. **Editorial Split (Vertical / Medium Shots in 16:9):** Turns vertical phone footage into a modern sports/brand ad layout — crisp media on one side, bold stacked kinetic text + brand accent line on the opposite side (alternating left/right).
3. **Big Single-Word Pops (Close / Activity Shots):** Punchy words popping into open frame zones without ever covering faces.
4. **Multi-Position Architectural Framing (Wide Venue / Entrance Shots):** Balanced corner framing around key landmarks with generous safe margins.
5. **Animated Kinetic End Card:** Smooth `0.7s` cross-dissolve into a rising brand-color wave, animated official logo reveal, and word-by-word closing message.

---

## ⚙️ How the Pipeline Works (Previews-First)

```mermaid
flowchart LR
    A["Raw Phone Media<br/>(Copy Only)"] --> B["Contact-Sheet Audit<br/>(Privacy & Shot Ranking)"]
    B --> C["Previews Pass<br/>(4 Stills + 6-8s Clip)"]
    C --> D{"User Approves?"}
    D -- "Adjust Style" --> C
    D -- "Approved!" --> E["Full 1080p Render<br/>(Swift + Vision + FFmpeg)"]
    E --> F["Mandatory QA<br/>(ffprobe + 8-Frame Sheet)"]
```

---

## 🚀 Quick Install for Antigravity

### Option 1: Global Install (Recommended — available in all projects)
```bash
mkdir -p ~/.gemini/config/skills/bad-media-video-generating
curl -fsSL https://raw.githubusercontent.com/Kivo1997/video-editing-media-generation-skills/main/skills/bad-media-video-generating/SKILL.md \
  -o ~/.gemini/config/skills/bad-media-video-generating/SKILL.md
```

### Option 2: Workspace / Project Install
```bash
mkdir -p .agents/skills/bad-media-video-generating
curl -fsSL https://raw.githubusercontent.com/Kivo1997/video-editing-media-generation-skills/main/skills/bad-media-video-generating/SKILL.md \
  -o .agents/skills/bad-media-video-generating/SKILL.md
```

### Prerequisites (100% Free on macOS)
- **macOS** (Apple Silicon recommended — uses built-in `Swift`, `CoreGraphics`, `AVFoundation`, and `Apple Vision`)
- **FFmpeg** (`brew install ffmpeg`)

---

## 💬 Example Prompt to Use in Antigravity

> *"Use the `bad-media-video-generating` skill. I have raw phone photos and `.MOV` clips in `~/Downloads` plus our company logo. Copy them safely into a project folder, audit thumbnails, and generate 4 style previews + a 6-second kinetic sample clip before doing the full 16:9 corporate highlight video."*

---

## 🛠️ Tech Stack (Zero Paid APIs, Zero Subscriptions)

- **Swift + CoreGraphics + CoreText** — Native high-DPI kinetic typography, brand end cards, and smooth parallax compositing
- **Apple Vision (`VNGeneratePersonSegmentationRequest`)** — On-device Neural Engine person masking for true behind-the-people text depth
- **FFmpeg (`deshake`, `xfade`, `concat`, `loudnorm`)** — Video stabilization, color grading, broadcast H.264/AAC encoding, and `-14 LUFS` audio mastering
- **Licensed Free Music** — Mixkit Stock Music Free License (commercial & social media safe, zero attribution required)

---

## ⭐ Support & Contributing

If this skill saved you hours of editing or turned a messy folder of phone clips into a video your team loved, **please give this repository a ⭐ Star!** It helps other Antigravity builders and creators discover it.

PRs and new video/media skills are welcome!
