# Architecture · Arquitetura

🇧🇷 *Resumo em português no fim da página.*

The studio is one HTML page plus a small Cloudflare Worker. The Worker holds every secret and talks to the outside services; the browser does all the heavy work — animation, audio and encoding.

```mermaid
flowchart TB
    subgraph Browser["🖥️ Browser (the studio page)"]
        UI["Five-step editor<br/>describe · script · voice · quality · export"]
        Motor["Scene engine<br/>Canvas 2D, 9 scene types,<br/>4 formats"]
        Audio["Audio engine<br/>Web Audio: voice, music,<br/>effects, ducking, LUFS"]
        Enc["Encoder<br/>WebCodecs H.264 + AAC<br/>(WebAssembly AAC fallback)<br/>MP4 muxer"]
        Cache[("Voice cache<br/>Cache Storage")]
        UI --> Motor --> Enc
        UI --> Audio --> Enc
        Audio <--> Cache
    end
    subgraph Worker["☁️ Cloudflare Worker"]
        API["API /api/*<br/>password check"]
        DO[("Durable Object<br/>monthly usage")]
        API --> DO
    end
    Browser -- "HTTPS + studio password" --> API
    API -- "SSML" --> Azure["🗣️ Azure Speech<br/>neural TTS"]
    API -- "brief → JSON script" --> Claude["🤖 Claude API"]
    API -- "fine-grained token" --> GH[("GitHub repository<br/>projetos/*.json<br/>imagens · musicas · clipes · efeitos")]
    API -. "optional: clips, voice, sound" .-> RW["🎞️ Runway API<br/>Gen-4.5 · Gen-4 Turbo<br/>ElevenLabs"]
```

## The project file

Every video is one JSON file in `projetos/`. It holds the brief, languages, formats, voices (per language and per scene), audio settings (speed, pitch, style, soundtrack or uploaded music, effects, loudness target), output quality (resolution scale, fps, bitrates), caption position and size, colours, pronunciation rules and the scenes. Saving is a Git commit, so every version can be reopened, and the same file always renders the same video.

## From brief to MP4

1. **Script** — the Worker sends the brief, languages, formats and the list of uploaded images to Claude, asks for JSON only, validates it (scene types, required fields, every language present, no prices, images that exist) and asks for corrections up to three times. Token usage is recorded.
2. **Narration** — each scene's spoken text, after pronunciation rules, goes to Azure Speech as SSML (voice, rate, pitch, style, pauses). Audio comes back to the browser, is trimmed and cached; scene timing follows the real length of the voice.
3. **Mix** — an offline Web Audio graph places voices, generated or uploaded music (starting on the first frame), synced effects and ducking; the result is measured with BS.1770 gating and normalised to the loudness target with a look-ahead peak limiter.
4. **Render** — every frame is drawn on a canvas and encoded with WebCodecs (H.264, AAC), then muxed into MP4. Where the browser lacks AAC, a WebAssembly encoder is loaded once. Browsers without WebCodecs fall back to real-time recording.
5. **Optional Runway media** — clips (text-to-video or image-to-video), ElevenLabs narration and ambient sound go through the Worker to the Runway API. The browser sees the estimated cost first; long video tasks are polled every few seconds (and resumed if the page reloads). Finished files are downloaded by the Worker right away — Runway's own links expire — and committed to `projetos/clipes/` or `projetos/efeitos/`. Credits used are recorded once per task.
6. **Outputs** — MP4 per language and format, `.srt` captions from the same timeline, a PNG cover from any frame, and a ZIP with everything plus the project file.

## Deployment

The repository is connected to Cloudflare Workers Builds: each push to `main` deploys the Worker and the page. Saves of projects, images and music are commits marked `[skip ci]`, so they never trigger a deploy. The usage counter is a SQLite-backed Durable Object created by the deployment itself.

---

## Resumo em português

O estúdio é uma página HTML e um Worker pequeno da Cloudflare. O Worker guarda os segredos e fala com o Azure Speech (voz), o Claude (roteiro), o GitHub (projetos, imagens, músicas, clipes, sons e versões) e, se ligado, o Runway (clipes com IA, voz ElevenLabs e som ambiente, sempre com custo mostrado antes). O navegador faz o trabalho pesado: desenha as cenas, mixa o áudio (voz, música desde o primeiro quadro, efeitos, ducking e loudness) e codifica o MP4 com WebCodecs. Cada vídeo é um arquivo `projetos/<nome>.json`; salvar é um commit, então qualquer versão pode ser reaberta e o mesmo arquivo sempre gera o mesmo vídeo. Cada push na `main` publica o Worker; salvamentos do estúdio não disparam publicação.
