# Sorteios das loterias da Caixa

Histórico completo dos sorteios dos jogos listados abaixo, com um arquivo CSV por jogo e uma linha por concurso. Retrato de 2026-12-28, compilado pelo [Mundo das Loterias](https://mundodasloterias.com.br/), site independente, que não tem vínculo com a Caixa e não vende apostas.

**English summary.** Full draw history of the Brazilian lotteries run by Caixa Econômica Federal listed below, one CSV file per game and one row per draw: the numbers drawn, the number of top-prize winners and a flag for draws whose numbers are all 31 or lower, the range of calendar dates. Snapshot of 2026-12-28. Compiled by mundodasloterias.com.br, an independent site with no link to Caixa. Every combination is equally likely in every draw, and nothing here changes anyone's odds. License: CC BY 4.0 for the computed columns and the file layout; the draw results are published by Caixa under its own terms of use.

## Onde encontrar

| Lugar | Para quê |
|---|---|
| [Site](https://mundodasloterias.com.br/dados/) | A versão atualizada a cada concurso, em CSV e em Excel |
| [GitHub](https://github.com/eduardoapr/sorteios-loterias-caixa) | Os retratos datados, com o histórico de mudanças |
| [Kaggle](https://www.kaggle.com/datasets/eduardoapr/sorteios-loterias-caixa) | Cópia do último retrato, para explorar e usar em notebooks |
| [Zenodo](https://doi.org/10.5281/zenodo.25696306) | Cada retrato guardado com DOI, para citar |

Os nomes de arquivo são os mesmos em todos. No site, os CSVs começam com 4 linhas de comentário (iniciadas por `#`), que alguns programas não aceitam; os deste conjunto não têm essas linhas e abrem direto. A planilha Excel do site traz também o valor do prêmio, o Mês da Sorte e o Time do Coração, que não estão aqui.

## Jogos e arquivos

| Arquivo | Jogo | Dezenas por sorteio | Faixa principal | Concursos | Período |
|---|---|---|---|---|---|
| `sorteios-megasena.csv` | Mega-Sena | 6, de 01 a 60 | 6 acertos | 1 a 3099 | 11/03/1996 a 15/12/2026 |
| `sorteios-lotofacil.csv` | Lotofácil | 15, de 01 a 25 | 15 acertos | 1 a 3865 | 29/09/2003 a 28/12/2026 |
| `sorteios-quina.csv` | Quina | 5, de 01 a 80 | 5 acertos | 1 a 7197 | 13/03/1994 a 28/12/2026 |
| `sorteios-duplasena.csv` | Dupla Sena | 6, de 01 a 50, em dois sorteios | 6 acertos | 1 a 3049 | 06/11/2001 a 28/12/2026 |
| `sorteios-diadesorte.csv` | Dia de Sorte | 7, de 01 a 31 | 7 acertos | 1 a 1383 | 19/05/2018 a 28/12/2026 |
| `sorteios-maismilionaria.csv` | +Milionária | 6, de 01 a 50, e 2 trevos, de 1 a 6 | 6 acertos e 2 trevos | 1 a 419 | 28/05/2022 a 27/12/2026 |
| `sorteios-lotomania.csv` | Lotomania | 20, de 00 a 99 | 20 acertos | 1 a 3016 | 02/10/1999 a 28/12/2026 |
| `sorteios-timemania.csv` | Timemania | 7, de 01 a 80 | 7 acertos | 1 a 2486 | 01/03/2008 a 27/12/2026 |

O período de cada jogo termina no último sorteio dele antes do retrato. Outras loterias da Caixa não estão neste conjunto. Formato: UTF-8, vírgula como separador, cabeçalho na primeira linha, sem aspas.

## Colunas

Todos os arquivos começam com as mesmas seis colunas:

| Coluna | O que traz | Origem |
|---|---|---|
| `concurso` | Número do concurso | Caixa |
| `data` | Data do sorteio, no formato AAAA-MM-DD | Caixa |
| `dezenas` | Dezenas sorteadas, em ordem crescente, com dois dígitos e separadas por espaço | Caixa |
| `maior_dezena` | A maior dezena do sorteio | Calculada |
| `todas_ate_31` | 1 quando todas as dezenas são 31 ou menos, a faixa das datas de aniversário; 0 nos demais | Calculada |
| `ganhadores_faixa_principal` | Número de apostas ganhadoras da faixa principal | Caixa |

Alguns jogos têm colunas a mais, no fim da linha:

| Coluna | Jogo | O que traz | Origem |
|---|---|---|---|
| `dezenas_2` | Dupla Sena | Dezenas do 2º sorteio | Caixa |
| `maior_dezena_2` | Dupla Sena | A maior dezena do 2º sorteio | Calculada |
| `todas_ate_31_2` | Dupla Sena | O mesmo que `todas_ate_31`, para o 2º sorteio | Calculada |
| `ganhadores_faixa_principal_2` | Dupla Sena | Apostas ganhadoras da faixa principal no 2º sorteio | Caixa |
| `trevos` | +Milionária | Os 2 trevos sorteados, separados por espaço; não entram nas colunas calculadas | Caixa |

Cuidados ao ler:

- A chave de cada linha é `concurso`, não `data`: na Quina e na Lotofácil, algumas datas aparecem em mais de um concurso.
- Leia `dezenas` como texto. Na Lotomania, o 00 vale zero, vem primeiro e conta como 31 ou menos.
- `todas_ate_31` vale sempre 1 na Lotofácil e no Dia de Sorte, que não têm dezena acima de 31, e é 0 em todos os concursos da Lotomania até este retrato.

## Diferenças conhecidas

O arquivo mantém o que a Caixa publica, mesmo nestes casos:

| Jogo | Concurso | O que a Caixa publica | O que se esperaria |
|---|---|---|---|
| Quina | 380 | Data 12/03/1997 | 12/03/1998, pela sequência (379 em 08/03/1998, 381 em 15/03/1998) |
| Dupla Sena | 828 | Data 12/01/2009 | 12/01/2010, pela sequência (827 em 09/01/2010, 829 em 15/01/2010) |
| Timemania | 1307 | 8 dezenas | 7 dezenas; as 8 estão em `dezenas` |

## Para que serve, e o que estes dados não dizem

Os arquivos da Mega-Sena, da Quina e da Lotofácil bastam para refazer o estudo [Datas de aniversário e divisão de prêmio](https://mundodasloterias.com.br/estudos/datas-de-aniversario-e-divisao-de-premio/): na Mega-Sena e na Quina, os sorteios com todas as dezenas até 31 tiveram, em média, mais apostas dividindo o prêmio da faixa principal. Na Quina, em 2026-12-28, foram 3,57 apostas ganhadoras por sorteio, contra 0,77 nos outros sorteios da Quina. O estudo aplica o mesmo teste também à crença de repetir 9 dezenas do concurso anterior na Lotofácil, onde não se espera efeito, e ali não encontrou diferença; isso se calcula pelas `dezenas` de concursos consecutivos. Os demais jogos não fazem parte do estudo.

O efeito é sobre dividir o prêmio, nunca sobre ganhar. Cada sorteio é independente e todas as combinações têm a mesma probabilidade. O que muda de uma combinação para outra é quantas outras apostas a escolheram: se a combinação sorteada foi pouco jogada, o prêmio é dividido entre menos ganhadores. Ter uma dezena acima de 31 não garante que a combinação seja pouco jogada. Nada nestes dados ajuda a escolher dezenas que saiam mais.

## Fonte e licença

Os resultados dos sorteios (as colunas de origem Caixa) são publicados pela [Caixa Econômica Federal](https://loterias.caixa.gov.br/), que tem os próprios [termos de uso](https://www.caixa.gov.br/termos-de-uso/Paginas/default.aspx). A licença abaixo não se estende a eles.

As colunas calculadas e a organização destes arquivos são do Mundo das Loterias, sob a licença [Creative Commons Atribuição 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.pt-br): pode copiar, adaptar e usar, inclusive para fins comerciais, desde que dê o crédito ao Mundo das Loterias, inclua o link da licença e indique se fez alterações.

## Como citar

> Mundo das Loterias. *Sorteios das loterias da Caixa*, retrato de 2026-12-28. DOI: https://doi.org/10.5281/zenodo.25696306.

Esse DOI vale para todas as versões e leva à mais recente. Para citar um retrato específico, use o DOI dele, que está na página do Zenodo. Até o retrato de 27/12/2026, o conjunto tinha só a Mega-Sena, a Quina e a Lotofácil.
