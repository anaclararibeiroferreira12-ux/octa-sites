# octa-sites

Site da OCTA (octasites.com.br): sistemas, aplicativos e automações para empresas.

## Onde fica cada coisa

| Endereço | Arquivo | O que é |
|---|---|---|
| `/` | `public/index.html` | Página inicial da OCTA (todas as soluções) |
| `/solucoes/pedidos/` | `public/solucoes/pedidos/index.html` | Sistema de pedidos: plano, demonstração e perguntas |
| `/demos/hamburgueria/` | `public/demos/hamburgueria/index.html` | Demonstração da Mineiro Burger (`?ver=cliente` e `?ver=painel`) |
| `/cartela-exemplo/`, `/relatorio-exemplo/` | `public/...` | Exemplos abertos pela página de pedidos |
| `/api/loja/CODIGO` | `src/index.js` | Servidor de pedidos dos exemplos (Durable Object) |

## Adicionar uma solução nova

1. Na página inicial, copie uma aba (`<button class="aba">`) e um painel (`<article class="painel">`) da seção `#solucoes` e troque os textos.
2. Use o selo certo: `selo disp` (disponível), `selo demo` (demonstração), `selo dev` (em desenvolvimento) ou `selo med` (sob medida).
3. Quando a solução tiver página própria, crie `public/solucoes/NOME/index.html` e coloque o endereço no `sitemap.xml`.

Links antigos da página inicial (`/#planos`, `/#exemplos`, `/#duvidas`...) levam sozinhos para `/solucoes/pedidos/`.
