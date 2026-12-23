# Allp Fit Academia — Cidade Nova (Santana do Paraíso/MG)

Landing page estática (HTML/CSS/JS, sem build), gerada a partir do export
`allp-fit-academia-landing-page.html` com os assets extraídos para arquivos.

## Estrutura

- `index.html` — página completa (hero com filme comandado pela rolagem,
  modalidades, estrutura, planos, horários, FAQ e formulário único → WhatsApp).
- `assets/img-01.png` … `img-15.webp` — logo, poster do hero, fotos dos cards,
  galeria, CTA e capítulos do hero, na ordem em que apareciam no export.
- `assets/og-v1.jpg` — imagem de compartilhamento 1200×630 (og:image/twitter:image).
  Ao publicar, absolutizar og:image/og:url com o domínio final.
- `assets/frames/agachamento-sprite-1.webp` e `-2.webp` — filme do agachamento:
  36 quadros (0–2,4 s do vídeo original, upscale 720×1280, legenda embutida
  removida por inpainting) em 2 sprite sheets 6×3; folha 1 = quadros 1–18,
  folha 2 = quadros 19–36. O JS recorta cada célula com `drawImage`.
- `favicon.ico` / `favicon.png` — ícone na raiz.
- `wrangler.toml` — deploy como Cloudflare Workers static assets.

## Deploy (manual, após aprovação)

```sh
npx wrangler deploy
```

Nada foi publicado a partir deste staging; push/deploy só com aprovação.
