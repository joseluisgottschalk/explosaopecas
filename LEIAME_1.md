# Explosão de pedidos em peças · Di Solle

Abre os pedidos de um controle (padrão 19) pela engenharia (PEENGENH) até os itens da base 48, soma as peças por item e exporta para Excel.

## 1. n8n
1. Importe `API_Explosao_Pedidos_Controle.json` no n8n local.
2. Abra o nó **Monta consulta** e ajuste o bloco `CFG` com os nomes reais das tabelas e campos (cabeçalho e itens do pedido, campo do controle, colunas da PEENGENH e do cadastro de produtos).
3. Confira se o nó **Explode pedidos** está usando a credencial *Microsoft SQL account* e ative o fluxo.
4. Teste no navegador: `http://localhost:5678/webhook/explosao-pedidos?controle=19`

## 2. Página
1. Crie o repositório **Explosao-Pedidos** em `joseluisgottschalk` e envie o `index.html`.
2. Settings → Pages → Deploy from a branch → `main` / `(root)`.
3. Endereço: `https://joseluisgottschalk.github.io/Explosao-Pedidos/`
4. Se o n8n estiver em outro endereço, troque `CFG.webhook` no início do script.

## Como a explosão funciona
- Cada item do pedido é aberto pela PEENGENH, nível por nível, até chegar num item que começa com 48. A quantidade é multiplicada em cada nível.
- Um produto vendido que já é 48 entra como ele mesmo.
- Os itens de pedido cuja estrutura não chega a nenhum 48 aparecem na aba **Sem estrutura 48**, para não sumirem da conta.
- Se a PEENGENH tiver mais de uma estrutura por produto (versões, itens inativos), preencha `engFiltro` (ex.: `g.Ativo = 1`) para não duplicar as peças.

## Excel
Gera três abas: **Peças por item**, **Detalhe por pedido** (item × pedido × produto) e **Sem estrutura 48**.
