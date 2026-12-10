<p align="center">
  <img src="assets/logo.png" alt="Estúdio de Vídeo — descreva, revise e exporte o MP4" width="560">
</p>

<p align="center">
  <b>Descreva o vídeo em palavras simples → receba um MP4 narrado e legendado em 16:9 e 9:16, em PT, EN e ES.</b><br>
  O estúdio de vídeo da <a href="https://tecnologiasantos.com">Tecnologia Santos</a>, usado para produzir os vídeos do <a href="https://github.com/tecnologiasantos/mre-ai">MRE·AI</a>.
</p>

<p align="center">
  <img alt="Idiomas" src="https://img.shields.io/badge/v%C3%ADdeos-PT%20%C2%B7%20EN%20%C2%B7%20ES-111111">
  <img alt="Formatos" src="https://img.shields.io/badge/formatos-16%3A9%20%C2%B7%209%3A16%20%C2%B7%201%3A1%20%C2%B7%204%3A5-0B1B36">
  <img alt="Feito com" src="https://img.shields.io/badge/feito%20com-Cloudflare%20Workers-F38020">
  <img alt="Voz" src="https://img.shields.io/badge/voz-Azure%20Speech-0078D4">
  <img alt="Roteiro" src="https://img.shields.io/badge/roteiro-Claude-D97757">
  <img alt="Codificação" src="https://img.shields.io/badge/codifica%C3%A7%C3%A3o-WebCodecs%20no%20navegador-2E7D32">
</p>

<p align="center">
  🇺🇸 <a href="README.md">Read in English</a> ·
  <a href="docs/architecture.md">Arquitetura</a> ·
  <a href="docs/security-privacy.md">Segurança e privacidade</a> ·
  <a href="CHANGELOG.md">Histórico de versões</a>
</p>

---

<p align="center">
  <img src="assets/estudio-demo.gif" alt="Vídeo de produto feito no estúdio: título, tópicos, checklist de segurança, ranking, antes e depois, tela do produto e chamada final" width="800">
  <br><sub>Trechos de um vídeo de produto feito do começo ao fim no estúdio (o GIF não tem som).</sub>
</p>

## Por que existe

Vídeos curtos de produto exigiam designer, locutor e editor, e cada troca de texto obrigava a refazer as três partes. O estúdio reúne tudo numa página: você descreve o vídeo, revisa o roteiro, escolhe a voz e a qualidade, e o navegador gera o MP4. Cada decisão fica num único arquivo de projeto, então o mesmo vídeo pode ser refeito, traduzido ou atualizado a qualquer momento.

- **Da descrição ao roteiro** — o Claude escreve as cenas, as legendas e o clima do áudio a partir de um pedido em linguagem simples.
- **Narração neural** — vozes do Azure Speech por idioma (e por cena, quando é preciso uma segunda voz).
- **Sempre legendado, nunca mudo** — legendas em todas as cenas, e música e som de abertura desde o primeiro quadro.
- **Gerado no navegador** — quadro a quadro com WebCodecs (H.264 + AAC), mais rápido que o tempo real, sem servidores de renderização.
- **Reproduzível** — roteiro, voz, música, qualidade, cores e pronúncia ficam em `projetos/<nome>.json`, com versões no Git.

## Os cinco passos

| | |
|---|---|
| <img src="assets/describe.png" alt="Passo 1: descrever o vídeo"> **1 · Descrever**<br>Pedido em linguagem simples, duração, idiomas e formatos. Modelos prontos: Lançamento, Reels 15 s, Tutorial e Institucional. | <img src="assets/script.png" alt="Passo 2: revisar o roteiro"> **2 · Roteiro**<br>Cenas escritas pela IA, editáveis em cada idioma, com validação ao vivo e ordem por arrastar e soltar. |
| <img src="assets/image-scene.png" alt="Cena de imagem com ponto de clique"> **Telas reais do produto**<br>Envie prints e logos e clique na miniatura para marcar onde o cursor animado clica. O roteiro da IA também usa as imagens. | <img src="assets/voice.png" alt="Passo 3: voz e áudio"> **3 · Voz e áudio**<br>Voz neural por idioma, velocidade, tom, estilo de fala, qualidade do arquivo de voz e regras de pronúncia. |
| <img src="assets/music.png" alt="Música e efeitos"> **Música e efeitos**<br>Trilha gerada no andamento escolhido ou o seu MP3; efeitos sincronizados; a música abaixa sob a voz; volume final no alvo escolhido (−14 a −23 LUFS). | <img src="assets/quality.png" alt="Passo 4: qualidade"> **4 · Qualidade**<br>De 720p a 4K, 24/30/60 fps, taxa de bits de vídeo e áudio, posição e tamanho das legendas e cores da marca. |
| <img src="assets/export.png" alt="Passo 5: gerar e exportar"> **5 · Gerar e exportar**<br>Narração por cena (com cache), checklist dos padrões da casa, MP4 por idioma e formato, legendas `.srt`, capa PNG e um ZIP com tudo. | <img src="assets/safe-area.png" alt="Guia de área segura para Reels"> **Área segura para Reels**<br>No 9:16 o conteúdo e as legendas ficam fora das áreas cobertas pela interface do Reels e do Shorts; a prévia mostra o guia. |

