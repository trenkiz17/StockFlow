# StockFlow · Operação de estoque

Registre entradas e saídas por código e confira os itens que precisam de reposição.

[Abrir demonstração](https://trenkiz17.github.io/portifolio/apps/StockFlow/) · [Baixar ZIP](https://github.com/trenkiz17/StockFlow/archive/refs/heads/main.zip) · [Portfólio](https://trenkiz17.github.io/portifolio/)

![Tela inicial de StockFlow](painel.webp)

## Teste rápido

Extraia o ZIP e abra `index.html` no navegador. Pesquise por 1001, registre uma saída e confira o saldo. Uma saída maior que o estoque deve ser recusada.

## Operação

O produto começa com saldo zero. Use Entrada para registrar o primeiro lote. A aplicação bloqueia códigos repetidos e saldo negativo. O limite de reposição inclui a quantidade mínima. O valor total usa custo unitário × saldo.

Etiquetas Code 39 com códigos numéricos internos. Leitores que funcionam como teclado podem preencher a busca e enviar Enter para selecionar o item. A leitura de câmera não é necessária. Cadastros e histórico ficam no localStorage. Exporte antes de zerar.


## Estrutura

- `app.js` contém as regras da aplicação e eventos da interface.
- `ui.js` e `ui.css` oferecem funções visuais, formatação e tema.
- `index.html` reúne os controles da tela. Use **Imprimir / PDF** para abrir o diálogo de impressão.

A demonstração é individual e usa dados fictícios. Utilize exemplos sem dados pessoais. O armazenamento do navegador, quando usado, depende da origem e das configurações locais. Limpar os dados do site apaga esses registros.

Projeto educacional de [Leonardo Barbosa Silva](https://github.com/trenkiz17).

## Teste de interface

Com Python 3.11 ou superior e um ambiente virtual, execute na raiz do projeto. O teste usa uma sessão descartável do Chromium.

```sh
python -m pip install playwright
python -m playwright install chromium
python test_ui.py
```
