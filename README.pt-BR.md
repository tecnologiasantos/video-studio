<p align="center">
  <img src="assets/logo.png" alt="Estúdio de Vídeo — descreva, revise e exporte o MP4" width="560">
</p>

<p align="center">
  <b>Descreva o vídeo em palavras simples → receba um MP4 narrado e legendado em 16:9 e 9:16, em PT, EN e ES → publique no YouTube depois de revisar.</b><br>
  O estúdio de vídeo da <a href="https://tecnologiasantos.com">Tecnologia Santos</a>, usado para produzir os vídeos do <a href="https://github.com/tecnologiasantos/mre-ai">MRE·AI</a>.
</p>

<p align="center">
  <img alt="Idiomas" src="https://img.shields.io/badge/v%C3%ADdeos-PT%20%C2%B7%20EN%20%C2%B7%20ES-111111">
  <img alt="Formatos" src="https://img.shields.io/badge/formatos-16%3A9%20%C2%B7%209%3A16%20%C2%B7%201%3A1%20%C2%B7%204%3A5-0B1B36">
  <img alt="Feito com" src="https://img.shields.io/badge/feito%20com-Cloudflare%20Workers-F38020">
  <img alt="Voz" src="https://img.shields.io/badge/voz-Azure%20Speech-0078D4">
  <img alt="Roteiro" src="https://img.shields.io/badge/roteiro-Claude-D97757">
  <img alt="Mídia gerativa" src="https://img.shields.io/badge/clipes%20e%20%C3%A1udio%20IA-Runway-5B2EFF">
  <img alt="Codificação" src="https://img.shields.io/badge/codifica%C3%A7%C3%A3o-WebCodecs%20no%20navegador-2E7D32">
  <img alt="Publicação" src="https://img.shields.io/badge/publica%C3%A7%C3%A3o-YouTube-FF0000">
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
- **Clipes e áudio com IA, quando compensa** — integração opcional com o Runway para clipes cinematográficos (Gen-4.5, Gen-4 Turbo, Veo 3.1 Fast), narração ElevenLabs, música com IA e som ambiente, sempre mostrando o custo antes de gerar.
- **Direto para o canal** — salve o vídeo exportado no Cloudflare R2 e publique no YouTube com título, descrição e tags escritos pela IA, thumbnail, legendas e a marcação de conteúdo de IA, tudo conferido numa tela de revisão antes.
- **Reproduzível** — roteiro, voz, música, qualidade, cores e pronúncia ficam em `projetos/<nome>.json`, com versões no Git.

## Os cinco passos

| | |
|---|---|
| <img src="assets/describe.png" alt="Passo 1: descrever o vídeo"> **1 · Descrever**<br>Pedido em linguagem simples, duração, idiomas e formatos. Modelos prontos: Lançamento, Reels 15 s, Tutorial e Institucional. | <img src="assets/script.png" alt="Passo 2: revisar o roteiro"> **2 · Roteiro**<br>Cenas escritas pela IA, editáveis em cada idioma, com validação ao vivo e ordem por arrastar e soltar. |
| <img src="assets/image-scene.png" alt="Cena de imagem com ponto de clique"> **Telas reais do produto**<br>Envie prints e logos e clique na miniatura para marcar onde o cursor animado clica. O roteiro da IA também usa as imagens. | <img src="assets/voice.png" alt="Passo 3: voz e áudio"> **3 · Voz e áudio**<br>Voz neural por idioma, velocidade, tom, estilo de fala, qualidade do arquivo de voz e regras de pronúncia. |
| <img src="assets/music.png" alt="Música e efeitos"> **Música e efeitos**<br>Trilha gerada no andamento escolhido ou o seu MP3; efeitos sincronizados; a música abaixa sob a voz; volume final no alvo escolhido (−14 a −23 LUFS). | <img src="assets/quality.png" alt="Passo 4: qualidade"> **4 · Qualidade**<br>De 720p a 4K, 24/30/60 fps, taxa de bits de vídeo e áudio, posição e tamanho das legendas e cores da marca. |
| <img src="assets/export.png" alt="Passo 5: gerar e exportar"> **5 · Gerar e exportar**<br>Narração por cena (com cache), checklist dos padrões da casa, MP4 por idioma e formato, legendas `.srt`, capa PNG e um ZIP com tudo. **Salvar no R2** deixa o vídeo e as legendas prontos para publicar. | <img src="assets/safe-area.png" alt="Guia de área segura para Reels"> **Área segura para Reels**<br>No 9:16 o conteúdo e as legendas ficam fora das áreas cobertas pela interface do Reels e do Shorts; a prévia mostra o guia. |

