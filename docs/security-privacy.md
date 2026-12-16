# Security & privacy · Segurança e privacidade

How the Estúdio de Vídeo keeps its keys, content and usage under control. Questions: **support@tecnologiasantos.com**.

🇧🇷 *Versão em português logo abaixo.*

## Keys and access

| | |
|---|---|
| **Keys stay on the server** | Azure, Anthropic, GitHub and Runway keys are Worker secrets. The page never receives them. |
| **Password on every call** | Every API route except the status check requires the studio password, compared in constant time. |
| **Sign out** | The password can be remembered in the browser for convenience and removed with one click on shared computers. |
| **Least-privilege GitHub token** | Fine-grained, limited to one repository, with *Contents: read and write* only, and an expiry date. |
| **No keys in the repository** | Configuration that is not secret lives in `wrangler.jsonc`; secrets are set only in the Cloudflare dashboard. |

## Publishing to YouTube

| | |
|---|---|
| **Separate connector** | The channel's Google tokens live only in the YouTube connector Worker (in KV), never in the studio or the page. |
| **No public route from the studio** | The studio reaches the connector through an internal Service Binding; the R2 bucket is private. |
| **One channel only** | The Google sign-in is checked against the company channel's ID; any other account is refused. |
| **No delete** | No button or tool deletes videos. The Google scopes are YouTube management and captions (`youtube`, `youtube.force-ssl`). |
| **Review first** | Every upload passes a review screen; public uploads need an extra confirmation, and the AI-content label is on by default. |
| **Claude access** | OAuth 2.1 with PKCE behind the administrator password, redirects only to claude.ai / claude.com, short-lived access tokens; write tools ask for confirmation in the chat. |
| **Brute-force protection** | Password screens have CSRF protection and lock for 15 minutes after repeated failures. |
| **Previews can't publish** | Pull-request previews have no link to the connector and use a separate test bucket. |

## Content

- The studio handles **marketing content only**: briefs, captions, product screenshots and music. It does not process personal data of candidates or customers.
- Uploaded images are resized in the browser before upload; files are limited by type and size (images up to 6 MB, music up to 12 MB).
- Narration audio is cached **in the user's browser**, not on the server.
- The script validator rejects **prices** in any caption or line of narration, by house rule.

## Costs and limits

- Narration uses the **Azure Speech free tier (F0)**: when the monthly character limit is reached, Azure refuses new requests instead of charging.
- A **usage panel** shows the month's voice characters against that limit (with warnings from 75 %), and the tokens and estimated cost of AI scripts.
- Voices already generated are reused from cache and do not count again.
- **Runway** (optional) is prepaid with API credits: the studio shows the estimated cost and current balance before every generation, asks for confirmation, and the panel shows credits used per model. With no credits, Runway refuses instead of charging.

## AI providers

- **Claude (Anthropic)** receives the brief, languages, formats and the names of uploaded images, and returns the script.
- **Azure Speech** receives only the text to be spoken and the voice settings.
- **Claude** also receives the scenes of the open project when asked to suggest a YouTube title, description and tags.
- **YouTube** receives the video, title, description, tags, thumbnail and captions chosen on the review screen.
- **Runway** (optional) receives the shot description (and the chosen image, for image-to-video), the text to narrate or the sound description.

---

## Segurança e privacidade (PT)

- **Chaves só no servidor**: as chaves do Azure, da Anthropic, do GitHub e do Runway são segredos do Worker; a página nunca as recebe.
- **Senha em toda chamada**, comparada em tempo constante; botão **Sair** apaga a senha guardada no navegador.
- **Token do GitHub mínimo**: fine-grained, só um repositório, só *Contents*, com data de validade.
- **Só conteúdo de marketing**: pedidos, legendas, prints do produto e músicas. Nenhum dado pessoal de candidatos ou clientes.
- **Limites de arquivo**: imagens até 6 MB (reduzidas no navegador) e músicas até 12 MB.
- **Sem preços**: o validador recusa preços em legendas e na narração.
- **Publicação no YouTube**: os tokens do Google ficam só no conector (outro Worker); o estúdio fala com ele por Service Binding interno e o bucket R2 é privado. O conector é travado no canal da empresa, não tem ferramenta de apagar, e todo envio passa por tela de revisão (envio público pede confirmação extra). O acesso do Claude usa OAuth 2.1 com PKCE atrás da senha do administrador, com proteção contra CSRF e bloqueio após tentativas erradas. As prévias de PR não conseguem publicar.
- **Custos sob controle**: voz no plano grátis F0 do Azure (ao passar do limite, o Azure recusa em vez de cobrar) e painel de consumo com caracteres do mês e custo estimado dos roteiros. O **Runway** (opcional) é pré-pago em créditos: o estúdio mostra o custo e o saldo antes de cada geração e pede confirmação.
