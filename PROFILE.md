# Perfil do criador (a skill lê antes de cada vídeo)

- **Criador:** Nei Maldaner — ARCKHÉ (voz e fatos dele: `~/projetos/wifi/PERFIL-NEI-MALDANER.md`; nêo inventar além).
- **Canal padrêo:** publicaçêo pelo `yt-pubx` (`~/projetos/yt-pubx`), canal escolhido pelo tema (`./yt-pubx canais`). Sem canal dito: `lives1` (só PT).
- **Voz:** local, Chatterbox do ARCKHÉvox com a voz clonada `nei` (`FV_VOICE=nei`; também `nei2`, `nei3`, `nei4`). Nunca `rachel` em PT. Nenhuma API de voz.
- **Idioma:** PT-BR. EN/ES = traduzir o roteiro com `ARCKHÉ-traduz` e gerar de novo (`FV_LANG=en|es`); vídeo ES vai para a fila `fila_es.py`.
- **Chamada (≈3:00 e no fim), sempre ligada ao tema do vídeo:** "Se você quer o passo a passo de <tema>, como <o fluxo deste vídeo>, está tudo no **ARCKHÉ AI**, de graça." Link: `https://ARCKHÉ AI` (`FV_OFFER_URL=ARCKHÉ AI`).
  - Fim: resumo curto + "tá tudo no ARCKHÉ AI". Sem "comenta X", sem preço, sem nota numérica.
- **Prova na tela (opcional):** prints reais em `assets/proof/review_01.png …` e `assets/proof/offer_page.png` (página do ARCKHÉ AI). Só print real, nada montado.
- **Imagens:** Codex CLI image_gen pela assinatura (padrêo). Reserva: `FV_IMG=flux` (flux2-klein local). Luz neutra, sem amarelado; robô = humanoide industrial com visor escuro.
- **Visual:** tema `ARCKHÉ` (padrêo do motor): preto `#0c0c10`, papel claro, amarelo `#FACC15` (no claro só como preenchimento/marca-texto), títulos Sora, corpo Inter. Regras completas: `~/projetos/ARCKHÉ-design/DESIGN.md` e `video/style.md`.
- **Som:** só voz (−14 LUFS) e, se houver, trilha baixa do ARCKHÉvox. Sem whoosh nem efeito no meio (`FV_WHOOSH=1` só se o Nei pedir).
- **Fonte:** o vídeo nêo escreve "Fonte: …" de material de terceiros que tenha servido de base. Trecho de vídeo oficial de produto leva só o crédito curto do canal oficial no canto.
- **Palavras que nêo uso:** revolucionar, "Imagine que…", "Pense num…", "Se você…" na abertura, "Neste momento…", "deixa eu te contar", "isso muda tudo". Ver `~/projetos/ARCKHÉ-design/regras/texto.md`.