## Opcional: clipes e áudio com IA pelo Runway

As cenas animadas resolvem a maior parte dos vídeos de produto sem custo. Quando uma tomada pede imagem real (um escritório no fim de tarde, uma equipe trabalhando), o estúdio gera com a **API do Runway**, e a mesma chave libera **vozes ElevenLabs** e **som ambiente**.

| | |
|---|---|
| <img src="assets/runway-clip.png" alt="Cena Clipe IA: descrição, modo texto ou imagem, duração e custo estimado antes de gerar"> **Cena Clipe IA**<br>Descreva a tomada, escolha só texto (Gen-4.5) ou a partir de uma imagem enviada (Gen-4 Turbo), de 2 a 10 s. O custo estimado e o saldo aparecem antes de gerar, e é preciso confirmar. O clipe fica salvo no repositório e entra no MP4 como qualquer outra cena. | <img src="assets/runway-usage.png" alt="Painel de consumo com saldo do Runway e créditos por modelo"> **Consumo à vista**<br>Saldo ao vivo, créditos usados no mês por modelo (do relatório oficial do Runway) e o que passou pelo estúdio. Um guia explica quando o Runway vale a pena e quando as cenas animadas grátis bastam. |

- **Narração ElevenLabs** como motor de voz alternativo (multilíngue, gerada quatro cenas por vez).
- **Som ambiente** gerado a partir de uma descrição, em laço por baixo da música e da voz.
- Clipes **Veo 3.1 Fast** (com som opcional) e **música com IA** no lugar da trilha gerada.
- Gerações longas continuam se a página for fechada e são retomadas na volta.

## Novo na v1.4: publicar no YouTube pelo estúdio

<p align="center">
  <img src="assets/publish-youtube.gif" alt="A janela de publicação: sugestão da IA, thumbnail da prévia, legendas, tela de revisão e envio privado" width="800">
  <br><sub>Do vídeo salvo ao envio privado com thumbnail e legendas, numa janela só (execução local com canal simulado; o GIF não tem som).</sub>
</p>

Exporte o vídeo, clique em **Salvar no R2** e depois em **▶ Publicar no YouTube**, ao lado dele. Uma janela prepara tudo o que o canal precisa, mostra tudo numa tela de revisão e só então envia.

| | |
|---|---|
| <img src="assets/publish-ai.png" alt="Janela de publicação com título, descrição e tags sugeridos pela IA"> **✦ Título, descrição e tags pela IA**<br>O Claude lê as cenas do projeto aberto e escreve no idioma do vídeo. Se a sugestão citar preço, volta para ser reescrita. Tudo continua editável. | <img src="assets/publish-extras.png" alt="Thumbnail do quadro da prévia, legendas e declaração de conteúdo de IA"> **Thumbnail, legendas e declarações**<br>Thumbnail do quadro atual da prévia ou uma imagem sua, convertida em JPEG de até 1280 px e 2 MB. O `.srt` salvo com o vídeo sobe como legenda. "Conteúdo alterado ou sintético" vem marcado, porque a narração e os avatares são de IA; "não é para crianças" vai sempre. |
| <img src="assets/publish-review.png" alt="Tela de revisão com todos os campos antes do envio"> **Revisão antes de enviar**<br>Título, descrição, tags, categoria, idioma, visibilidade ou data agendada, thumbnail, legendas e declarações numa tela só. Envio público exige o botão "Confirmar e publicar como PÚBLICO". | <img src="assets/publish-done.png" alt="Envio concluído: privado, thumbnail aplicada, legendas enviadas"> **Pronto, com links**<br>O resultado e os links para o YouTube e o YouTube Studio. Se a thumbnail ou as legendas falharem, o vídeo continua publicado e a janela diz o que completar no Studio. |

<p align="center">
  <img src="assets/publish-flow-pt.png" alt="Do estúdio ao canal: estúdio, Cloudflare R2, conector do YouTube e YouTube; o mesmo conector atende o Claude por MCP" width="800">
</p>

- **Envio retomável** — o vídeo vai do R2 ao YouTube em partes de 32 MB; um envio interrompido continua de onde parou.
- **Sem duplicar** — a lista de vídeos salvos marca o que já está no canal (✓ No YouTube), e publicar o mesmo arquivo de novo pede confirmação.
- **Agendamento** — privado até a data escolhida (pelo menos 15 minutos à frente); depois o YouTube torna público.
- **Um canal só** — o conector recusa qualquer conta Google que não seja a do canal da Tecnologia Santos, e nenhuma ferramenta ou botão apaga vídeo.
- **Também pelo Claude** — o mesmo conector é um servidor MCP: depois do login do administrador (OAuth 2.1 com PKCE), o Claude lista os vídeos salvos e os do canal, envia, define thumbnail e adiciona a playlists, com toda escrita confirmada no chat.
- **Prévias nunca publicam** — as prévias de pull request não têm ligação com o conector e salvam num bucket de teste separado.

