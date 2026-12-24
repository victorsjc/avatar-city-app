# Vila Pitanga

Jogo web de avatar em um único arquivo (`index.html`), sem dependências nem etapa de build.

## Rodar no computador
Abra `index.html` no navegador.

## Subir no GitHub
1. Crie um repositório novo em https://github.com/new
2. Na página do repositório, use "uploading an existing file" (ou Add file > Upload files).
3. Envie os arquivos descompactados (não o .zip). Como são mais de 100, use o terminal (veja abaixo) ou o GitHub Desktop.

## Publicar na Vercel
1. Em https://vercel.com/new, importe o repositório.
2. Framework Preset: **Other**. Deixe os comandos de build vazios.
3. Clique em **Deploy**.

## Observações
- O progresso (moedas, roupas) fica salvo apenas no navegador de cada jogador.
- As fontes vêm do Google Fonts; sem internet, o navegador usa uma fonte padrão.

## Pasta `assets/`
Todas as imagens do jogo, em SVG (editável) e PNG (fundo transparente quando há):
`cenarios/`, `mapa/`, `personagens/`, `roupas/`, `cabelos/` e `icones/`.

O `index.html` desenha tudo por código e **não carrega** esses arquivos: trocar uma imagem aqui não muda o jogo.
As roupas e os cortes aparecem vestidos em um personagem. Os emojis (comidas e enfeites) variam conforme o sistema.

## Enviar pelo terminal
O envio pelo site do GitHub aceita no máximo 100 arquivos por vez. Para enviar tudo de uma vez:

```bash
git init
git add .
git commit -m "Vila Pitanga"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/SEU_REPOSITORIO.git
git push -u origin main
```
