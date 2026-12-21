# Hero em vídeo — plano de implementação

> Para executar: superpowers:executing-plans (tudo nesta sessão, mudança em um arquivo).

**Goal:** Hero de 100svh com Cena1→2→3 em `<video>` mudo e crossfade, leve em qualquer aparelho.
**Architecture:** Dois `<video>` empilhados alternam (ativo + próximo pré-carregado). Poster `<img>` por baixo. Texto/CTAs/stats mantidos.
**Tech Stack:** HTML/CSS/JS puro, ffmpeg.
**Spec:** docs/superpowers/specs/2026-12-21-hero-video-design.md

## Global Constraints
- Sem áudio: `-an` na recodificação e `muted playsinline` no HTML.
- `prefers-reduced-motion` ou `saveData`: só poster.
- Pausar vídeo fora da viewport e com aba oculta.
- Não alterar as demais seções.

## Review Focus
- `play()` rejeitado (modo economia iOS): poster segue visível, sem erro.
- Aba oculta/volta: retoma sem travar.
- Redimensionar de desktop para mobile: não troca fonte no meio da cena.
- Link `#maq` e `#top` continuam funcionando.
- JS sem erros no console.

### Task 1: Assets
**Files:** Create `hero/c{1,2,3}.mp4`, `hero/c{1,2,3}-m.mp4`, `hero/poster.webp`, `hero/poster-m.webp`
- [ ] Recodificar: desktop 1280x720 CRF 26, mobile 720 de largura CRF 28, `-an -movflags +faststart -pix_fmt yuv420p`; poster do 1º quadro da Cena1.
- [ ] Conferir: `ffprobe` sem stream de áudio; soma dos arquivos mobile < 6 MB.

### Task 2: Marcação, CSS e JS da hero
**Files:** Modify `index.html` (bloco `#top`: CSS, HTML, JS do filme)
- [ ] Substituir CSS/HTML do `#top` (remover canvas `#cv`, HUD, flash, fade, grain, `.cap`, `.tl2`, `#ld`); `#top{height:100svh}`; `#maq` no fim da hero.
- [ ] Substituir o JS "filme de abertura" por `initHero()`: `scenes`, crossfade ~0,8 s, IntersectionObserver, visibilitychange, fallback poster.
- [ ] Atualizar `aria-label` e a meta `claude:search`.

### Task 3: Verificação
- [ ] Abrir no navegador (desktop e 375px), confirmar troca de cenas, sem erros de console, sem requisições a `s/*.webp` na hero.
