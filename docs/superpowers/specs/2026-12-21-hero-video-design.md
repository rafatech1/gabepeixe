# Hero em vídeo — design (aprovado)

## Intenção
Trocar a hero atual (960vh, sequência de ~42 MB de quadros WebP controlada por rolagem, canvas) por uma hero fluida, que rode lisa em qualquer dispositivo, usando Cena1/2/3.mp4.

## Metas
- Hero de uma tela (100svh), vídeo nativo sem áudio, cenas em sequência com crossfade.
- Peso baixo: versões desktop e mobile recodificadas; poster para o primeiro paint.
- Mantém título, texto, CTAs e stats por cima.

## Não-metas / anti-metas
- Nada de rolagem controlando quadros; nada de decodificação por canvas.
- Não mexer nas outras seções da página.

## Restrições
- Sem áudio (removido na recodificação, `-an`, e `muted` no HTML).
- `prefers-reduced-motion` e `saveData`: só o poster estático.
- Pétalas (canvas) só em dispositivos com ponteiro fino; grão removido.
- Vídeo pausa fora da viewport e com a aba oculta.

## Abordagens
1. **Dois `<video>` alternando com crossfade (escolhida):** simples, hardware decode, 1 vídeo ativo por vez + pré-carga do próximo.
2. Um vídeo único concatenado: mais simples, mas sem controle por cena e arquivo único maior.
3. Manter scroll-scrub com vídeo: mantém o problema de fluidez.

## Detalhes decididos
- Ordem: Cena1 (pôr do sol, porta abre) → Cena2 (noite, drift) → Cena3 (traseira, fumaça) → loop.
- Desktop: 1280x720 H.264 ~CRF 26, faststart. Mobile: 720x404 (ou 640 de largura), CRF 28. Poster WebP do 1º quadro.
- Remover do `#top` o código de filme, HUD/conta-giros, flash/fade, legendas `.cap`, linha do tempo `.tl2` e `#ld`; ajustar o link `#maq` e o menu.

## A critério do construtor
Duração exata do crossfade (~0,8 s), bitrate final, escolha de fonte via `<source media>` ou JS.
