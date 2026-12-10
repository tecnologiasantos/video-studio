<p align="center">
  <img src="assets/logo.png" alt="Estúdio de Vídeo — describe it, review it, export the MP4" width="560">
</p>

<p align="center">
  <b>Describe a video in plain words → get a narrated, captioned MP4 in 16:9 and 9:16, in PT, EN and ES.</b><br>
  The in-house video studio of <a href="https://tecnologiasantos.com">Tecnologia Santos</a>, used to produce the <a href="https://github.com/tecnologiasantos/mre-ai">MRE·AI</a> product videos.
</p>

<p align="center">
  <img alt="Languages" src="https://img.shields.io/badge/videos-PT%20%C2%B7%20EN%20%C2%B7%20ES-111111">
  <img alt="Formats" src="https://img.shields.io/badge/formats-16%3A9%20%C2%B7%209%3A16%20%C2%B7%201%3A1%20%C2%B7%204%3A5-0B1B36">
  <img alt="Built on" src="https://img.shields.io/badge/built%20on-Cloudflare%20Workers-F38020">
  <img alt="Voice" src="https://img.shields.io/badge/voice-Azure%20Speech-0078D4">
  <img alt="Script" src="https://img.shields.io/badge/script-Claude-D97757">
  <img alt="Generative media" src="https://img.shields.io/badge/AI%20clips%20%26%20audio-Runway-5B2EFF">
  <img alt="Encoding" src="https://img.shields.io/badge/encoding-WebCodecs%20in%20the%20browser-2E7D32">
</p>

<p align="center">
  🇧🇷 <a href="README.pt-BR.md">Leia em português</a> ·
  <a href="docs/architecture.md">Architecture</a> ·
  <a href="docs/security-privacy.md">Security &amp; privacy</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

---

<p align="center">
  <img src="assets/estudio-demo.gif" alt="A product video made in the studio: title, topics, security checklist, ranking, before and after, product screen and call to action" width="800">
  <br><sub>A 50-second product video made end to end in the studio (excerpts, no sound in the GIF).</sub>
</p>

## Why it exists

Short product videos were taking a designer, a narrator and an editor — and every change of copy meant redoing all three. The studio turns that into one page: you describe the video, review the script, pick the voice and quality, and the browser renders the MP4. Every decision is saved in one project file, so the same video can be rebuilt, translated or updated at any time.

- **From description to script** — Claude writes the scenes, captions and the mood of the audio from a plain-language brief.
- **Neural narration** — Azure Speech voices per language (and per scene, when you need a second voice).
- **Always captioned, never silent** — captions on every scene, and music plus an opening sound from the very first frame.
- **Rendered in the browser** — frame by frame with WebCodecs (H.264 + AAC), faster than real time. No render servers.
- **Generative clips and audio, when they pay off** — optional Runway integration for cinematic AI clips (Gen-4.5 / Gen-4 Turbo), ElevenLabs narration and ambient sound, always with the cost shown before generating.
- **Reproducible** — script, voice, music, quality, colours and pronunciation live in `projetos/<name>.json`, versioned in Git.

## The five steps

| | |
|---|---|
| <img src="assets/describe.png" alt="Step 1: describe the video"> **1 · Describe**<br>Plain-language brief, target length, languages and formats. Ready-made templates: Launch, Reels 15 s, Tutorial, Institutional. | <img src="assets/script.png" alt="Step 2: review the script"> **2 · Script**<br>Scenes written by AI, editable per language, with live validation and drag-and-drop ordering. |
| <img src="assets/image-scene.png" alt="Image scene with a click point"> **Real product screens**<br>Upload screenshots and logos; click the thumbnail to set where the animated cursor clicks. The AI script uses them too. | <img src="assets/voice.png" alt="Step 3: voice and audio"> **3 · Voice and audio**<br>Neural voice per language, speed, pitch, speaking style, voice file quality and pronunciation rules. |
| <img src="assets/music.png" alt="Music and effects"> **Music and effects**<br>Generated soundtrack at any tempo or your own MP3; synced sound effects; music ducks under the voice; loudness mastered to a target (−14 to −23 LUFS). | <img src="assets/quality.png" alt="Step 4: quality"> **4 · Quality**<br>720p to 4K, 24/30/60 fps, video and audio bitrate, caption position and size, brand colours. |
| <img src="assets/export.png" alt="Step 5: generate and export"> **5 · Generate and export**<br>Narration per scene (cached), house-rules checklist, MP4 per language and format, `.srt` captions, PNG cover and a single ZIP. | <img src="assets/safe-area.png" alt="Safe-area guide for Reels"> **Safe area for Reels**<br>In 9:16 the content and captions stay clear of the areas covered by the Reels/Shorts interface; the preview shows the guide. |

## Optional: AI clips and audio with Runway

