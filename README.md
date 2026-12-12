# Tabuleiro das Oito Rainhas — Estratégias de Busca

Este projeto em Java procura configurações válidas para o problema das oito rainhas. Cada configuração coloca uma rainha em cada coluna; o valor associado à coluna indica sua linha. Durante a construção da árvore de tabuleiros parciais, configurações que já apresentam conflito de linha ou diagonal são descartadas.

## Estratégias implementadas

- **Busca em profundidade:** percorre cada ramo da árvore até seus estados finais antes de voltar e examinar outros ramos.
- **Busca limitada:** percorre os ramos até o limite de profundidade informado. Os estados que alcançam esse limite podem ser retomados para continuar a busca.
- **Busca em largura:** visita os estados por níveis, examinando primeiro os mais próximos do início.
- **Busca iterativa:** combina a busca limitada com o avanço progressivo do limite, retomando os estados que ficaram na fronteira.

O programa executa as quatro estratégias e exibe os tabuleiros completos que atendem às posições de duas rainhas predefinidas no código. Para cada resultado, também imprime a posição registrada pelo contador da busca.

## Como o tabuleiro é validado

Ao adicionar uma rainha, o programa verifica se ela entra em conflito com alguma das rainhas já colocadas. Uma configuração parcial só é expandida se não houver duas rainhas na mesma linha ou na mesma diagonal. Quando o tabuleiro chega ao nível 8, a busca verifica se ele contém as duas rainhas exigidas e, se contiver, registra a solução.

# Imagem

<img src="https://github.com/lucasmlima08/Tabuleiro-das-8rainhas/blob/master/img_rainhas.png" width="800" />
