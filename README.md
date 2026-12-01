ï»¿# video-sem-rosto

[![video-sem-rosto](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/arckhe-/guia/)

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## O que êÂ©

O video-sem-rosto êÂ© um kit (uma "skill") que ensina o Claude Code a fazer vêÂ­deos explicativos na horizontal sem gravar nada: sem cêÂ¢mera, sem avatar. Serve para quem quer explicar uma ferramenta, um repositêÂ³rio ou uma novidade em vêÂ­deo sem aparecer e sem pagar serviêÂ§o de voz. A voz êÂ© gerada no seu computador com uma voz clonada, e as cenas mostram a pêÂ¡gina real do site, imagens 3D e legenda sincronizada. Para usar, vocêÂª precisa do Claude Code, ffmpeg, Python e do ARCKHÉvox (que faz a voz e a transcriêÂ§êÂ£o) rodando na mêÂ¡quina.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-/guia/** êÂ· VêÂ­deo de teste: [release 1.0.1](https://github.com/linnoff88-dev/arckhe-video-sem-rosto/releases/tag/v1.0.1)


## ê°Å¸Å½Â¬ Exemplos

| Exemplo 1 ê¢â¬â look reel: o prêÂ³prio kit (~40 s) | Exemplo 2 ê¢â¬â look ledger: yt-pubx (~35 s) |
|---|---|
| [![Exemplo 1 ê¢â¬â look reel: o prêÂ³prio kit (~40 s)](guia/assets/exemplo-reel.jpg)](https://linnoff88-dev.github.io/arckhe-/guia/assets/exemplo-reel.mp4) | [![Exemplo 2 ê¢â¬â look ledger: yt-pubx (~35 s)](guia/assets/exemplo-ledger.jpg)](https://linnoff88-dev.github.io/arckhe-/guia/assets/exemplo-ledger.mp4) |

Clique na imagem para abrir o vêÂ­deo. Em 1080p60: [release 1.0.1](https://github.com/linnoff88-dev/arckhe-video-sem-rosto/releases/tag/v1.0.1). Os dois saem de `templates/exemplo_30s.py` e `templates/exemplo_ledger.py`.

---

**VêÂ­deo explicativo 16:9 sem cêÂ¢mera e sem avatar, feito pelo Claude Code a partir de um link ou assunto.**
O agente pesquisa a fonte oficial, escreve o roteiro, vocêÂª aprova, a voz êÂ© gerada **na sua mêÂ¡quina** e cada frase vira uma cena de motion design ê¢â¬â têÂ­tulo, print real do site, imagem 3D e legenda palavra por palavra ê¢â¬â em 1080p a 60 quadros.

- ê°Å¸Å½â¢ê¯Â¸Â **Voz local** (Chatterbox, voz clonada) com tempo de cada palavra medido por Whisper local ê¢â¬â **nenhuma API paga**.
- ê°Å¸Å½Â¨ **Tema ARCKHÉ**: preto `#0c0c10`, papel claro, amarelo `#FACC15`, têÂ­tulos Sora, corpo Inter.
- ê°Å¸âÂ¼ê¯Â¸Â **Prints reais**: abre a pêÂ¡gina, acha o texto que a voz cita e dêÂ¡ zoom nele.
- ê°Å¸Å½Â¬ **3 looks** (reel, cARCKHÉ, ledger) para os vêÂ­deos nêÂ£o parecerem todos iguais.
- ê¢Åâ¦ **PortêÂµes**: roteiro aprovado antes da voz; frase mal falada êÂ© gerada de novo; QC têÂ©cnico no fim.

Teste incluêÂ­do: um vêÂ­deo de ~40 s sobre o prêÂ³prio kit (`templates/exemplo_30s.py`).

---

## O processo, do inêÂ­cio ao fim

Quem faz: ê°Å¸Â§Â  sessêÂ£o com o Nei êÂ· ê¢Å¡â¢ê¯Â¸Â script êÂ· ê°Å¸Â¤â agente (Claude Code seguindo o `SKILL.md`)

| # | Passo | Comando / aêÂ§êÂ£o | Quem |
|---|---|---|---|
| 1 | Pedir o vêÂ­deo | "faz um vêÂ­deo sem rosto sobre `<link>`, uns 8 minutos" | ê°Å¸Â§Â  |
| 2 | Pesquisar a fonte oficial e anotar cada fato | lêÂª repo/docs/anêÂºncio; o que nêÂ£o confere fica fora | ê°Å¸Â¤â |
| 3 | Escrever o roteiro | `<job>/<TêÂ­tulo> - roteiro.md` + `script.txt` (modelo: `templates/roteiro_longo_modelo.md`) | ê°Å¸Â¤â |
| 4 | **Aprovar o roteiro** (portêÂ£o) | o agente mostra palavras, duraêÂ§êÂ£o e onde caem as chamadas; nada êÂ© gerado antes do "ok" | ê°Å¸Â§Â  |
| 5 | Gerar a voz com tempo por palavra | `python3 scripts/tts.py <job>` ê¢â â `vo.mp3`, `words.json`, `vo_qc.json` | ê¢Å¡â¢ê¯Â¸Â |
| 6 | Imagens 3D (em paralelo com o 5) | `python3 scripts/images.py <job>/img c_x="ê¢â¬Â¦" d_y="ê¢â¬Â¦"` (Codex pela assinatura) | ê¢Å¡â¢ê¯Â¸Â |
| 7 | Prints dos sites (em paralelo com o 5) | `$FVPY scripts/capture.py <url> <job>/cap/x.png "texto"` | ê¢Å¡â¢ê¯Â¸Â |
| 8 | Escrever as cenas pelos tempos das palavras | `job.py` copiado de `templates/` (longo: `job_full_template.py` + subagentes por faixa) | ê°Å¸Â¤â |
| 9 | Conferir a folha de cenas | `$FVPY job.py stills` ê¢â â `out/stills.jpg`; corrige e confere de novo | ê°Å¸Â¤â |
| 10 | Render 1080p60 | `$FVPY job.py` ê¢â â `out/<nome>.mp4` | ê¢Å¡â¢ê¯Â¸Â |
| 11 | QC têÂ©cnico + olhar a folha | `python3 scripts/qc.py out/<nome>.mp4` | ê¢Å¡â¢ê¯Â¸Â + ê°Å¸Â¤â |
| 12 | Thumbs + descriêÂ§êÂ£o com capêÂ­tulos | Codex image_gen com o gancho desenhado; capêÂ­tulos tirados do roteiro | ê°Å¸Â¤â |
| 13 | Publicar | `yt-pubx publicar ê¢â¬Â¦ --dry-run` ê¢â â olhar ê¢â â publicar; ES vai para `fila_es.py` | ê°Å¸Â§Â  aprova êÂ· ê¢Å¡â¢ê¯Â¸Â publica |

`$FVPY` = `~/projetos/arckhe-video-sem-rosto/.venv/bin/python` (criado pelo `setup.sh`). Rode render e captura com
`TMPDIR=$(mktemp -d /tmp/fv.XXXX)` na frente: o Chromium aborta com caminho de socket longo demais.

---

## InstalaêÂ§êÂ£o (uma vez, ~5 min)

PrêÂ©-requisitos (o `setup.sh` confere e diz o que falta):

| O quêÂª | Para quêÂª | Como instalar |
|---|---|---|
| Python 3 + ffmpeg | motor e encode | `sudo apt install python3-venv ffmpeg` |
| [ARCKHÉvox](https://github.com/linnoff88-dev/ARCKHÉvox) | worker do Chatterbox + `venv` com faster-whisper (tempo por palavra) | `git clone https://github.com/linnoff88-dev/ARCKHÉvox ~/projetos/ARCKHÉvox && cd ~/projetos/ARCKHÉvox && python3 -m venv venv && venv/bin/pip install faster-whisper soundfile numpy` |
| Chatterbox (conda `chatterbox`) | modelo aberto que clona a voz de um êÂ¡udio curto (GPU recomendada) | `conda create -n chatterbox python=3.11 -y && ~/miniconda3/envs/chatterbox/bin/pip install chatterbox-tts soundfile` |
| Voz de referêÂªncia | a voz que narra: 10 s de fala limpa, `.wav` 24 kHz mono | `ffmpeg -i gravacao.m4a -ss 2 -t 10 -ac 1 -ar 24000 ~/minha-voz.wav && export FV_VOICE=~/minha-voz.wav` |
| Codex CLI logado (opcional) | imagens 3D pela assinatura do ChatGPT | `codex login` ê¢â¬â sem ele, use sêÂ³ prints/logos ou `FV_IMG=flux` se tiver um servidor flux2-klein local |

Caminhos diferentes? `ARCKHÉVOX_DIR`, `CHATTERBOX_PYTHON`, `FV_VOICE` (nome em `FV_VOICE_DIR` ou caminho `.wav`). No ARCKHÉ, `FV_VOICE=nei` usa a voz jêÂ¡ gravada em `~/projetos/timesmkt3/media/voice-refs/`.

```bash
git clone https://github.com/linnoff88-dev/video-sem-rosto ~/projetos/video-sem-rosto
cd ~/projetos/video-sem-rosto
bash setup.sh          # cria .venv, instala Playwright+Chromium, confere voz/Whisper, liga a skill
                       # tem que terminar com: SELFTEST PASS
```

Deixe a voz fixa no shell (`echo 'export FV_VOICE=~/minha-voz.wav' >> ~/.bashrc`) e edite o `PROFILE.md`: ele vem com o perfil do ARCKHÉ (chamada para o ARCKHÉ AI, publicaêÂ§êÂ£o pelo yt-pubx, avisos no bot) ê¢â¬â troque nome, chamada, canal e regras pelos seus. Na 1êÂª execuêÂ§êÂ£o o Whisper large-v3 (~3 GB) e o Chatterbox baixam os pesos. Se o Playwright pedir bibliotecas do sistema: `sudo .venv/bin/python -m playwright install-deps chromium`.

O `setup.sh` cria o link `~/.claude/skills/video-sem-rosto ê¢â â este repo`. A partir daêÂ­, no Claude Code:

```
faz um vêÂ­deo sem rosto sobre https://github.com/dono/projeto ê¢â¬â uns 8 minutos, me mostra o roteiro antes
```

### Teste de 30ê¢â¬â40 s

```bash
J=~/projetos/output/arckhe-video-sem-rosto/teste; mkdir -p $J/img $J/cap
cp templates/exemplo_30s.py $J/job.py
cp templates/exemplo_30s.txt $J/script.txt
python3 scripts/tts.py $J                                         # voz + words.json
python3 scripts/images.py $J/img d_clap="a film clapperboard beside an empty tripod" d_monitor="a widescreen monitor with a play button"
TMPDIR=$(mktemp -d /tmp/fv.XXXX) .venv/bin/python scripts/capture.py https://github.com/linnoff88-dev/yt-pubx $J/cap/gh.png
TMPDIR=$(mktemp -d /tmp/fv.XXXX) .venv/bin/python $J/job.py stills   # olhe out/stills.jpg
TMPDIR=$(mktemp -d /tmp/fv.XXXX) .venv/bin/python $J/job.py          # render
python3 scripts/qc.py $J/out/video-sem-rosto-teste.mp4
```

O exemplo espera `img/d_clap.png`, `img/d_monitor.png` e `cap/gh.png` (os comandos acima geram com esses nomes). Os tempos das cenas sêÂ£o os da voz gerada aqui; com outra voz, ajuste os `v.scene(inêÂ­cio, fim, ê¢â¬Â¦)` lendo o `words.json`.

---

## Como funciona por dentro

### Voz (`scripts/tts.py` + `scripts/_align.py`)
1. O `script.txt` êÂ© dividido em **batidas** (linha em branco) e **frases** (atêÂ© 160 caracteres).
2. O worker do Chatterbox (ARCKHÉvox) gera todas as frases numa carga sêÂ³ do modelo, com a voz de `FV_VOICE` (padrêÂ£o `nei`, cfg 0,6 / exageraêÂ§êÂ£o 0,6).
3. O Whisper large-v3 local (mesmo lock do explicavideos, um por vez na GPU) corta o silêÂªncio da ponta, ouve cada frase e compara com o texto.
4. Frase com semelhanêÂ§a < `FV_MIN_SIM` (0,80) êÂ© **gerada de novo** (atêÂ© 2 vezes). Se continuar ruim, o script para e aponta a frase em `vo_qc.json` ê¢â¬â reescreva (nêÂºmero por extenso, sigla soletrada).
5. Junta com pausas (0,28 s entre frases, 0,55 s entre batidas). O `words.json` leva a **grafia do roteiro** com o tempo ouvido pelo Whisper; palavra sem par êÂ© interpolada entre as vizinhas.

| VariêÂ¡vel | PadrêÂ£o | O que faz |
|---|---|---|
| `FV_VOICE` | `nei` | `nei`, `nei2`, `nei3`, `nei4` ou caminho de um `.wav` de referêÂªncia (10 s, 24 kHz mono) |
| `FV_LANG` | `pt` | idioma da voz e do Whisper (`en`, `es`ê¢â¬Â¦) |
| `FV_ATEMPO` | `1.0` | acelera a voz (mêÂ¡x. 1,15) |
| `FV_MIN_SIM` | `0.80` | semelhanêÂ§a mêÂ­nima por frase |
| `FV_CFG` / `FV_EXAG` | `0.6` / `0.6` | ajuste do Chatterbox |

### Cenas (`scripts/fv.py`)
Cada cena êÂ© **uma pêÂ¡gina HTML** com animaêÂ§êÂµes CSS em segundos absolutos da narraêÂ§êÂ£o. O Chromium headless (Playwright) avanêÂ§a quadro a quadro com `document.getAnimations()` e manda os quadros para o ffmpeg em pedaêÂ§os de 4 s em paralelo; no fim, mistura a voz (ê¢Ëâ14 LUFS) e a trilha opcional.

PeêÂ§as disponêÂ­veis:

| PeêÂ§a | O que desenha |
|---|---|
| `kicker(texto, t)` | pêÂ­lula no topo com a origem ("GitHub êÂ· dono/repo") |
| `head(texto, t, per_word=[ê¢â¬Â¦])` | têÂ­tulo em caixa alta, palavras entrando no tempo da fala |
| `title(texto, t)` | têÂ­tulo em frase normal |
| `hero(img, t)` | render 3D com borda esfumada e flutuaêÂ§êÂ£o leve |
| `chip(texto, t, x, y, ico=, accent=)` | etiqueta com êÂ­cone Lucide; `accent` = amarela |
| `tile(logo_src("github"), t, x, y, label=)` | êÂ­cone de app com logo oficial (Simple Icons) |
| `browser(print, t, x, y, w, h, scroll=, zoom=)` | print real numa janela de navegador, com rolagem e zoom |
| `stamp(texto, t, x, y)` | carimbo vermelho de nêÂºmero grande |
| `ring(t, x, y, w, h)` | anel destacando um trecho |
| `card(html, t, x, y, w)` | cartêÂ£o branco |
| `cursor_click(t0, t1, x0, y0, x1, y1)` | cursor que anda e clica |
| `big_card([(texto, t), ê¢â¬Â¦])` | cartêÂ£o amarelo de tela cheia (uma afirmaêÂ§êÂ£o forte) |
| `clip(mp4, t, x, y, w, start=, credit=)` | trecho mudo de vêÂ­deo oficial, com crêÂ©dito curto |
| `offer_page(t)` / `reviews_wall(t, dur)` | print da pêÂ¡gina do ARCKHÉ AI / depoimentos (opcional, em `assets/proof/`) |

No texto: `*palavra*` = destaque (amarelo no escuro, marca-texto no claro), `_palavra_` = destaque secundêÂ¡rio.

### Looks
- **reel** (padrêÂ£o): papel ê¢â â preto, chips, render 3D, legenda karaokêÂª.
- **cARCKHÉ**: `Video(job, look="cARCKHÉ")` + `templates/pieces_cARCKHÉ.py` ê¢â¬â imagem real primeiro, Ken Burns lento, letterbox, chamadas apontando para o produto.
- **ledger**: `Video(job, look="ledger")` + `templates/pieces_ledger.py` ê¢â¬â notas de versêÂ£o, contadores, linhas de changelog.

`FV_THEME=ARCKHÉ` (padrêÂ£o) aplica as cores e fontes ARCKHÉ nos trêÂªs. `FV_THEME=original` volta para a paleta creme/laranja do kit de base.

### Som
SêÂ³ voz, a ê¢Ëâ14 LUFS, e trilha opcional (`<job>/music.mp3`, do ARCKHÉvox) a ê¢Ëâ26 dB. **Sem whoosh** nos cortes (regra ARCKHÉ); `FV_WHOOSH=1` liga se for pedido.

### Imagens 3D (`scripts/images.py`)
Codex CLI `image_gen` pela assinatura do ChatGPT (sem API), 3 em paralelo, ~1ê¢â¬â2 min cada. Estilo da casa acrescentado sozinho: render fosco premium, luz neutra (sem amarelado), um objeto, fundo liso (`c_` papel / `d_` preto), robêÂ´ sêÂ³ humanoide industrial. Reserva: `FV_IMG=flux` usa o flux2-klein local (`localhost:8000`).

### Prints (`scripts/capture.py`)
Abre a pêÂ¡gina em 1600 px (escala 1,5), remove barras fixas e avisos de cookie, salva a pêÂ¡gina inteira (atêÂ© 6000 px) e um `.json` com a caixa de cada texto pedido ê¢â¬â para mirar `zoom`, `scroll` e `ring` exatamente no que a voz fala. Sites que bloqueiam headless (Hugging Face, X) precisam de print manual.

---

## Regras do roteiro (resumo do `SKILL.md`)
- A 1êÂª frase nomeia a ferramenta e diz o que ela êÂ©.
- Uma ideia por frase; explicar como funciona **dentro** da ferramenta, sem caso de uso genêÂ©rico.
- Antes êâ agora = contra a limitaêÂ§êÂ£o do produto original.
- Sem hype, sem nêÂºmero inventado, sem "o README diz", sem narrar rede social.
- Chamada para o **ARCKHÉ AI** em ~3:00 e no fim, ligada ao tema do vêÂ­deo.
- Trecho de vêÂ­deo oficial: 3ê¢â¬â8 s, mudo, com crêÂ©dito curto, no mêÂ¡ximo 30 % do vêÂ­deo.

---

## Onde isso êÂ© êÂºtil nos nossos projetos

O que o kit traz de novo em relaêÂ§êÂ£o ao que jêÂ¡ temos: **voz local com tempo por palavra conferido**, **print real com zoom no texto que a voz cita** (`capture.py` devolve a caixa do texto), **trêÂªs looks rotativos** e **polêÂ­tica de clipe oficial** (curto, mudo, ê¢â°Â¤ 30 %). Candidatos, do mais direto ao mais distante:

| Projeto | Como o kit ajuda | ObservaêÂ§êÂ£o |
|---|---|---|
| **explicavideos** (perfil `sem_avatar`, 2.23.11) | VersêÂ£o sem avatar sem depender de gravar no HeyGen: a voz sai do Chatterbox local em minutos | Hoje a versêÂ£o sem avatar ainda usa a voz do avatar gravado; aqui nêÂ£o hêÂ¡ gravaêÂ§êÂ£o nenhuma |
| **VêÂ­deo de projeto/guia no portal** (repos `linnoff88-dev/*`) | Cada repo novo ganha um vêÂ­deo de 2ê¢â¬â5 min com prints reais do GitHub e do guia, sem custo de HeyGen | Encaixa no fim do `projetos-landing-guia` / `atualiza-portal` |
| **refazvideo** | Alternativa quando nêÂ£o hêÂ¡ OK para avatar: mesmo roteiro, voz `nei` local, look `cARCKHÉ` | VêÂ­deo de base continua sem crêÂ©dito escrito |
| **NotêÂ­cia de ferramenta (ARCKHÉ.VIDEOS, lives4)** | "Saiu X" vira vêÂ­deo de 5ê¢â¬â8 min no mesmo dia: pesquisa ê¢â â roteiro ê¢â â render, com print do anêÂºncio | Bom para o volume diêÂ¡rio sem gastar crêÂ©dito de avatar |
| **VersêÂµes EN/ES** | `ARCKHÉ-traduz` no `script.txt` + `FV_LANG=en|es` ê¢â¬â refaz voz e legenda sem regravar nada | ES segue a fila `fila_es.py` |
| **videos-cursos-ARCKHÉ** | VêÂ­deo de trilha/mêÂ³dulo com print da pêÂ¡gina do curso e zoom no passo | Looks `ledger`/`reel` combinam com aula |
| **docflow / finviral (versêÂ£o longa)** | PeêÂ§as `stamp`, contador e `big_card` para nêÂºmeros | SêÂ³ onde o tema êÂ© ferramenta ou dado; documentêÂ¡rio segue no docflow |
| **video-explicativo / faceless-explainer** | Mesma famêÂ­lia (HTML ê¢â â MP4); vale portar `capture.py` + caixas de texto para lêÂ¡ | NêÂ£o substitui: esses sêÂ£o 1ê¢â¬â3 min de conceito sem site para mostrar |

NêÂ£o substitui: **r7ex / makeshorts / reel-edita** (9:16 com avatar e 7 etapas) nem o **explicavideo com avatar** quando o rosto do Nei êÂ© a proposta do vêÂ­deo.

---

## Estrutura

```
SKILL.md                    instruêÂ§êÂµes que o Claude Code segue
PROFILE.md                  voz, chamada, visual e palavras proibidas do ARCKHÉ
setup.sh / requirements.txt instalaêÂ§êÂ£o + autoteste (SELFTEST PASS)
scripts/fv.py               motor de cenas, tema ARCKHÉ, render e mixagem
scripts/tts.py, _align.py   voz local + tempo por palavra + nova geraêÂ§êÂ£o da frase ruim
scripts/images.py           renders 3D (Codex pela assinatura; flux local de reserva)
scripts/capture.py          print de pêÂ¡gina inteira + caixas de texto
scripts/qc.py               QC têÂ©cnico + folha de contato
templates/                  exemplo de 30 s, modelo de roteiro longo, job longo, peêÂ§as dos looks cARCKHÉ/ledger, telas de app
sfx/                        whoosh/pop/tick (desligados por padrêÂ£o)
assets/proof/               prints opcionais para a chamada (pêÂ¡gina do ARCKHÉ AI, depoimentos)
```

## Pastas de trabalho
Cada vêÂ­deo fica em `~/projetos/output/arckhe-video-sem-rosto/<data>-<slug>/` com `script.txt`, `vo.mp3`, `words.json`, `img/`, `cap/`, `clips/`, `job.py` e `out/`.

## VersêÂ£o
`1.0.1` ê¢â¬â 26/10/2026. HistêÂ³rico em `CHANGELOG.md`.

---

Projeto  - ARCKHÉe