Animated scenes cover most product videos for free. When a shot needs real-world footage — an office at golden hour, a team at work — the studio can generate it with the **Runway API**, and the same key unlocks **ElevenLabs voices** and **ambient sound**.

| | |
|---|---|
| <img src="assets/runway-clip.png" alt="AI clip scene: prompt, text or image mode, duration and estimated cost before generating"> **AI clip scene**<br>Describe the shot, pick text-only (Gen-4.5) or from an uploaded image (Gen-4 Turbo), 2–10 s. The estimated cost and current balance appear before anything is generated, and a confirmation is required. Clips are saved to the repository and rendered into the MP4 like any other scene. | <img src="assets/runway-usage.png" alt="Usage panel with Runway balance and credits per model"> **Usage you can see**<br>Live balance, credits used this month per model (from Runway's own report) and what went through the studio. A built-in guide explains when Runway is worth it and when the free animated scenes are enough. |

- **ElevenLabs narration** as an alternative voice engine (multilingual, generated four scenes at a time).
- **Ambient sound** generated from a description and looped under the music and voice.
- Long generations keep running if the page is closed and resume on return.

<p align="center">
  <img src="assets/frame-16x9.png" alt="A 16:9 frame: ranking with evidence" width="640"><br>
  <img src="assets/vertical-9x16.png" alt="Four 9:16 frames: topics, security checklist, ranking and phone" width="640"><br>
  <sub>The same project rendered in 16:9 and 9:16.</sub>
</p>

## How it works

```mermaid
flowchart LR
    A["✍️ Brief<br/>what, for whom,<br/>tone, length"] --> B["🤖 Claude<br/>scenes, captions,<br/>audio mood"]
    B --> C["📝 Review in the studio<br/>edit, reorder,<br/>add product screens"]
    C --> D["🗣️ Azure Speech<br/>neural voice<br/>per scene"]
    C -.->|optional| R["🎞️ Runway<br/>AI clips · ElevenLabs<br/>voice · ambience"]
    R -.-> E
    D --> E["🎚️ Browser mix<br/>music · effects ·<br/>ducking · loudness"]
    E --> F["🎬 Browser render<br/>canvas + WebCodecs<br/>H.264 + AAC"]
    F --> G["📦 MP4 · SRT · PNG<br/>per language<br/>and format"]
    C -.->|save| H[("Git repository<br/>projetos/*.json<br/>images · music")]
```

A **Cloudflare Worker** serves the page and a small API: it checks the studio password, calls Azure Speech, Claude and (optionally) Runway with keys that never leave the server, counts usage, and saves projects, images, music, clips and sounds to the repository through the GitHub API. Everything heavy — animation, audio mixing and video encoding — runs in the browser.

More detail in [docs/architecture.md](docs/architecture.md).

## Scene types

| Type | What it shows |
|---|---|
| **Title** | Product name, badge and one line |
| **Topics** | 2–5 benefits appearing one by one |
| **Number** | A big counting number with its meaning |
| **Checklist** | A verification running item by item, with alerts |
| **Ranking** | Scored list with one highlighted observation |
| **Before / after** | The old value struck through, the new one revealed |
| **Phone** | A notification and a mobile screen |
| **Image** | A real product screen with slow zoom and a clicking cursor |
| **AI clip** | A Runway-generated (or uploaded) video shot, full frame, with an optional title |
| **Closing** | Brand, badge and call to action |

All ten scene types adapt to 16:9, 9:16, 1:1 and 4:5, and every one of them carries captions.

## House rules, checked before export

- ✓ Sound from the first frame
- ✓ Captions on every scene
- ✓ No prices in any caption or line of narration (the validator rejects them)
- ✓ Female narration by default

## Under the hood

- **Cloudflare Workers** with static assets, and a **Durable Object** (SQLite) that counts voice characters and script tokens per month.
- **Azure Speech** (neural TTS, free F0 tier) for narration, through SSML with prosody, styles and pauses.
- **Claude** writes and repairs the script as validated JSON (up to three attempts).
- **Runway API** (optional) for Gen-4.5 / Gen-4 Turbo clips, ElevenLabs text-to-speech and sound effects, with balance and per-model usage in the panel.
- **Canvas 2D + WebCodecs + MP4 muxing** in the browser; a WebAssembly AAC encoder is loaded only where the browser has none (Chrome on Linux).
- **GitHub API** with a fine-grained token limited to one repository, for projects, images, music and version history.
- **Usage panel** showing the month's voice characters against the free tier, the estimated script cost and Runway credits.
- **Automated tests** for the project schema, SSML and month handling; a local mode with fake Azure, GitHub and Runway services for end-to-end runs.

## Status

The studio is an internal tool of Tecnologia Santos; this repository is its public showcase, and the source code is private. For partnerships or a demo, get in touch through **[tecnologiasantos.com](https://tecnologiasantos.com)**.

<p align="center"><sub>© 2026 Tecnologia Santos · Ribeirão Preto, Brazil</sub></p>
