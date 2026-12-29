# Cafés Gelados TOSTES

Vitrine e cardápio dos gelados da TOSTES&CO. É um site estático (HTML, CSS e JavaScript puro, sem build), pronto para o GitHub Pages.

## Arquivos
- `index.html`: estrutura da página e o link das fontes do Google Fonts
- `styles.css`: visual (vitrine, abas, anatomia, carrinho, abertura, homenagem)
- `app.js`: carrossel 3D, categorias, efeitos do fundo, anatomia, carrinho e WhatsApp
- `bebidas.js`: **o arquivo que você edita no dia a dia**. Tem preços, nomes, fontes, cores, efeitos, anatomia, ordem das categorias e o número do WhatsApp.
- `img/`: fotos recortadas com fundo transparente (.webp, 900 px de altura)

## Antes de publicar
1. **WhatsApp:** o número em `bebidas.js` é o mesmo do cardápio principal (`5541988883470`). Se mudar lá, mude aqui também.
2. **Fotos:** as fotos em `img/` são de teste (internet e bancos de imagem, uma delas com marca d'água do Freepik). Troque pelas fotos reais da casa, recortadas com fundo transparente e com o **mesmo nome de arquivo**. Depois confira os pontos da anatomia (campos `y` e `x`) de cada bebida.
3. **Pink Girl e Mango Matcha** usam a mesma foto de teste, uma delas recolorida. Use fotos diferentes.

## Publicar no GitHub Pages
1. Envie todos os arquivos desta pasta para o repositório, mantendo a pasta `img/`.
2. No GitHub, vá em Settings > Pages, escolha a branch `main` e a pasta raiz (`/`).

## Como editar uma bebida (bebidas.js)
- `preco`: valor com centavos (ex.: `17.00`)
- `nome`: uma ou mais linhas, cada uma com texto, fonte, cor e tamanho. Opcionais: `shadow`, `coroa: true`, `enfeite: "laco"`, `ls` (espaçamento) e `caps` (maiúsculas). Toda fonte nova precisa entrar no link do Google Fonts do `index.html`.
- `fundo`: `topo`, `base` (clara, é onde fica o texto), `luz` (cor viva atrás do copo) e `escuro: true` para fundos escuros.
- `efeito`: um efeito ou uma lista deles: `bolhas`, `brilho-dourado`, `po`, `gotas`, `neve`, `coracoes`, `brilhinhos`, `graos`, `folhas`, `sakura`, `floquinhos`, `especiarias`, `avelas`, `morangos`, `lacos`.
- `anatomia`: ingredientes que aparecem ao tocar no copo, com `y`/`x` (posição no copo, de 0 a 1), `lado` (`l` ou `r`), `cor` da camada e `nota` curta.
- `destaque`: selo acima do nome (ex.: `"Mais pedido"`).
- `opcoes`: escolha extra que vai junto no pedido (ex.: Sem café / Com café).
- `homenagem`: tag e cartãozinho de dedicatória (usado no My Lady Latte).
- A ordem das bebidas em cada aba fica no campo `ordem` da categoria.

## Abertura
A abertura com a nevasca aparece em toda visita e fecha quando o cliente toca em qualquer lugar da tela.

## Ligação com o cardápio principal
- O botão "‹ Cardápio" no topo leva para https://cammeo-eng.github.io/Caf-Tostes/.
- No cardápio principal, a pílula com floco de neve ("Gelados") em Bebidas e o item "Cafés gelados" do menu trazem para cá.

## Surpreenda-me
O botão "Surpreenda-me" no topo da vitrine abre uma roleta com os copos girando. Ela para numa bebida aleatória, mostra o nome e o preço, e em "Quero esse!" a vitrine vai até ela. "Girar de novo" sorteia outra.

## Ao publicar qualquer mudança
Troque o número `?v=` nos três links do `index.html` (`styles.css`, `bebidas.js`, `app.js`), por exemplo para a data do dia. Assim o celular do cliente baixa os arquivos novos em vez de usar os antigos guardados.

## Sacola compartilhada (20/11)
A sacola é a mesma do cardápio principal (TOSTES café). Ao trocar de cardápio, ela passa por `sessionStorage["tostes.sacola"]` (lida e apagada na chegada; vale 30 min; ignorada em recarga). Itens do outro cardápio aparecem como "Do cardápio principal" e vão na mesma mensagem do WhatsApp. O formato é o mesmo de `js/cart.js` do repo `Caf-Tostes`: se mudar, mude nos dois e suba o `?v=`.


## Tamanhos
Todas as bebidas têm Médio (355 ml) e Grande (500 ml). O `preco` de cada bebida é o do Grande; o Médio é `config.descontoMedio` (R$ 1,50) mais barato. Para mudar o desconto, edite `descontoMedio` em `bebidas.js`.
