# Piolho Barber Shop — plano de criação

**Conceito (1 frase):** uma galeria de rua com cadeira de barbeiro: estrutura de museu, textura de muro, e a cor só aparece onde existe arte.

## Sitemap (capítulos)
00 Preloader · 01 Hero "Encontre o seu diferente." · 02 Manifesto (plano A) · 03 A Casa · 04 Obras ·
05 O Artista · 06 Serviços (cardápio) · 07 Plano Fidelidade · 08 Curso · 09 Capilar (fundo papel) ·
10 Prova (4,9 / 274) · 11 Visite · 12 CTA final + rodapé

## Tokens
- Cor: asfalto #0B0B0C · concreto #151517 · linha #26262A · papel #F0EDE8 · grafite #8A8A8F · piolho #E63030
- Crazy set (só Obras + gestos de spray + "aberto"): verde #39E27A · rosa-bebê #FFC2DC · pink #FF2D8A
- Tipo: Anybody (display, eixo wdth animado) · Grenze Gotisch (wordmark, numerais, 1 palavra/seção) · Barlow (texto) · JetBrains Mono (etiquetas)
- Grid: 12 col / 4 col, gutter 24/16, margem clamp(16px,4vw,64px), máx 1600px
- Motion: ease-out cubic-bezier(.16,1,.3,1) · ease-inout cubic-bezier(.65,0,.35,1) · 200/400/900/1400ms

## Momentos-assinatura (desktop / mobile / reduced)
1. Preloader: contador 000→100 + "Piolho" peso 100→900 + saída spray / 1,2s / nenhum
2. Vídeo dentro de "PIOLHO": hero fixado, palavra escala e some, H1 entra / vídeo full-bleed zoom 1.08→1 / poster estático
3. Largura variável: h2 wdth 60→120 em scrub / só entrada / fixo
4. Liga a luz: grade hex DrawSVG em scrub, glow, foto revelada / desenho automático / grade acesa
5. Cor onde é arte: scroll horizontal fixado, P&B→cor no centro, skew ≤4° / scroll-snap + IO / tudo colorido
6. Lambe-lambe: pôster cola de cima pra baixo e assenta girado / igual mais curto / fade

## Assets
- Hero: vídeo Cloudinary do cliente (fallback local obra-movimento.mp4), poster extraído do próprio vídeo
- Casa: stills extraídos do tour (casa-tour.mp4): mural "brighter day", lettering, cadeira, sinuca, poltronas
- Obras: 7 fotos + 1 vídeo (obra-movimento.mp4)
