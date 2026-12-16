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
    API -. "optional: clips, voice, sound" .-> RW["🎞️ Runway API<br/>Gen-4.5 · Gen-4 Turbo · Veo 3.1<br/>ElevenLabs"]
    API -- "Save to R2" --> R2[("☁️ Cloudflare R2<br/>videos + .srt<br/>(private bucket)")]
    API == "Service Binding (RPC)" ==> CON
    subgraph Conector["🔌 YouTube connector (separate Worker · Google tokens in KV)"]
        CON["Publisher (RPC)<br/>upload · thumbnail · captions"]
        MCP["MCP server for Claude<br/>OAuth 2.1 + PKCE"]
    end
    R2 -- "streamed, 32 MB parts" --> CON
    CON -- "YouTube Data API v3" --> YT["▶️ YouTube channel"]
    MCP --> YT
    CL["🤖 Claude"] -. "MCP tools" .-> MCP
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
7. **Publishing** — "Save to R2" uploads the MP4 and its `.srt` to a private R2 bucket. The publish window asks Claude for a title, description and tags from the project's scenes (rejected and retried if a price slips in), builds the thumbnail in the browser (JPEG, ≤ 1280 px, ≤ 2 MB) and shows a review screen. On confirmation the studio Worker calls the connector over a Service Binding; the connector streams the video from R2 to YouTube in resumable 32 MB parts, marks it as altered or synthetic content when declared and not made for kids, then applies the thumbnail and captions. If one of those extras fails, the video stays published and the failure comes back as a warning. Published files are remembered for 180 days so a repeated click never uploads twice.

## The YouTube connector

A separate Cloudflare Worker that holds the channel's Google sign-in. It has two doors:

- **Publisher** — an RPC entrypoint with no public route, used only by the studio Worker through a Service Binding.
- **MCP server** — for Claude: list the videos saved in R2 and the channel's uploads, upload, set a thumbnail and add to a playlist. Claude connects with OAuth 2.1 (PKCE), after the administrator's password; the write tools are set to ask for confirmation in the chat.

The Google sign-in is done once by the administrator and checked against the company channel's ID, so no other channel can be connected. No tool deletes videos. Pull-request preview deployments of the studio have no Service Binding and save to a separate test bucket, so a preview can never publish.

## Deployment

The repository is connected to Cloudflare Workers Builds: each push to `main` deploys the studio Worker, the page and the YouTube connector (each from its own folder). Saves of projects, images and music are commits marked `[skip ci]`, so they never trigger a deploy. The usage counter is a SQLite-backed Durable Object created by the deployment itself.

---

## Resumo em português

O estúdio é uma página HTML e um Worker pequeno da Cloudflare. O Worker guarda os segredos e fala com o Azure Speech (voz), o Claude (roteiro), o GitHub (projetos, imagens, músicas, clipes, sons e versões) e, se ligado, o Runway (clipes com IA, voz ElevenLabs e som ambiente, sempre com custo mostrado antes). O navegador faz o trabalho pesado: desenha as cenas, mixa o áudio (voz, música desde o primeiro quadro, efeitos, ducking e loudness) e codifica o MP4 com WebCodecs. Cada vídeo é um arquivo `projetos/<nome>.json`; salvar é um commit, então qualquer versão pode ser reaberta e o mesmo arquivo sempre gera o mesmo vídeo. Para publicar, o vídeo pronto e a legenda vão para um bucket R2 privado; a janela "Publicar no YouTube" pede ao Claude título, descrição e tags (sem preços), monta a thumbnail no navegador e mostra uma tela de revisão. Na confirmação, o Worker do estúdio chama o **conector do YouTube** (outro Worker, só por Service Binding), que envia o vídeo em partes retomáveis de 32 MB e depois aplica thumbnail e legendas. O conector também é um servidor MCP para o Claude, com OAuth 2.1; está travado no canal da empresa e não tem ferramenta de apagar. Cada push na `main` publica o estúdio e o conector; salvamentos do estúdio não disparam publicação, e as prévias de PR nunca publicam no canal.
