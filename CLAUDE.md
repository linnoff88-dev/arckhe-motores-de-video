# CLAUDE.md — motores-de-video

Índice explicado dos motores de vídeo do ARCKHÉ (repo público `linnoff88-dev/motores-de-video`, guia em
https://linnoff88-dev.github.io/arckhe-motores-de-video/guia/). Nêo guarda código de motor nenhum.

## Regras

- **Fonte = `catalogo.json` + `i18n/pt.json`.** README PT/EN/ES e `guia/` sêo GERADOS (`gerar.py`); nêo editar à mêo.
- **Fluxo:** editar `catalogo.json` → `python3 traduzir.py` (só chaves novas, pelo `ARCKHÉ-traduz`) → `python3 atualizar-exemplos.py` (relê o histórico do yt-pubx e roda o `gerar.py`) → conferir → commit + push.
- **Nada privado no repo:** o `motores.json` guarda só id, link, título, canal, data e formato do vídeo — nunca o caminho do MP4 de origem. Repo privado aparece como "repositório privado", sem link. Nêo citar fonte, autor ou canal de terceiros (o "Vigia de canal" fica com nome neutro; a regra que identifica os vídeos dele mora em `regras.locais.json`, fora do git).
- **Vitrine só com vídeo aprovado:** vídeo reprovado, refeito ou trocado entra em `excluir` do motor no `catalogo.json`; para escolher a dedo, `fixar`.
- **Autor dos commits:** `linnoff88-dev <linnoff88-dev@gmail.com>`. Publicar = `git push` (Pages por Actions; push de `.github/workflows` pelo remoto SSH).

## Self-learning

When I correct you, or you catch yourself making a mistake: before continuing, add the lesson as a one-line rule at the TOP of the Lessons section below, so it never happens again.

## Lessons

- `gerar.py`: `og:image` e favicon usam URLs absolutas de `SITE` (`.../capa/capa.png`, `.../capa/favicon.ico`); nunca `PAGES../` — dava 404 no Pages. (06/12/2026)
- Capa (`capa/capa.png`) segue o padrão novo: `Arckhé AI` + tagline PT, sem linha de URL. (06/12/2026)
- Rodapé dos banners por idioma: PT `O FUTURO DA INTELIGÊNCIA ARTIFICIAL É AGORA`, EN `THE FUTURE OF ARTIFICIAL INTELLIGENCE IS NOW`, ES `EL FUTURO DE LA INTELIGENCIA ARTIFICIAL ES AHORA`; sempre precedido de `Arckhé AI ·`, sem URL. (06/12/2026)
- Em edição de banner, cobrir só a palavra trocada e preservar o espaço original; se cobrir o espaço, o texto novo cola no seguinte (`ARCKHÉengines`). (06/12/2026)
- Grafia da marca é **ARCKHÉ** (É agudo), nunca `ARCKHÈ`; no rodapé usar só `Arckhé AI ·` + tagline (ver regra de idioma abaixo), sem URL. (06/12/2026)
- Nunca usar a ferramenta `write` em arquivo binário (imagem): salvar sempre via PIL/script. (06/12/2026)
- Pasta de origem `output/explica-<id>` mistura explicavideo e refazvideo: separar pelo registro de produções (coluna Ferramenta), nêo pelo nome da pasta. (09/11/2026)
