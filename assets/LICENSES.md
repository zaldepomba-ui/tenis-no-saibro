# Licenças dos arquivos

- rocketbox/*: Microsoft Rocketbox, MIT (c) 2020 Microsoft (texto em rocketbox/LICENSE-ROCKETBOX.md), GLB via ch-bas/rocketbox-threejs.

## Som (public/assets/som/)
Gravações CC0 1.0 (https://creativecommons.org/publicdomain/zero/1.0/) copiadas dos jogos irmãos, onde foram recortadas de "The Designer's Choice UCS Collection" (Nicholas Judy e outros, item `designers-choice-complete`, https://archive.org/details/designers-choice-complete ) e do Freesound:
- do boxe (`boxe/public/assets/som`): vento-* (Swishes), palma-* (Applause, Single Person), esforco-m-* (Grunts, Efforts), arfa-* (Panting), ar-* (Gasps).
- da sinuca (`sinuca/public/assets/som`): burburinho (Restaurant Or Bar Walla), oh-1, ah-1 (Freesound 870650, 870630, CHallSmith), oh-2, ah-2 (488472, IENBA), palmas (462362, Breviceps).
Originais deste projeto: menu.ogg (composição e render em src/audio/gerar/musica.py) e tudo que é sintetizado em src/audio/synth.js (batidas, quiques, fita, rede, poste, alambrado, passos, escorregão, pássaros, folhas, avisos).
- assets/arte/*: feitos para este jogo (imagens geradas com o Codex/imagegen e tratadas por codigo; lonas, placar pintado, numeros e manchas em Python/PIL com fontes do Windows rasterizadas). Sem marcas, pessoas ou eventos reais. Lista em arte/manifest.json.

## Quadra (public/assets/tex/quadra-*)
Poly Haven, CC0 1.0 (https://polyhaven.com/license), copiadas dos jogos irmaos e tratadas:
- quadra-reboco-* (white_rough_plaster), quadra-madeira-* (dark_wood), quadra-cimento-* (concrete_floor_worn_001): do boxe. quadra-tabua-* (brown_planks_09): do xadrez.
Originais deste projeto, geradas por src/scene/quadra/gerar-texturas.py: quadra-saibro, escova, pisado, macro, marcas, lona, grama, ramos, palma, moita, casca. O ceu e a mata do fundo sao pintados por conta (quadra/ceu.js).
- src/ui/retratos/*.webp: fotos tiradas dentro do proprio jogo (demo/ui.fotos.mjs) das pessoas Rocketbox acima.

- `rocketbox/Sports_{Female_01,Female_02,Male_02,Male_04}.mid.glb`: Microsoft Rocketbox (MIT), roupa, pele e cabelo repintados e costurados por `tools/figurino/montar.py`; marcas e estampas originais removidas (a marca "SAIBRO" e inventada).
- `maos/{camila,rafael}*`: copiadas da sinuca deste repositorio (derivadas do Rocketbox, MIT; ver `sinuca/public/assets/LICENSES.md`).

## Celular (public/assets/celular/)
Tudo ali e copia menor dos arquivos acima, com a mesma licenca de cada original, gerada por `tools/celular-arquivos.mjs` (texturas reduzidas, malhas simplificadas, clipes reamostrados, som em AAC). Nada veio de fora.
