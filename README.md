# Sorteios da Mega-Sena, da Quina e da Lotofácil

**English summary.** Draw history of three Brazilian lotteries run by Caixa Econômica Federal (Mega-Sena, Quina and Lotofácil), one row per draw: the numbers drawn, the number of top-prize winners and a flag for draws whose numbers all fall between 1 and 31, the range of calendar dates. Snapshot of 2026-12-27. Compiled by mundodasloterias.com.br, an independent site with no link to Caixa. The data backs a study in which, in Mega-Sena and Quina, draws whose numbers were all 31 or lower had on average more winning bets splitting the top prize. It does not change anyone's odds: every combination is equally likely in every draw. What changes is how many other bets chose the drawn combination: if few did, the prize is split among fewer winners. Having one number above 31 does not ensure that a combination is rarely played. Study (in Portuguese): https://mundodasloterias.com.br/estudos/datas-de-aniversario-e-divisao-de-premio/. License: CC BY 4.0 for the computed columns and the file layout; the draw results are published by Caixa under its own terms of use.

## O que é

O histórico completo de sorteios de três loterias da Caixa, uma linha por concurso e um arquivo por jogo. É um retrato da base em 2026-12-27; a versão atualizada a cada concurso está no site:

- https://mundodasloterias.com.br/dados/sorteios-megasena.csv
- https://mundodasloterias.com.br/dados/sorteios-quina.csv
- https://mundodasloterias.com.br/dados/sorteios-lotofacil.csv

Os arquivos do site começam com 4 linhas de comentário (iniciadas por `#`), que alguns leitores de CSV não aceitam; os deste repositório não têm essas linhas e abrem direto.

## Arquivos

| Arquivo | Concursos | Período |
|---|---|---|
| `sorteios-megasena.csv` | 1 a 3099 | 11/03/1996 a 15/12/2026 |
| `sorteios-quina.csv` | 1 a 7196 | 13/03/1994 a 27/12/2026 |
| `sorteios-lotofacil.csv` | 1 a 3864 | 29/09/2003 a 27/12/2026 |

Na Quina, o concurso 380 aparece com data 12/03/1997, como a Caixa publica; pela sequência (379 em 08/03/1998, 381 em 15/03/1998), a data provável é 12/03/1998. O arquivo mantém a data publicada.

UTF-8, vírgula como separador, cabeçalho na primeira linha, sem aspas.

## Colunas

- `concurso`: número do concurso.
- `data`: data do sorteio, no formato AAAA-MM-DD.
- `dezenas`: as dezenas sorteadas em ordem crescente, com dois dígitos e separadas por espaço (6 na Mega-Sena, 5 na Quina, 15 na Lotofácil).
- `maior_dezena`: a maior dezena do sorteio (calculada).
- `todas_ate_31`: 1 quando todas as dezenas do sorteio são 31 ou menos, a faixa das datas de aniversário; 0 nos demais (calculada). Na Lotofácil, cujas dezenas vão de 1 a 25, vale sempre 1 e está ali só para os três arquivos terem as mesmas colunas.
- `ganhadores_faixa_principal`: número de apostas ganhadoras da faixa principal (sena na Mega-Sena, quina na Quina, 15 acertos na Lotofácil), como a Caixa publica.

## Fonte

Resultados oficiais publicados pela Caixa Econômica Federal (https://loterias.caixa.gov.br/). As colunas `maior_dezena` e `todas_ate_31` são calculadas pelo Mundo das Loterias. Este repositório não tem vínculo com a Caixa e não vende apostas.

## Para que serve, e o que estes dados não dizem

Estes arquivos bastam para refazer o estudo [Datas de aniversário e divisão de prêmio](https://mundodasloterias.com.br/estudos/datas-de-aniversario-e-divisao-de-premio/): na Mega-Sena e na Quina, os sorteios com todas as dezenas até 31 tiveram, em média, mais apostas dividindo o prêmio da faixa principal. Na Quina, em 2026-12-27, foram 3,57 apostas ganhadoras por sorteio, contra 0,77 nos demais. O estudo também aplica o mesmo teste a outra crença popular, repetir 9 dezenas do concurso anterior na Lotofácil, onde não se espera efeito, e ali o teste não encontrou diferença; isso se calcula pelas `dezenas` de concursos consecutivos.

O efeito é sobre dividir o prêmio, nunca sobre ganhar. Cada sorteio é independente e todas as combinações têm a mesma probabilidade. O que muda de uma combinação para outra é quantas outras apostas a escolheram: se a combinação sorteada foi pouco jogada, o prêmio é dividido entre menos ganhadores. Ter uma dezena acima de 31 não garante que a combinação seja pouco jogada. Nada nestes dados ajuda a escolher dezenas que saiam mais.

## Licença

As colunas calculadas (`maior_dezena` e `todas_ate_31`) e a organização destes arquivos estão sob a licença [Creative Commons Atribuição 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.pt-br): pode copiar, adaptar e usar, inclusive para fins comerciais, desde que dê o crédito ao Mundo das Loterias, inclua o link da licença e indique se fez alterações. Os resultados dos sorteios (`concurso`, `data`, `dezenas` e `ganhadores_faixa_principal`) são publicados pela Caixa Econômica Federal, que tem os próprios [termos de uso](https://www.caixa.gov.br/termos-de-uso/Paginas/default.aspx); a licença deste repositório não se estende a eles.

## Como citar

> Mundo das Loterias. *Sorteios da Mega-Sena, da Quina e da Lotofácil*, retrato de 2026-12-27. Disponível em https://github.com/eduardoapr/sorteios-mega-quina-lotofacil.
