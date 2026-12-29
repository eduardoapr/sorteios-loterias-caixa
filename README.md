# Sorteios de 8 loterias da Caixa

**English summary.** Draw history of eight Brazilian lotteries run by Caixa Econômica Federal (Mega-Sena, Lotofácil, Quina, Dupla Sena, Dia de Sorte, +Milionária, Lotomania and Timemania), one CSV file per game and one row per draw: the numbers drawn, the number of top-prize winners and a flag for draws whose numbers are all 31 or lower, the range of calendar dates. Snapshot of 2026-12-28. Compiled by mundodasloterias.com.br, an independent site with no link to Caixa. The Mega-Sena, Quina and Lotofácil files back a study in which, in Mega-Sena and Quina, draws whose numbers were all 31 or lower had on average more winning bets splitting the top prize. It does not change anyone's odds: every combination is equally likely in every draw. What changes is how many other bets chose the drawn combination: if few did, the prize is split among fewer winners. Having one number above 31 does not ensure that a combination is rarely played. Study (in Portuguese): https://mundodasloterias.com.br/estudos/datas-de-aniversario-e-divisao-de-premio/. License: CC BY 4.0 for the computed columns and the file layout; the draw results are published by Caixa under its own terms of use.

## O que é

O histórico completo dos sorteios de oito loterias da Caixa, um arquivo por jogo e uma linha por concurso. É um retrato da base em 2026-12-28. A versão atualizada a cada concurso está em https://mundodasloterias.com.br/dados/, com os mesmos nomes de arquivo (por exemplo, https://mundodasloterias.com.br/dados/sorteios-megasena.csv).

Lá os CSVs começam com 4 linhas de comentário (iniciadas por `#`), que alguns leitores não aceitam; os deste repositório não têm essas linhas e abrem direto. O site oferece também uma planilha Excel por jogo, com o valor do prêmio, o Mês da Sorte e o Time do Coração, que não estão nestes arquivos.

## Arquivos

| Arquivo | Jogo | Concursos | Período |
|---|---|---|---|
| `sorteios-megasena.csv` | Mega-Sena | 1 a 3099 | 11/03/1996 a 15/12/2026 |
| `sorteios-lotofacil.csv` | Lotofácil | 1 a 3865 | 29/09/2003 a 28/12/2026 |
| `sorteios-quina.csv` | Quina | 1 a 7197 | 13/03/1994 a 28/12/2026 |
| `sorteios-duplasena.csv` | Dupla Sena | 1 a 3049 | 06/11/2001 a 28/12/2026 |
| `sorteios-diadesorte.csv` | Dia de Sorte | 1 a 1383 | 19/05/2018 a 28/12/2026 |
| `sorteios-maismilionaria.csv` | +Milionária | 1 a 419 | 28/05/2022 a 27/12/2026 |
| `sorteios-lotomania.csv` | Lotomania | 1 a 3016 | 02/10/1999 a 28/12/2026 |
| `sorteios-timemania.csv` | Timemania | 1 a 2486 | 01/03/2008 a 27/12/2026 |

UTF-8, vírgula como separador, cabeçalho na primeira linha, sem aspas.

## Colunas

As seis primeiras são iguais nos oito arquivos:

- `concurso`: número do concurso.
- `data`: data do sorteio, no formato AAAA-MM-DD.
- `dezenas`: as dezenas sorteadas em ordem crescente, com dois dígitos e separadas por espaço (6 na Mega-Sena, na Dupla Sena e na +Milionária, 15 na Lotofácil, 5 na Quina, 7 no Dia de Sorte e na Timemania, 20 na Lotomania). Leia como texto: na Lotomania, o 00 vale zero e vem primeiro.
- `maior_dezena`: a maior dezena do sorteio (calculada).
- `todas_ate_31`: 1 quando todas as dezenas do sorteio são 31 ou menos, a faixa das datas de aniversário; 0 nos demais (calculada). Vale sempre 1 na Lotofácil e no Dia de Sorte, que não têm dezena acima de 31, e é 0 em todos os concursos da Lotomania até este retrato (ali o 00 conta como 31 ou menos).
- `ganhadores_faixa_principal`: número de apostas ganhadoras da faixa principal, como a Caixa publica: sena na Mega-Sena e na Dupla Sena, quina na Quina, 15 acertos na Lotofácil, 7 no Dia de Sorte e na Timemania, 20 na Lotomania, e 6 acertos com 2 trevos na +Milionária.

