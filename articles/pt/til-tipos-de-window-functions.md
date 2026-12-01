---
id: "4afb96d2-d37e-45cf-9840-0ec994bd029b"
title: "TIL – Tipos de Window Functions"
description: "Como RANK, LAG/LEAD, NTILE e funções agregadas usam OVER() para ranking, paginação e cálculos com FRAME e ROWS vs RANGE."
date: "2026-12-01"
tags: [til, sql, window-functions, rank, frame]
published: true
---

## Rank Window Functions
Essas funções fornecem rankings das linhas em uma partição com base em um critério especificado. As mais comuns são:

### `ROW_NUMBER`
- Em vez de referenciar uma linha pelos seus valores, ROW_NUMBER permite referenciar uma linha pelo seu índice.
- Ao usar `ROW_NUMBER`, uma nova coluna é adicionada ao resultado da query, com o número de cada linha.
```sql
ROW_NUMBER() OVER (...) AS row_number
```
###  `RANK`
- Atribui colocações às linhas, pulando colocações em caso de duplicatas.
```sql
RANK() OVER (...) AS rank
```
### `DENSE_RANK`
- Atribui colocações às linhas sem pular colocações em caso de duplicatas.
```sql
DENSE_RANK() OVER (...) AS dense_rank
```

## `OVER (ORDER BY)`
- `ORDER BY` no `OVER` ordena as linhas relacionadas à linha utilizada pela window function.
- É possível ordenar a window function por uma coluna ou mais.
- Quando utilizado com `ROW_NUMBER`, primeiro as linhas são classificadas pelo `ORDER BY` e depois recebem seu respectivo número.
- Um `ORDER BY` pode ser utilizado dentro da window function e fora dela ao mesmo tempo, como no exemplo a seguir. Nesse caso, a ordem de execução da ordenação é:
	1. O `ORDER BY` em `OVER()` classifica as linhas;
	2. `ROW_NUMBER()` enumera cada linha;
	3. O `ORDER BY` da query exterior reclassifica as linhas.

```sql
SELECT
	Year,
	Event,
	Country,
	ROW_NUMBER() OVER 
		(ORDER BY Year DESC, Event ASC) AS Row_N
FROM Summer_Medals
WHERE
	Medal = 'Gold'
ORDER BY Country ASC, Row_N ASC;
```

## Fetch Window Functions
Uma **fetch window function** (ou função de janela de busca/navegação) é uma função SQL que **acessa e retorna um valor de outra linha dentro da mesma partição** sem precisar agrupar nem reduzir o número de linhas da consulta. Ao contrário de funções de agregação (como `SUM` ou `AVG`), ela mantém cada linha original da tabela e anexa ao lado o dado trazido de outra posição definida pela cláusula `OVER (...)`.

## `LAG`
- A função recebe uma coluna e um número `n` e retorna o valor da coluna `n` linhas antes da linha atual.
- Se `n` for omitido, `n=1`.
```sql
LAG(col, n) OVER (...)
```

## `LEAD`
-  A função recebe uma coluna e um número `n` e retorna o valor da coluna `n` linhas depois da linha atual.
- Se `n` for omitido, `n=1`.
```sql
LEAD(col, n) OVER (...)
```

## `FIRST_VALUE`
- Retorna o primeiro valor da tabela ou partição.
```sql
FIRST_VALUE(col)
```

## `LAST_VALUE`
- Retorna o último valor da tabela ou partição.
```sql
LAST_VALUE(col)
```

## Paging
- Paginação é uma técnica utilizada em window functions para dividir os dados em (aproximadamente) partes iguais.
- Exemplo: APIs utilizam a paginação para reduzir a quantidade de dados enviados aos serviços.
## `NTILE`
- Em SQL utiliza-se o `NTILE`, que divide os dados em aproximadamente `n` páginas iguais.
```sql
NTILE(n) OVER (...)
```

## Aggregate Window Functions
São funções de agregação do SQL, como `SUM()`, `COUNT()`, `AVG()`, `MIN()` e `MAX()`, usadas com a cláusula `OVER()` para calcular métricas sobre um conjunto de linhas relacionadas sem agrupar ou reduzir o número de linhas do resultado.

## `FRAME`
- A cláusula `FRAME`  é utilizada em uma window function para controlar o número de linhas inclusas no cálculo. Uma window function produz um resultado numérico e as linhas especificadas em `FRAME` determinam o resultado. A seguir, a sintaxe:

| Parametros                                         | Descrição                                                                     |
| -------------------------------------------------- | ----------------------------------------------------------------------------- |
| `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` | Inclui a linha atual e todas as linhas antes da linha atual                   |
| `ROWS BETWEEN N PRECEDING AND CURRENT ROW`         | Inclui a linha atual e um número especificado de linhas antes da linha atual  |
| `ROWS BETWEEN CURRENT ROW AND CURRENT ROW`         | Inclui apenas a linha atual                                                   |
| `ROWS BETWEEN N PRECEDING AND M FOLLOWING`         | Inclui linhas especificadas antes e depois da linha atual                     |
| `ROWS BETWEEN CURRENT ROW AND M FOLLOWING`         | Inclui a linha atual e um número especificado de linhas depois da linha atual |
| `ROWS BETWEEN CURRENT ROW AND UNBOUNDED FOLLOWING` | Inclui a linha atual e todas as linhas depois da linha atual                  |

## `ROWS` vs `RANGE`
`ROWS BETWEEN` define o quadro da janela pela posição física das linhas em relação à linha atual, enquanto `RANGE BETWEEN` define o quadro de forma lógica, com base nos valores da coluna do `ORDER BY`.
Principais diferenças

- **Como delimitam a janela:**
	- `ROWS BETWEEN`: conta um número exato de linhas anteriores ou posteriores à linha atual, ignorando valores repetidos.
	- `RANGE BETWEEN`: considera todas as linhas que atendem a um intervalo de valores em relação à linha atual. 

- **Valores duplicados no `ORDER BY`:**
    - `ROWS BETWEEN`: trata cada linha individualmente, gerando acumulados linha a linha mesmo que o valor de ordenação seja igual.
    - `RANGE BETWEEN`: agrupa linhas com o mesmo valor na coluna do `ORDER BY` (ou dentro do intervalo definido), aplicando o mesmo cálculo para o grupo.

## Quando usar cada um
- Usar **`ROWS BETWEEN`** para totais acumulados estritos por posição de linha ou médias móveis de um número fixo de registros anteriores/posteriores.
- Usar **`RANGE BETWEEN`** quando a regra de negócio depender de valores iguais ou de faixas de valores (como datas ou números dentro de um intervalo).
