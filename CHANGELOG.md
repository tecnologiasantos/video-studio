# Changelog · Novidades

What changed in the Estúdio de Vídeo, newest first.
O que mudou no Estúdio de Vídeo, do mais novo para o mais antigo.

## v1.4 — December 2026 · dezembro de 2026
**Publish to YouTube from the studio · Publicar no YouTube pelo estúdio**
- ☁️ **Save to R2**: the exported MP4 and its `.srt` captions go to a private Cloudflare R2 bucket, listed in the studio with "✓ On YouTube" once published. · **Salvar no R2**: o MP4 e a legenda `.srt` vão para um bucket privado, com "✓ No YouTube" depois de publicados.
- ▶️ **Publish to YouTube** window: title, description and tags **suggested by AI** in the video's language (never with prices), category, language, visibility and scheduling. · Janela **Publicar no YouTube** com título, descrição e tags **sugeridos pela IA**, sem preços, e agendamento.
- 🖼️ **Thumbnail** from the preview frame or an uploaded image (JPEG up to 1280 px and 2 MB) and 💬 **captions** sent with the video. · **Thumbnail** da prévia ou de imagem própria e **legendas** enviadas junto.
- 🏷️ **AI-content label** (altered or synthetic content) checked by default; "not made for kids" always set. · **Marcação de conteúdo de IA** ligada por padrão; "não é para crianças" sempre.
- ✅ **Review screen** before every upload, and an explicit confirmation for public uploads. · **Tela de revisão** antes de enviar e confirmação extra para envio público.
- 🔌 **YouTube connector**: separate Worker with the channel's Google sign-in, resumable 32 MB uploads, locked to one channel, no delete tool; also an **MCP server for Claude** (OAuth 2.1). · **Conector do YouTube**: Worker separado, envio retomável, um canal só, sem apagar; também **servidor MCP para o Claude**.
- 🗣️ **Captions on the real timing of the voice**: narration generated sentence by sentence. · **Legendas no tempo real da fala**, com a voz gerada frase por frase.
- 🎞️ Runway: **Veo 3.1 Fast** clips (optional sound) and **AI music**. · Runway: clipes **Veo 3.1 Fast** e **música com IA**.
- 🎨 **New interface look**, and **New / Open / Delete** project buttons with a warning before discarding changes. · **Visual novo** e botões **Novo, Abrir e Excluir** projeto.

## v1.3 — December 2026 · dezembro de 2026
**AI clips and audio with Runway (optional) · Clipes e áudio com IA pelo Runway (opcional)**
- 🎞️ **AI clip scene**: describe a shot and generate it with Gen-4.5 (text) or Gen-4 Turbo (from an image), 2–10 s, or upload your own MP4. · **Cena Clipe IA**, gerada por texto ou imagem, ou com vídeo próprio.
- 🗣️ **ElevenLabs narration** via Runway as an alternative voice engine. · **Narração ElevenLabs** como segundo motor de voz.
- 🌆 **Ambient sound** generated from a description, looped under music and voice; saved sounds can be played or deleted in the Voice and audio step. · **Som ambiente** gerado por descrição, com lista de sons salvos.
- 💳 **Cost before every generation** and confirmation; **usage panel** with live balance and credits per model. · **Custo antes de gerar** e **painel** com saldo e créditos por modelo.
- 🧭 **When to use it** guides inside the studio, so paid generation is used only where it adds value. · **Guias de quando usar** dentro do estúdio.

## v1.2 — December 2026 · dezembro de 2026
**Media, outputs and control · Mídia, saídas e controle**
- 🖼️ **Product screens and logos** uploaded from the studio and kept in the repository; click the thumbnail to set where the cursor clicks; the AI script uses them. · **Telas do produto e logos** enviadas pelo estúdio, com ponto de clique do cursor.
- 🗣️ **Voice per scene** and 🎵 **your own music** instead of the generated soundtrack. · **Voz por cena** e **música própria**.
- 🧩 **Ready-made templates**: Launch, Reels 15 s, Tutorial, Institutional. · **Modelos prontos**.
- 💬 **Caption position and size**, and a **safe-area guide** for Reels, feed and YouTube; 9:16 layout clears the Reels interface. · **Posição e tamanho das legendas** e **guia de área segura**.
- 📦 **`.srt` captions, PNG cover and "Download all (.zip)"**. · **Legendas `.srt`, capa PNG e ZIP**.
- 🕘 **Version history**: every save is a commit and can be reopened. · **Histórico de versões**.
- 📊 **Usage panel**: voice characters against the free tier and estimated script cost per month. · **Painel de consumo**.
- 🚪 **Sign out** button and drag-and-drop scene ordering. · Botão **Sair** e cenas por arrastar e soltar.

## v1.1 — December 2026 · dezembro de 2026
**AAC everywhere · AAC em todo navegador**
- 🔊 MP4 with **AAC audio** also where the browser has no AAC encoder (Chrome on Linux), through a WebAssembly encoder loaded only when needed. · Áudio **AAC** também no Chrome do Linux.
- 🤖 **AI script** and **saving to the repository** switched on. · **Roteiro com IA** e **salvar no repositório** ligados.

## v1.0 — December 2026 · dezembro de 2026
**First release · Primeira versão**
- ✍️ Five steps: describe, script, voice and audio, quality, generate and export. · Cinco passos, do pedido ao MP4.
- 🎬 Nine animated scene types in 16:9, 9:16, 1:1 and 4:5, rendered frame by frame in the browser. · Nove tipos de cena em quatro formatos.
- 🗣️ Azure neural narration in PT, EN and ES, with pronunciation rules and voice cache. · Narração neural em três idiomas.
- 🎚️ Generated soundtrack, synced effects, ducking and loudness mastering. · Trilha, efeitos, ducking e masterização.
- ✅ House rules checked before export: sound from the first frame, captions always, no prices, female narration by default. · Padrões da casa conferidos antes de exportar.