Dois jogos têm colunas a mais, no fim da linha:

- `dezenas_2`, `maior_dezena_2`, `todas_ate_31_2` e `ganhadores_faixa_principal_2`: só na Dupla Sena, as mesmas colunas para o 2º sorteio do concurso.
- `trevos`: só na +Milionária, os 2 trevos sorteados (de 1 a 6), separados por espaço. Não entram em `maior_dezena` nem em `todas_ate_31`.

## O que sai diferente do esperado

- Quina, concurso 380: a Caixa publica a data 12/03/1997; pela sequência (379 em 08/03/1998, 381 em 15/03/1998), a provável é 12/03/1998. O arquivo mantém a publicada.
- Dupla Sena, concurso 828: a Caixa publica a data 12/01/2009; pela sequência (827 em 09/01/2010, 829 em 15/01/2010), a provável é 12/01/2010. O arquivo mantém a publicada.
- Timemania, concurso 1307: a Caixa publica 8 dezenas, e não 7. As 8 estão em `dezenas`.

## Fonte

Resultados oficiais publicados pela Caixa Econômica Federal (https://loterias.caixa.gov.br/). As colunas marcadas como calculadas são do Mundo das Loterias. Este repositório não tem vínculo com a Caixa e não vende apostas.

## Para que serve, e o que estes dados não dizem

Os arquivos da Mega-Sena, da Quina e da Lotofácil bastam para refazer o estudo [Datas de aniversário e divisão de prêmio](https://mundodasloterias.com.br/estudos/datas-de-aniversario-e-divisao-de-premio/): na Mega-Sena e na Quina, os sorteios com todas as dezenas até 31 tiveram, em média, mais apostas dividindo o prêmio da faixa principal. Na Quina, em 2026-12-28, foram 3,57 apostas ganhadoras por sorteio, contra 0,77 nos demais. O estudo também aplica o mesmo teste a outra crença popular, repetir 9 dezenas do concurso anterior na Lotofácil, onde não se espera efeito, e ali o teste não encontrou diferença; isso se calcula pelas `dezenas` de concursos consecutivos. Os outros cinco jogos não fazem parte do estudo.

O efeito é sobre dividir o prêmio, nunca sobre ganhar. Cada sorteio é independente e todas as combinações têm a mesma probabilidade. O que muda de uma combinação para outra é quantas outras apostas a escolheram: se a combinação sorteada foi pouco jogada, o prêmio é dividido entre menos ganhadores. Ter uma dezena acima de 31 não garante que a combinação seja pouco jogada. Nada nestes dados ajuda a escolher dezenas que saiam mais.

## Licença

As colunas calculadas (`maior_dezena`, `todas_ate_31` e, na Dupla Sena, `maior_dezena_2` e `todas_ate_31_2`) e a organização destes arquivos estão sob a licença [Creative Commons Atribuição 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.pt-br): pode copiar, adaptar e usar, inclusive para fins comerciais, desde que dê o crédito ao Mundo das Loterias, inclua o link da licença e indique se fez alterações. Os resultados dos sorteios (concurso, data, dezenas, trevos e ganhadores) são publicados pela Caixa Econômica Federal, que tem os próprios [termos de uso](https://www.caixa.gov.br/termos-de-uso/Paginas/default.aspx); a licença deste repositório não se estende a eles.

## Como citar

> Mundo das Loterias. *Sorteios de 8 loterias da Caixa*, retrato de 2026-12-28. DOI: https://doi.org/10.5281/zenodo.25696306.

O DOI acima vale para todas as versões; cada retrato guardado no Zenodo tem também o seu. Até o retrato de 27/12/2026, o conjunto tinha só a Mega-Sena, a Quina e a Lotofácil, e o endereço do repositório vem dessa época. Os outros cinco jogos entraram depois, e os três arquivos antigos seguem com as mesmas colunas.