<p align="center">
  <img src="assets/frame-16x9.png" alt="Quadro 16:9: ranking com evidências" width="640"><br>
  <img src="assets/vertical-9x16.png" alt="Quatro quadros 9:16: tópicos, checklist de segurança, ranking e celular" width="640"><br>
  <sub>O mesmo projeto gerado em 16:9 e 9:16.</sub>
</p>

## Como funciona

```mermaid
flowchart LR
    A["✍️ Pedido<br/>o quê, para quem,<br/>tom, duração"] --> B["🤖 Claude<br/>cenas, legendas,<br/>clima do áudio"]
    B --> C["📝 Revisão no estúdio<br/>editar, reordenar,<br/>telas do produto"]
    C --> D["🗣️ Azure Speech<br/>voz neural<br/>por cena"]
    D --> E["🎚️ Mixagem no navegador<br/>música · efeitos ·<br/>ducking · loudness"]
    E --> F["🎬 Geração no navegador<br/>canvas + WebCodecs<br/>H.264 + AAC"]
    F --> G["📦 MP4 · SRT · PNG<br/>por idioma<br/>e formato"]
    C -.->|salvar| H[("Repositório Git<br/>projetos/*.json<br/>imagens · músicas")]
```

Um **Worker da Cloudflare** serve a página e uma API pequena: confere a senha do estúdio, chama o Azure Speech e o Claude com chaves que nunca saem do servidor, conta o consumo e salva projetos, imagens e músicas no repositório pela API do GitHub. Todo o trabalho pesado (animação, mixagem e codificação do vídeo) roda no navegador.

Mais detalhes em [docs/architecture.md](docs/architecture.md).

## Tipos de cena

| Tipo | O que mostra |
|---|---|
| **Título** | Nome do produto, selo e uma linha |
| **Tópicos** | 2 a 5 benefícios aparecendo um a um |
| **Número** | Um número grande contando, com o que ele significa |
| **Checklist** | Uma verificação item a item, com alertas |
| **Ranking** | Lista com notas e uma observação em destaque |
| **Antes e depois** | O valor antigo riscado e o novo revelado |
| **Celular** | Uma notificação e uma tela de celular |
| **Imagem** | Uma tela real do produto, com zoom suave e cursor clicando |
| **Encerramento** | Marca, selo e chamada para ação |

Todas as cenas se adaptam a 16:9, 9:16, 1:1 e 4:5, e todas têm legendas.

## Padrões da casa, conferidos antes de exportar

- ✓ Som desde o primeiro quadro
- ✓ Legendas em todas as cenas
- ✓ Nenhum preço em legendas ou na narração (o validador recusa)
- ✓ Narração com voz feminina por padrão

## Por dentro

- **Cloudflare Workers** com arquivos estáticos e um **Durable Object** (SQLite) que conta caracteres de voz e tokens de roteiro por mês.
- **Azure Speech** (voz neural, plano grátis F0) para a narração, via SSML com prosódia, estilos e pausas.
- **Claude** escreve e corrige o roteiro como JSON validado (até três tentativas).
- **Canvas 2D + WebCodecs + MP4** no navegador; um codificador AAC em WebAssembly é carregado só onde o navegador não tem um (Chrome no Linux).
- **API do GitHub** com token restrito a um único repositório, para projetos, imagens, músicas e histórico de versões.
- **Painel de consumo** com os caracteres de voz do mês contra o plano grátis e o custo estimado dos roteiros.
- **Testes automáticos** do esquema do projeto, do SSML e da virada de mês; modo local com Azure e GitHub simulados para testes de ponta a ponta.

## Situação

O estúdio é uma ferramenta interna da Tecnologia Santos. Este repositório é a vitrine pública, e o código-fonte é privado. Para parcerias ou uma demonstração, fale com a gente em **[tecnologiasantos.com](https://tecnologiasantos.com)**.

<p align="center"><sub>© 2026 Tecnologia Santos · Ribeirão Preto, Brasil</sub></p>