### Também na v1.4

- **Legendas no tempo real da voz** — a narração é gerada frase por frase, então cada linha de legenda aparece no momento exato em que é falada.
- **Visual novo** na interface do estúdio (os vídeos mantêm a própria tipografia).
- Botões **Novo, Abrir e Excluir** projeto, com aviso antes de descartar alterações não salvas.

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
    C -.->|opcional| R["🎞️ Runway<br/>clipes IA · voz<br/>ElevenLabs · ambiente"]
    R -.-> E
    D --> E["🎚️ Mixagem no navegador<br/>música · efeitos ·<br/>ducking · loudness"]
    E --> F["🎬 Geração no navegador<br/>canvas + WebCodecs<br/>H.264 + AAC"]
    F --> G["📦 MP4 · SRT · PNG<br/>por idioma<br/>e formato"]
    C -.->|salvar| H[("Repositório Git<br/>projetos/*.json<br/>imagens · músicas")]
    G -->|Salvar no R2| S[("☁️ Cloudflare R2<br/>vídeo + .srt")]
    S --> Y["📺 Conector do YouTube<br/>revisão · envio ·<br/>thumbnail · legendas"]
    Y --> YT["▶️ Canal no YouTube"]
```

Um **Worker da Cloudflare** serve a página e uma API pequena: confere a senha do estúdio, chama o Azure Speech, o Claude e (se ligado) o Runway com chaves que nunca saem do servidor, conta o consumo e salva projetos, imagens, músicas, clipes e sons no repositório pela API do GitHub. Os vídeos prontos vão para um bucket R2 privado, e um Worker separado, o conector, publica no YouTube; o estúdio só fala com ele por um Service Binding interno. Todo o trabalho pesado (animação, mixagem e codificação do vídeo) roda no navegador.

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
| **Clipe IA** | Uma tomada em vídeo gerada pelo Runway (ou enviada), em tela cheia, com título opcional |
| **Encerramento** | Marca, selo e chamada para ação |

Os dez tipos de cena se adaptam a 16:9, 9:16, 1:1 e 4:5, e todas têm legendas.

## Padrões da casa, conferidos antes de exportar

- ✓ Som desde o primeiro quadro
- ✓ Legendas em todas as cenas
- ✓ Nenhum preço em legendas ou na narração (o validador recusa)
- ✓ Narração com voz feminina por padrão

## Por dentro

- **Cloudflare Workers** com arquivos estáticos e um **Durable Object** (SQLite) que conta caracteres de voz e tokens de roteiro por mês.
- **Azure Speech** (voz neural, plano grátis F0) para a narração, via SSML com prosódia, estilos e pausas.
- **Claude** escreve e corrige o roteiro como JSON validado (até três tentativas).
- **API do Runway** (opcional) para clipes Gen-4.5, Gen-4 Turbo e Veo 3.1 Fast, voz ElevenLabs, música e efeitos sonoros, com saldo e uso por modelo no painel.
- **Canvas 2D + WebCodecs + MP4** no navegador; um codificador AAC em WebAssembly é carregado só onde o navegador não tem um (Chrome no Linux).
- **Cloudflare R2** para os vídeos prontos e as legendas, num bucket privado.
- **Conector do YouTube**: Worker separado com o login Google do canal, usado pelo estúdio por Service Binding e pelo Claude como servidor MCP; **YouTube Data API v3** para envio retomável, thumbnails e legendas.
- **API do GitHub** com token restrito a um único repositório, para projetos, imagens, músicas e histórico de versões.
- **Painel de consumo** com os caracteres de voz do mês contra o plano grátis, o custo estimado dos roteiros e os créditos do Runway.
- **Testes automáticos** do esquema do projeto, do SSML, da virada de mês e do conector do YouTube; modo local com Azure, GitHub e Runway simulados para testes de ponta a ponta.

## Situação

O estúdio é uma ferramenta interna da Tecnologia Santos. Este repositório é a vitrine pública, e o código-fonte é privado. Para parcerias ou uma demonstração, fale com a gente em **[tecnologiasantos.com](https://tecnologiasantos.com)**.

<p align="center"><sub>© 2026 Tecnologia Santos · Ribeirão Preto, Brasil</sub></p>
