<div align="center">

# 🎬 Video Skill for Claude (`cinematic-film`)

**Narrated cinematic films built entirely from code — one continuous camera over photos, documents, cards, and maps, timed to every spoken word.**

Developed and maintained by **[Arafath Rahman](https://github.com/smartworldarafath)**.

<p align="center">
  <a href="https://github.com/smartworldarafath/Video_Skill_for_Claude/actions/workflows/check.yml"><img src="https://github.com/smartworldarafath/Video_Skill_for_Claude/actions/workflows/check.yml/badge.svg" alt="Checks" /></a>
  &nbsp;
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" /></a>
  &nbsp;
  <img src="https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white" alt="Python 3.9+" />
  &nbsp;
  <img src="https://img.shields.io/badge/Renderer-Skia%20%2B%20FFmpeg-24292f" alt="Skia + FFmpeg" />
  &nbsp;
  <img src="https://img.shields.io/badge/Agents-Claude%20Code%20%C2%B7%20Codex%20%C2%B7%20Cursor%20%C2%B7%20Gemini%20%C2%B7%20OpenCode-6E40C9" alt="Works with Claude Code, Codex, Cursor, Gemini CLI, and OpenCode" />
</p>

<p align="center">
  <a href="https://github.com/smartworldarafath/Video_Skill_for_Claude/releases"><img src="https://img.shields.io/github/downloads/smartworldarafath/Video_Skill_for_Claude/total?style=for-the-badge&logo=github&color=0ea5e9&label=Downloads" alt="Total Downloads" /></a>
  <a href="https://github.com/smartworldarafath/Video_Skill_for_Claude/graphs/traffic"><img src="https://raw.githubusercontent.com/smartworldarafath/smartworldarafath/main/assets/visits/Video_Skill_for_Claude.svg" alt="Total Visits" /></a>
  <a href="https://github.com/smartworldarafath/Video_Skill_for_Claude/watchers"><img src="https://img.shields.io/github/watchers/smartworldarafath/Video_Skill_for_Claude?style=for-the-badge&logo=github&color=10b981&label=Watching" alt="Watching" /></a>
</p>

</div>

<p align="center">
  <img src="examples/film-cold-open.webp" alt="The cold open of a code-built documentary about Apollo 11: JULY 20, 1969 set big on a yellow block, the camera pulls back to a Cape Kennedy pin on Florida, then glides to Buzz Aldrin on the Moon pinned to a cork wall as counters roll up to 238,900 miles and 20 seconds of fuel." width="100%" />
</p>

Ask your coding agent for *"a 90 second documentary about the Wright brothers"* and it writes the script, records a voiceover, fetches public-domain photographs with verified licences, and builds one continuous camera move across a single designed 4K world. Stamps slam, highlighters swipe, red strings stretch, and counters roll up on the exact word the narrator speaks — finishing with procedurally synthesised sound effects, a ducked soundtrack mix, and burned-in captions.

Nothing here is AI-generated video. Every single frame is deterministically drawn by code using **Skia in Python**, which means the film renders identically every time, edits take seconds instead of re-rolls, and swapping in a new voiceover automatically re-times the entire film.

<table>
  <tr>
    <td width="50%"><img src="examples/film-wall.webp" alt="The final pull-back of Operation Ultra: a slate investigation board centered on a period map of Europe with Poland, Germany, and the United Kingdom highlighted, routes linking Warsaw, Paris, and Bletchley Park, photos of the Enigma machine, Alan Turing, the Turing Bombe, and an Atlantic U-Boat with INTERCEPTED and CRACKED stamps, a GC&CS memo, an open Hut 8 ledger, and counters" /></td>
    <td width="50%"><img src="examples/film-explainer.webp" alt="A blueprint-look explainer titled How GPS Pinpoints You: a 2x2 grid of schematic cards (Atomic Clocks, Radio Pulse, Trilateration, Relativity Fix) paired with a live orbital triangulation diagram, pulsing receiver lock, and altitude/precision counters" /></td>
  </tr>
</table>

<p align="center">
  <sub><b>Left:</b> Final pull-back of <i>"Operation Ultra"</i> (Bletchley Park &amp; Enigma) rendered in the <code>slate</code> look with a period European map. <b>Right:</b> <i>"How GPS Pinpoints You"</i>, an engineering explainer rendered in the <code>blueprint</code> look.</sub>
</p>

---

## 🧠 How I Built This

I originally built this pipeline while making a 5-minute narrated documentary entirely in code. When I shared the result, people wanted a repeatable way to let their own coding agents produce the same style of film — not just for history documentaries, but for product launches, brand stories, science explainers, and technical breakdowns.

So I extracted everything I learned (including every rendering bug, audio-sync edge case, and memory bottleneck I hit along the way) into this standalone skill: **`cinematic-film`**.

Here is the design philosophy behind how I put it together:

1. **One Continuous World Instead of Disconnected Clips:** Instead of generating isolated video cuts, every photo, newspaper clipping, typeset letter, map, and counter lives on a single 4K-unit canvas. A monotone cubic spline camera with log-zoom and subtle handheld drift glides from beat to beat, with motion-blur sub-frames on fast pans and a radial spotlight that keeps the viewer's eye on the current hero.
2. **Voice-First Deterministic Timing:** Rather than hardcoding timestamps in seconds (which break the moment you change a word), I built the scene API around `doc.L(line)`, `doc.E(line)`, and `doc.W(line, "word")`. The narration audio generates `audio/timing.json`, and every stamp, highlight, and camera move locks onto the spoken word automatically.
3. **Self-Contained, Zero-Licence Audio & Visual Pipeline:** I didn't want users hunting for sound-effect packs or accidentally using copyrighted photos. So I wrote a Wikimedia Commons fetcher that enforces free licences and auto-generates `credits.md`, a procedural SFX synthesiser (`build_sfx.py`) that builds whooshes, thuds, clicks, and chimes from scratch, and a two-pass sidechain-ducked mixer (`mix_soundtrack.py`).
4. **Built-In Self-Review & Memory Safety:** Early renders taught me that agents easily miss dark text on dark boards, colliding map labels, or OOM crashes at 4K. I baked `--probe` stills, `--strip` contact sheets for camera moves, strict bounds culling, texture tiling rules, and memory-aware parallel worker scaling right into the workflow.

---

## 📦 Installation

### Quick Install (`npx skills`)

```bash
npx skills add smartworldarafath/Video_Skill_for_Claude
```

Uses the [`npx skills`](https://github.com/vercel-labs/skills) CLI (Node 22.20+). Installs cleanly for **Claude Code, Codex, Cursor, Gemini CLI, OpenCode**, and more. Start a new agent session afterwards.

<details>
<summary>Claude Code Plugin</summary>

```bash
/plugin marketplace add smartworldarafath/Video_Skill_for_Claude
/plugin install cinematic-skill@cinematic-skill
```

</details>

<details>
<summary>Codex Plugin</summary>

```bash
codex plugin marketplace add smartworldarafath/Video_Skill_for_Claude
codex plugin add cinematic-skill@cinematic-skill
```

</details>

<details>
<summary>Gemini CLI Extension</summary>

```bash
gemini extensions install https://github.com/smartworldarafath/Video_Skill_for_Claude
```

</details>

<details>
<summary>Without Node: Shell Installer (`install.sh`)</summary>

```bash
curl -fsSL https://raw.githubusercontent.com/smartworldarafath/Video_Skill_for_Claude/main/install.sh | bash
```

Clones to `~/.cinematic-skill` and symlinks into every coding agent found on your machine. Run it again anytime to update. From a local clone you can also target specific agents:

```bash
./install.sh --claude --codex     # specific agents (--cursor --gemini --opencode --agents)
./install.sh --dir path/to/skills  # custom skills directory
./install.sh --copy                # copy instead of symlink (useful on Windows)
./install.sh --list                # list available skills
./install.sh --uninstall           # cleanly remove installed links/copies
```

</details>

### Python & System Dependencies

```bash
pip install -r requirements.txt      # skia-python, numpy, pillow (scipy optional)
```

`ffmpeg` must also be available on your `PATH`. Run `check_setup.py` first to verify your environment.

---

## 🎨 Visual Looks & World Items

The engine ships with **seven built-in looks**, each pairing a board surface, colour palette, and film finish:

| Kind of Film | Looks | Image Grading | Typical Items |
| --- | --- | --- | --- |
| Documentary, history, true crime | `wall`, `slate` | Archive photos & documents (`bw`) | Prints, torn clippings, stamps, red string, map routes |
| Product launch, brand or founder story | `studio`, `charcoal` | Product shots & team photos (`natural`) | Clean cards, big numbers, rolling counters, arrows |
| Science, engineering, how it works | `blueprint`, `paper` | Diagrams, archive or AI stills | Cards, counters, pen marks, maps |
| Tech, space, trailers | `night` | Screenshots, renders, AI stills | Big distressed type, counters, routes, cards |

Every item works on every look:
- **Prints & Torn Clippings** with realistic drop shadows, tape, and pins
- **Typeset Documents (`PaperDoc`)** with real quotes and word-exact highlighter spans
- **Clean Cards & Big Distressed Type** with rolling numeric counters
- **Stamps, Pen Circles & Highlighter Swipes** timed to exact spoken words
- **Red String** connecting related evidence across the board
- **Projected Maps** of any country or region with filled areas, travel routes, and markers
- **Film Finish** combining subtle glow, S-curve contrast, vignette, and half-resolution grain

---

## 🛠️ Complete Function & Script Breakdown

All production scripts live in `skills/cinematic-film/scripts/` and accept `--project <folder>`. Here is what each module does under the hood:

### 1. Environment & Project Scaffolding
- **`check_setup.py`** — Audits Python (3.9+), `skia-python`, `numpy`, `pillow`, `scipy`, `ffmpeg`, available system fonts, and host RAM, printing exact install commands for anything missing.
- **`get_fonts.py`** — Downloads open-licensed fonts (such as *Bebas Neue* and *Homemade Apple*) when Linux or Windows machines lack the required condensed display or handwriting roles.
- **`new_project.py`** — Scaffolds a fresh project from `assets/template/` (the runnable *"From Cherry to Cup"* studio explainer), or passes `--example` to spin up the full *"Twelve Seconds"* Wright Flyer documentary.

### 2. Story & Beat Planning
- **`make_beats.py`** — Reads `script.json` and generates `beats.md`, the structured beat table for human approval. Runs automated lint checks for chronology violations (time moving backwards after the opening), overly long lines, and raw digits in spoken text.

### 3. Voiceover & Word-Level Timing
- **`tts_say.py`** — Generates a fast, free scratch voiceover using macOS `say`, `espeak-ng`, or any custom TTS command so you can lock in visual timing before recording the final voice.
- **`split_takes.py`** — Takes full-section audio recordings and splits them into individual line clips using `ffmpeg silencedetect` combined with a segment-based dynamic programming aligner. Flags suspect cuts by checking letters-per-second pacing and supports forced-cut overrides.
- **`build_narration.py`** — Joins the split line clips into `audio/narration.m4a` and emits `audio/timing.json` (with a safe `0.90x`–`1.15x` tempo-fit guard), which drives every animation timestamp in the film.

### 4. Images, Maps & Asset Preparation
- **`fetch_commons.py`** — Searches Wikimedia Commons by query or category, downloads media with full provenance metadata, **refuses non-free licences**, and writes a ready-to-publish `credits.md`.
- **`make_map.py`** — Projects public-domain geographic boundaries (TopoJSON / GeoJSON) for any country or region using Albers, equirectangular, or Mercator projections with Sutherland-Hodgman polygon clipping.
- **`prep_assets.py`** — Grades all project photos into a cohesive visual style (`bw`, `sepia`, or `natural`) and pre-generates board textures so rendering stays fast and consistent.

### 5. Scene Engine, Rendering & Review
- **`engine.py`** — The core Skia rendering engine. Provides `build_film(doc)`, `doc.L(i)` / `doc.E(i)` / `doc.W(i, "word")` timing helpers, `doc.on(print, fx, fy)` coordinate anchoring, `film.shot()` for synchronised camera + spotlight keyframing, bounds-based culling, and automatic whoosh cue generation on fast camera moves.
- **`render.py`** — Drives rendering in three modes:
  - `--probe`: renders one still per narration line for fast visual inspection
  - `--strip`: generates contact sheets of major camera moves
  - `--cues` & full render: exports the SFX cue list and runs a memory-aware parallel MP4 render via `ffmpeg`.

### 6. Sound Design, Mixing & Captions
- **`build_sfx.py`** — Reads the rendered cue list and synthesises every sound effect procedurally in Python (no external audio samples or licensing headaches).
- **`mix_soundtrack.py`** — Mixes narration, synthesised SFX, and an optional background score with automatic sidechain ducking and two-pass loudness normalisation.
- **`burn_captions.py`** — Burns one of four built-in caption styles directly into the final video and outputs a matching `.srt` subtitle file.

---

## 🔄 End-to-End Agent Workflow

The skill (`skills/cinematic-film/SKILL.md`) guides your agent through an **11-step workflow with 4 human approval gates**:

1. **Story** → Research, fact-check, and draft `script.json` (150–230 words for a 60–90s film).
2. **Beat Table (Gate 1)** → Run `make_beats.py`, fix lint warnings, and get approval on `beats.md`.
3. **Images** → Populate `photos.json` via `fetch_commons.py`, your own photos, or AI illustration stills.
4. **Scratch Voice** → Run `tts_say.py` → `split_takes.py` → `build_narration.py` to establish real timings.
5. **Assets** → Run `make_map.py` and `prep_assets.py`.
6. **Scene** → Author `scene.py` using `doc.L` / `doc.W` timings and `film.shot()`.
7. **Look Test (Gate 2)** → Render `--probe` stills and `--strip` contact sheets to catch visual bugs early.
8. **30s Draft (Gate 3)** → Render a 720p 30-second preview with the scratch voice.
9. **Final Voice** → Swap in your final TTS or human recording and re-run split/build; the scene re-times automatically.
10. **Sound** → Generate `--cues`, run `build_sfx.py`, and mix with `mix_soundtrack.py`.
11. **Finish (Gate 4)** → Full 1080p/1440p/4K render, `burn_captions.py`, and deliver with `credits.md`.

---

## 🚀 Try the Worked Example

Run the included *"Twelve Seconds"* documentary example end to end:

```bash
cd skills/cinematic-film/scripts
python3 new_project.py ~/wright --example
python3 fetch_commons.py get --project ~/wright
python3 make_map.py --project ~/wright && python3 prep_assets.py --project ~/wright
python3 tts_say.py --project ~/wright && python3 split_takes.py --project ~/wright && python3 build_narration.py --project ~/wright
python3 render.py --project ~/wright --size 1280x720 --out out/draft.mp4 --audio audio/narration.m4a
```

On a 16 GB laptop, the 92-second film renders at 1080p in about 6 minutes.

---

## 📚 Reference Guides

Detailed rules and patterns live inside `skills/cinematic-film/references/`:
- `story.md` — Story shapes for documentaries, product launches, brand stories, explainers, and biographies
- `voice.md` — Recording and TTS best practices for clean take splitting
- `archive.md` — Public-domain archive sources and licence verification rules
- `film.md` — Camera pacing, map scale (`K`), spotlight framing, and layout clusters
- `sound.md` — Cue timing, SFX synthesis, and score ducking levels
- `performance.md` — Memory-safe rendering, vector caching, and 4K `x264` tuning

---

## 🤝 Feedback & Contributing

Open an issue or pull request on [GitHub](https://github.com/smartworldarafath/Video_Skill_for_Claude), or explore my other projects at [@smartworldarafath](https://github.com/smartworldarafath).

## 📄 License

[MIT License](LICENSE) · Copyright (c) 2026 Arafath Rahman
