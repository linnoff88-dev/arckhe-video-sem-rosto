# video-sem-rosto

[![video-sem-rosto](guia/assets/banner.jpg)](https://inematds.github.io/video-sem-rosto/guia/)

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

## O que Ã©

O video-sem-rosto Ã© um kit (uma "skill") que ensina o Claude Code a fazer vÃ­deos explicativos na horizontal sem gravar nada: sem cÃ¢mera, sem avatar. Serve para quem quer explicar uma ferramenta, um repositÃ³rio ou uma novidade em vÃ­deo sem aparecer e sem pagar serviÃ§o de voz. A voz Ã© gerada no seu computador com uma voz clonada, e as cenas mostram a pÃ¡gina real do site, imagens 3D e legenda sincronizada. Para usar, vocÃª precisa do Claude Code, ffmpeg, Python e do inemavox (que faz a voz e a transcriÃ§Ã£o) rodando na mÃ¡quina.

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/video-sem-rosto/guia/** Â· VÃ­deo de teste: [release 1.0.1](https://github.com/inematds/video-sem-rosto/releases/tag/v1.0.1)


## ðŸŽ¬ Exemplos

| Exemplo 1 â€” look reel: o prÃ³prio kit (~40 s) | Exemplo 2 â€” look ledger: yt-pubx (~35 s) |
|---|---|
| [![Exemplo 1 â€” look reel: o prÃ³prio kit (~40 s)](guia/assets/exemplo-reel.jpg)](https://inematds.github.io/video-sem-rosto/guia/assets/exemplo-reel.mp4) | [![Exemplo 2 â€” look ledger: yt-pubx (~35 s)](guia/assets/exemplo-ledger.jpg)](https://inematds.github.io/video-sem-rosto/guia/assets/exemplo-ledger.mp4) |

Clique na imagem para abrir o vÃ­deo. Em 1080p60: [release 1.0.1](https://github.com/inematds/video-sem-rosto/releases/tag/v1.0.1). Os dois saem de `templates/exemplo_30s.py` e `templates/exemplo_ledger.py`.

---

**VÃ­deo explicativo 16:9 sem cÃ¢mera e sem avatar, feito pelo Claude Code a partir de um link ou assunto.**
O agente pesquisa a fonte oficial, escreve o roteiro, vocÃª aprova, a voz Ã© gerada **na sua mÃ¡quina** e cada frase vira uma cena de motion design â€” tÃ­tulo, print real do site, imagem 3D e legenda palavra por palavra â€” em 1080p a 60 quadros.

- ðŸŽ™ï¸ **Voz local** (Chatterbox, voz clonada) com tempo de cada palavra medido por Whisper local â€” **nenhuma API paga**.
- ðŸŽ¨ **Tema INEMA**: preto `#0c0c10`, papel claro, amarelo `#FACC15`, tÃ­tulos Sora, corpo Inter.
- ðŸ–¼ï¸ **Prints reais**: abre a pÃ¡gina, acha o texto que a voz cita e dÃ¡ zoom nele.
- ðŸŽ¬ **3 looks** (reel, cinema, ledger) para os vÃ­deos nÃ£o parecerem todos iguais.
- âœ… **PortÃµes**: roteiro aprovado antes da voz; frase mal falada Ã© gerada de novo; QC tÃ©cnico no fim.

Teste incluÃ­do: um vÃ­deo de ~40 s sobre o prÃ³prio kit (`templates/exemplo_30s.py`).

---

## O processo, do inÃ­cio ao fim

Quem faz: ðŸ§  sessÃ£o com o Nei Â· âš™ï¸ script Â· ðŸ¤– agente (Claude Code seguindo o `SKILL.md`)

| # | Passo | Comando / aÃ§Ã£o | Quem |
|---|---|---|---|
| 1 | Pedir o vÃ­deo | "faz um vÃ­deo sem rosto sobre `<link>`, uns 8 minutos" | ðŸ§  |
| 2 | Pesquisar a fonte oficial e anotar cada fato | lÃª repo/docs/anÃºncio; o que nÃ£o confere fica fora | ðŸ¤– |
| 3 | Escrever o roteiro | `<job>/<TÃ­tulo> - roteiro.md` + `script.txt` (modelo: `templates/roteiro_longo_modelo.md`) | ðŸ¤– |
| 4 | **Aprovar o roteiro** (portÃ£o) | o agente mostra palavras, duraÃ§Ã£o e onde caem as chamadas; nada Ã© gerado antes do "ok" | ðŸ§  |
| 5 | Gerar a voz com tempo por palavra | `python3 scripts/tts.py <job>` â†’ `vo.mp3`, `words.json`, `vo_qc.json` | âš™ï¸ |
| 6 | Imagens 3D (em paralelo com o 5) | `python3 scripts/images.py <job>/img c_x="â€¦" d_y="â€¦"` (Codex pela assinatura) | âš™ï¸ |
| 7 | Prints dos sites (em paralelo com o 5) | `$FVPY scripts/capture.py <url> <job>/cap/x.png "texto"` | âš™ï¸ |
| 8 | Escrever as cenas pelos tempos das palavras | `job.py` copiado de `templates/` (longo: `job_full_template.py` + subagentes por faixa) | ðŸ¤– |
| 9 | Conferir a folha de cenas | `$FVPY job.py stills` â†’ `out/stills.jpg`; corrige e confere de novo | ðŸ¤– |
| 10 | Render 1080p60 | `$FVPY job.py` â†’ `out/<nome>.mp4` | âš™ï¸ |
| 11 | QC tÃ©cnico + olhar a folha | `python3 scripts/qc.py out/<nome>.mp4` | âš™ï¸ + ðŸ¤– |
| 12 | Thumbs + descriÃ§Ã£o com capÃ­tulos | Codex image_gen com o gancho desenhado; capÃ­tulos tirados do roteiro | ðŸ¤– |
| 13 | Publicar | `yt-pubx publicar â€¦ --dry-run` â†’ olhar â†’ publicar; ES vai para `fila_es.py` | ðŸ§  aprova Â· âš™ï¸ publica |

`$FVPY` = `~/projetos/video-sem-rosto/.venv/bin/python` (criado pelo `setup.sh`). Rode render e captura com
`TMPDIR=$(mktemp -d /tmp/fv.XXXX)` na frente: o Chromium aborta com caminho de socket longo demais.

---

## InstalaÃ§Ã£o (uma vez, ~5 min)

PrÃ©-requisitos (o `setup.sh` confere e diz o que falta):

| O quÃª | Para quÃª | Como instalar |
|---|---|---|
| Python 3 + ffmpeg | motor e encode | `sudo apt install python3-venv ffmpeg` |
| [inemavox](https://github.com/inematds/inemavox) | worker do Chatterbox + `venv` com faster-whisper (tempo por palavra) | `git clone https://github.com/inematds/inemavox ~/projetos/inemavox && cd ~/projetos/inemavox && python3 -m venv venv && venv/bin/pip install faster-whisper soundfile numpy` |
| Chatterbox (conda `chatterbox`) | modelo aberto que clona a voz de um Ã¡udio curto (GPU recomendada) | `conda create -n chatterbox python=3.11 -y && ~/miniconda3/envs/chatterbox/bin/pip install chatterbox-tts soundfile` |
| Voz de referÃªncia | a voz que narra: 10 s de fala limpa, `.wav` 24 kHz mono | `ffmpeg -i gravacao.m4a -ss 2 -t 10 -ac 1 -ar 24000 ~/minha-voz.wav && export FV_VOICE=~/minha-voz.wav` |
| Codex CLI logado (opcional) | imagens 3D pela assinatura do ChatGPT | `codex login` â€” sem ele, use sÃ³ prints/logos ou `FV_IMG=flux` se tiver um servidor flux2-klein local |

Caminhos diferentes? `INEMAVOX_DIR`, `CHATTERBOX_PYTHON`, `FV_VOICE` (nome em `FV_VOICE_DIR` ou caminho `.wav`). No INEMA, `FV_VOICE=nei` usa a voz jÃ¡ gravada em `~/projetos/timesmkt3/media/voice-refs/`.

```bash
git clone https://github.com/inematds/video-sem-rosto ~/projetos/video-sem-rosto
cd ~/projetos/video-sem-rosto
bash setup.sh          # cria .venv, instala Playwright+Chromium, confere voz/Whisper, liga a skill
                       # tem que terminar com: SELFTEST PASS
```

Deixe a voz fixa no shell (`echo 'export FV_VOICE=~/minha-voz.wav' >> ~/.bashrc`) e edite o `PROFILE.md`: ele vem com o perfil do INEMA (chamada para o inema.club, publicaÃ§Ã£o pelo yt-pubx, avisos no bot) â€” troque nome, chamada, canal e regras pelos seus. Na 1Âª execuÃ§Ã£o o Whisper large-v3 (~3 GB) e o Chatterbox baixam os pesos. Se o Playwright pedir bibliotecas do sistema: `sudo .venv/bin/python -m playwright install-deps chromium`.

O `setup.sh` cria o link `~/.claude/skills/video-sem-rosto â†’ este repo`. A partir daÃ­, no Claude Code:

```
faz um vÃ­deo sem rosto sobre https://github.com/dono/projeto â€” uns 8 minutos, me mostra o roteiro antes
```

### Teste de 30â€“40 s

```bash
J=~/projetos/output/video-sem-rosto/teste; mkdir -p $J/img $J/cap
cp templates/exemplo_30s.py $J/job.py
cp templates/exemplo_30s.txt $J/script.txt
python3 scripts/tts.py $J                                         # voz + words.json
python3 scripts/images.py $J/img d_clap="a film clapperboard beside an empty tripod" d_monitor="a widescreen monitor with a play button"
TMPDIR=$(mktemp -d /tmp/fv.XXXX) .venv/bin/python scripts/capture.py https://github.com/inematds/yt-pubx $J/cap/gh.png
TMPDIR=$(mktemp -d /tmp/fv.XXXX) .venv/bin/python $J/job.py stills   # olhe out/stills.jpg
TMPDIR=$(mktemp -d /tmp/fv.XXXX) .venv/bin/python $J/job.py          # render
python3 scripts/qc.py $J/out/video-sem-rosto-teste.mp4
```

O exemplo espera `img/d_clap.png`, `img/d_monitor.png` e `cap/gh.png` (os comandos acima geram com esses nomes). Os tempos das cenas sÃ£o os da voz gerada aqui; com outra voz, ajuste os `v.scene(inÃ­cio, fim, â€¦)` lendo o `words.json`.

---

## Como funciona por dentro

### Voz (`scripts/tts.py` + `scripts/_align.py`)
1. O `script.txt` Ã© dividido em **batidas** (linha em branco) e **frases** (atÃ© 160 caracteres).
2. O worker do Chatterbox (inemavox) gera todas as frases numa carga sÃ³ do modelo, com a voz de `FV_VOICE` (padrÃ£o `nei`, cfg 0,6 / exageraÃ§Ã£o 0,6).
3. O Whisper large-v3 local (mesmo lock do explicavideos, um por vez na GPU) corta o silÃªncio da ponta, ouve cada frase e compara com o texto.
4. Frase com semelhanÃ§a < `FV_MIN_SIM` (0,80) Ã© **gerada de novo** (atÃ© 2 vezes). Se continuar ruim, o script para e aponta a frase em `vo_qc.json` â€” reescreva (nÃºmero por extenso, sigla soletrada).
5. Junta com pausas (0,28 s entre frases, 0,55 s entre batidas). O `words.json` leva a **grafia do roteiro** com o tempo ouvido pelo Whisper; palavra sem par Ã© interpolada entre as vizinhas.

| VariÃ¡vel | PadrÃ£o | O que faz |
|---|---|---|
| `FV_VOICE` | `nei` | `nei`, `nei2`, `nei3`, `nei4` ou caminho de um `.wav` de referÃªncia (10 s, 24 kHz mono) |
| `FV_LANG` | `pt` | idioma da voz e do Whisper (`en`, `es`â€¦) |
| `FV_ATEMPO` | `1.0` | acelera a voz (mÃ¡x. 1,15) |
| `FV_MIN_SIM` | `0.80` | semelhanÃ§a mÃ­nima por frase |
| `FV_CFG` / `FV_EXAG` | `0.6` / `0.6` | ajuste do Chatterbox |

### Cenas (`scripts/fv.py`)
Cada cena Ã© **uma pÃ¡gina HTML** com animaÃ§Ãµes CSS em segundos absolutos da narraÃ§Ã£o. O Chromium headless (Playwright) avanÃ§a quadro a quadro com `document.getAnimations()` e manda os quadros para o ffmpeg em pedaÃ§os de 4 s em paralelo; no fim, mistura a voz (âˆ’14 LUFS) e a trilha opcional.

PeÃ§as disponÃ­veis:

| PeÃ§a | O que desenha |
|---|---|
| `kicker(texto, t)` | pÃ­lula no topo com a origem ("GitHub Â· dono/repo") |
| `head(texto, t, per_word=[â€¦])` | tÃ­tulo em caixa alta, palavras entrando no tempo da fala |
| `title(texto, t)` | tÃ­tulo em frase normal |
| `hero(img, t)` | render 3D com borda esfumada e flutuaÃ§Ã£o leve |
| `chip(texto, t, x, y, ico=, accent=)` | etiqueta com Ã­cone Lucide; `accent` = amarela |
| `tile(logo_src("github"), t, x, y, label=)` | Ã­cone de app com logo oficial (Simple Icons) |
| `browser(print, t, x, y, w, h, scroll=, zoom=)` | print real numa janela de navegador, com rolagem e zoom |
| `stamp(texto, t, x, y)` | carimbo vermelho de nÃºmero grande |
| `ring(t, x, y, w, h)` | anel destacando um trecho |
| `card(html, t, x, y, w)` | cartÃ£o branco |
| `cursor_click(t0, t1, x0, y0, x1, y1)` | cursor que anda e clica |
| `big_card([(texto, t), â€¦])` | cartÃ£o amarelo de tela cheia (uma afirmaÃ§Ã£o forte) |
| `clip(mp4, t, x, y, w, start=, credit=)` | trecho mudo de vÃ­deo oficial, com crÃ©dito curto |
| `offer_page(t)` / `reviews_wall(t, dur)` | print da pÃ¡gina do inema.club / depoimentos (opcional, em `assets/proof/`) |

No texto: `*palavra*` = destaque (amarelo no escuro, marca-texto no claro), `_palavra_` = destaque secundÃ¡rio.

### Looks
- **reel** (padrÃ£o): papel â†” preto, chips, render 3D, legenda karaokÃª.
- **cinema**: `Video(job, look="cinema")` + `templates/pieces_cinema.py` â€” imagem real primeiro, Ken Burns lento, letterbox, chamadas apontando para o produto.
- **ledger**: `Video(job, look="ledger")` + `templates/pieces_ledger.py` â€” notas de versÃ£o, contadores, linhas de changelog.

`FV_THEME=inema` (padrÃ£o) aplica as cores e fontes INEMA nos trÃªs. `FV_THEME=original` volta para a paleta creme/laranja do kit de base.

### Som
SÃ³ voz, a âˆ’14 LUFS, e trilha opcional (`<job>/music.mp3`, do inemavox) a âˆ’26 dB. **Sem whoosh** nos cortes (regra INEMA); `FV_WHOOSH=1` liga se for pedido.

### Imagens 3D (`scripts/images.py`)
Codex CLI `image_gen` pela assinatura do ChatGPT (sem API), 3 em paralelo, ~1â€“2 min cada. Estilo da casa acrescentado sozinho: render fosco premium, luz neutra (sem amarelado), um objeto, fundo liso (`c_` papel / `d_` preto), robÃ´ sÃ³ humanoide industrial. Reserva: `FV_IMG=flux` usa o flux2-klein local (`localhost:8000`).

### Prints (`scripts/capture.py`)
Abre a pÃ¡gina em 1600 px (escala 1,5), remove barras fixas e avisos de cookie, salva a pÃ¡gina inteira (atÃ© 6000 px) e um `.json` com a caixa de cada texto pedido â€” para mirar `zoom`, `scroll` e `ring` exatamente no que a voz fala. Sites que bloqueiam headless (Hugging Face, X) precisam de print manual.

---

## Regras do roteiro (resumo do `SKILL.md`)
- A 1Âª frase nomeia a ferramenta e diz o que ela Ã©.
- Uma ideia por frase; explicar como funciona **dentro** da ferramenta, sem caso de uso genÃ©rico.
- Antes Ã— agora = contra a limitaÃ§Ã£o do produto original.
- Sem hype, sem nÃºmero inventado, sem "o README diz", sem narrar rede social.
- Chamada para o **INEMA.CLUB** em ~3:00 e no fim, ligada ao tema do vÃ­deo.
- Trecho de vÃ­deo oficial: 3â€“8 s, mudo, com crÃ©dito curto, no mÃ¡ximo 30 % do vÃ­deo.

---

## Onde isso Ã© Ãºtil nos nossos projetos

O que o kit traz de novo em relaÃ§Ã£o ao que jÃ¡ temos: **voz local com tempo por palavra conferido**, **print real com zoom no texto que a voz cita** (`capture.py` devolve a caixa do texto), **trÃªs looks rotativos** e **polÃ­tica de clipe oficial** (curto, mudo, â‰¤ 30 %). Candidatos, do mais direto ao mais distante:

| Projeto | Como o kit ajuda | ObservaÃ§Ã£o |
|---|---|---|
| **explicavideos** (perfil `sem_avatar`, 2.23.11) | VersÃ£o sem avatar sem depender de gravar no HeyGen: a voz sai do Chatterbox local em minutos | Hoje a versÃ£o sem avatar ainda usa a voz do avatar gravado; aqui nÃ£o hÃ¡ gravaÃ§Ã£o nenhuma |
| **VÃ­deo de projeto/guia no portal** (repos `inematds/*`) | Cada repo novo ganha um vÃ­deo de 2â€“5 min com prints reais do GitHub e do guia, sem custo de HeyGen | Encaixa no fim do `projetos-landing-guia` / `atualiza-portal` |
| **refazvideo** | Alternativa quando nÃ£o hÃ¡ OK para avatar: mesmo roteiro, voz `nei` local, look `cinema` | VÃ­deo de base continua sem crÃ©dito escrito |
| **NotÃ­cia de ferramenta (INEMA.VIDEOS, lives4)** | "Saiu X" vira vÃ­deo de 5â€“8 min no mesmo dia: pesquisa â†’ roteiro â†’ render, com print do anÃºncio | Bom para o volume diÃ¡rio sem gastar crÃ©dito de avatar |
| **VersÃµes EN/ES** | `inema-traduz` no `script.txt` + `FV_LANG=en|es` â€” refaz voz e legenda sem regravar nada | ES segue a fila `fila_es.py` |
| **videos-cursos-inema** | VÃ­deo de trilha/mÃ³dulo com print da pÃ¡gina do curso e zoom no passo | Looks `ledger`/`reel` combinam com aula |
| **docflow / finviral (versÃ£o longa)** | PeÃ§as `stamp`, contador e `big_card` para nÃºmeros | SÃ³ onde o tema Ã© ferramenta ou dado; documentÃ¡rio segue no docflow |
| **video-explicativo / faceless-explainer** | Mesma famÃ­lia (HTML â†’ MP4); vale portar `capture.py` + caixas de texto para lÃ¡ | NÃ£o substitui: esses sÃ£o 1â€“3 min de conceito sem site para mostrar |

NÃ£o substitui: **r7ex / makeshorts / reel-edita** (9:16 com avatar e 7 etapas) nem o **explicavideo com avatar** quando o rosto do Nei Ã© a proposta do vÃ­deo.

---

## Estrutura

```
SKILL.md                    instruÃ§Ãµes que o Claude Code segue
PROFILE.md                  voz, chamada, visual e palavras proibidas do INEMA
setup.sh / requirements.txt instalaÃ§Ã£o + autoteste (SELFTEST PASS)
scripts/fv.py               motor de cenas, tema INEMA, render e mixagem
scripts/tts.py, _align.py   voz local + tempo por palavra + nova geraÃ§Ã£o da frase ruim
scripts/images.py           renders 3D (Codex pela assinatura; flux local de reserva)
scripts/capture.py          print de pÃ¡gina inteira + caixas de texto
scripts/qc.py               QC tÃ©cnico + folha de contato
templates/                  exemplo de 30 s, modelo de roteiro longo, job longo, peÃ§as dos looks cinema/ledger, telas de app
sfx/                        whoosh/pop/tick (desligados por padrÃ£o)
assets/proof/               prints opcionais para a chamada (pÃ¡gina do inema.club, depoimentos)
```

## Pastas de trabalho
Cada vÃ­deo fica em `~/projetos/output/video-sem-rosto/<data>-<slug>/` com `script.txt`, `vo.mp3`, `words.json`, `img/`, `cap/`, `clips/`, `job.py` e `out/`.

## VersÃ£o
`1.0.1` â€” 26/10/2026. HistÃ³rico em `CHANGELOG.md`.

---

Projeto adaptado da comunidade INEMA TDS - Marca Arckhe