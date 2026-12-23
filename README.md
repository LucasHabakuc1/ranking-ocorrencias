# Ranking de Ocorrências

Ranking de faltas e sobras por placa, transportadora, motorista e produto, a partir da planilha de devolução (abas NNC e TRANSPOR.).

O objetivo é achar os veículos com mais faltas, ver o que se repete com eles (produto, motorista, transportadora, período) e buscar uma solução.

- Top veículos com falta, falta de peso, sobra e sobra de peso
- Filtros por período, transportadora, ocorrência e quantidade por veículo
- Resumo de cada placa, com os produtos que mais aparecem
- Assistente sem IA, que entende pedidos como "top 5 veículos", "só faltas" ou "placa BFF-1371"

## Abrir online

https://lucashabakuc1.github.io/ranking-ocorrencias/

## Como usar no computador

1. Baixe em **Code → Download ZIP** e extraia.
2. Abra o `index.html` no navegador.
3. Clique em **Carregar planilha** e escolha a DEVOLUÇÃO.xlsx.

A planilha é lida no próprio navegador e fica guardada só nele. Os dados que aparecem antes de carregar são fictícios.
O `.gitignore` bloqueia TXT, PDF e planilhas, para nenhum arquivo da empresa entrar aqui por engano.
