# Barbearia 1500 — site

Site estático de uma página. Sem build, sem dependências para instalar:
o `index.html` é autocontido e as bibliotecas vêm de CDN.

## Conteúdo da pasta

| Arquivo             | O que é                                                        |
| ------------------- | -------------------------------------------------------------- |
| `index.html`        | O site inteiro (HTML + CSS + JS). Imagens de apoio embutidas em base64. |
| `video2-scrub.mp4`  | Vídeo da hero, controlado pelo scroll. Reencodado all-intra (240 keyframes) para o scrubbing não pular. |
| `logo-1500.jpg`     | Logotipo usado no loader, na navbar, no mural e no rodapé.      |
| `vercel.json`       | Cache longo para os assets, revalidação no HTML.                |

## Publicar na Vercel

### Opção 1 — CLI

```bash
npm i -g vercel
```

Depois, de dentro desta pasta:

```bash
vercel
```

O primeiro `vercel` faz login e cria o projeto (aceite os padrões: framework
**Other**, sem build command, output no diretório raiz). Para publicar em
produção:

```bash
vercel --prod
```

### Opção 2 — pelo site

Em [vercel.com/new](https://vercel.com/new), arraste esta pasta para a área de
upload, ou conecte o repositório Git e aponte o **Root Directory** para
`barbearia-1500`. Framework Preset: **Other**. Não há build step.

## Rodar localmente

Precisa de um servidor HTTP — abrir o arquivo direto com `file://` bloqueia os
módulos ES (a cena 3D não sobe):

```bash
python -m http.server 8000
```

Depois acesse `http://localhost:8000`.

## Dependências externas (CDN)

- Google Fonts — Cinzel, Cinzel Decorative, Archivo, IBM Plex Mono, Pinyon Script, Doto
- GSAP 3.13 + ScrollTrigger + SplitText — scrubbing do vídeo e reveals
- Lenis 1.3.11 — smooth scroll
- Anime.js 4 — selo que se desenha, word roll, mural e cena 3D
- Three.js 0.180 — seção "A forja" (carregado sob demanda)

O `three` é resolvido por um **import map** no `<head>`; ele é necessário porque
o adaptador Three do Anime.js importa `three` como bare specifier.

## Degradação

O site continua apresentável se algo falhar:

- Sem JS → conteúdo visível, poster do vídeo no lugar da hero.
- Sem WebGL ou `prefers-reduced-motion` → a cena 3D nem é baixada; um poste em
  CSS ocupa o palco.
- CDN indisponível → as camadas de animação são puladas sem quebrar o layout.
