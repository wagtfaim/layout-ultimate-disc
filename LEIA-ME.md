# Site do jogo (Layout: Ultimate Disc)

Site de uma página, com botão de idioma EN/PT. Abre em inglês; quem está com o navegador em
português já vê em português; a escolha da pessoa fica salva.

- `index.html`: o site inteiro (textos em inglês no HTML; os em português no objeto `PT`, no fim do arquivo).
- `assets/`: imagens (`pt/` tem as capturas com o jogo em português).

## Ver no computador

Na pasta do projeto: `python -m http.server 8765` e abra `http://localhost:8765/site/`.

## Antes de publicar

1. **Vídeos:** no fim do `index.html`, em `VIDEOS`, troque os caminhos `../video/...mp4` pelos
   links do YouTube (`https://www.youtube.com/watch?v=...`). O site abre o vídeo do YouTube numa
   janela. Sem isso, os botões de vídeo não funcionam no site publicado (os `.mp4` têm de 28 a
   89 MB e não vão junto).
2. **Feedback:** crie o formulário seguindo o `FORMULARIO-FEEDBACK.md` e troque
   `https://forms.gle/SEU-FORMULARIO` na constante `FEEDBACK` (fim do `index.html`). O mesmo link
   vai no jogo (`scripts/hud.gd`, `FEEDBACK_URL`).
3. **Download:** troque `SEU-USUARIO` no link do itch.io (seção *Ready for the pull?*) pelo seu
   usuário, depois que a página do itch.io existir.

## Publicar de graça (GitHub Pages)

1. Crie uma conta em github.com e um repositório público, por exemplo `layout-ultimate-disc`.
2. *Add file › Upload files*: arraste o **conteúdo** desta pasta (`index.html` e `assets/`).
3. *Settings › Pages › Branch: main / (root) › Save*.
4. Em um ou dois minutos o site fica em `https://SEU-USUARIO.github.io/layout-ultimate-disc/`.

Depois, ponha esse endereço na página do itch.io e nas suas redes.
