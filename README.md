# Site da Chunk

Site estático: 5 páginas HTML autossuficientes (CSS e JavaScript estão dentro de cada arquivo).

## Publicar no GitHub Pages
1. Crie um repositório no GitHub (ex.: `chunk-site`).
2. Envie os 5 arquivos `.html` para a raiz do repositório, todos na mesma pasta: `index.html`, `plataforma.html`, `casos-de-uso.html`, `sobre.html`, `contato.html`.
3. Em **Settings → Pages**, escolha **Deploy from a branch**, branch `main` e pasta `/ (root)`.
4. O site fica em `https://SEU-USUARIO.github.io/chunk-site/`.

## Personalizar
- E-mail do formulário: procure `contato@seudominio.com` em `contato.html` (e nas outras páginas, onde o script se repete) e troque pelo seu.
- Cores: variáveis `--navy`, `--amber` etc. no início do `<style>`.
