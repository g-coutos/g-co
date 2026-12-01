---
id: "4afb96d2-d37e-45cf-9840-0ec994bd029b"
title: "TIL – Types of Window Functions"
description: "How RANK, LAG/LEAD, NTILE, and aggregate functions use OVER() for ranking, paging, and calculations with FRAME and ROWS vs RANGE."
date: "2026-12-01"
tags: [til, sql, window-functions, rank, frame]
published: true
---

## Rank Window Functions
These functions provide rankings of rows within a partition based on a specified criterion. The most common are:

### `ROW_NUMBER`
- Instead of referencing a row by its values, ROW_NUMBER lets you reference a row by its index.
- When using `ROW_NUMBER`, a new column is added to the query result, with the number of each row.
```sql
ROW_NUMBER() OVER (...) AS row_number
```
###  `RANK`
- Assigns rankings to rows, skipping rankings in case of duplicates.
```sql
RANK() OVER (...) AS rank
```
### `DENSE_RANK`
- Assigns rankings to rows without skipping rankings in case of duplicates.
```sql
DENSE_RANK() OVER (...) AS dense_rank
```

## `OVER (ORDER BY)`
- `ORDER BY` in `OVER` orders the rows related to the row used by the window function.
- You can order the window function by one column or more.
- When used with `ROW_NUMBER`, rows are first sorted by `ORDER BY` and then receive their respective number.
- An `ORDER BY` can be used inside the window function and outside it at the same time, as in the following example. In this case, the execution order of the sorting is:
	1. The `ORDER BY` in `OVER()` sorts the rows;
	2. `ROW_NUMBER()` numbers each row;
	3. The `ORDER BY` of the outer query re-sorts the rows.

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
A **fetch window function** (or navigation window function) is an SQL function that **accesses and returns a value from another row within the same partition** without needing to group or reduce the number of rows in the query. Unlike aggregation functions (such as `SUM` or `AVG`), it keeps each original row of the table and attaches alongside it the data fetched from another position defined by the `OVER (...)` clause.

## `LAG`
- The function receives a column and a number `n` and returns the value of the column `n` rows before the current row.
- If `n` is omitted, `n=1`.
```sql
LAG(col, n) OVER (...)
```

## `LEAD`
-  The function receives a column and a number `n` and returns the value of the column `n` rows after the current row.
- If `n` is omitted, `n=1`.
```sql
LEAD(col, n) OVER (...)
```

## `FIRST_VALUE`
- Returns the first value of the table or partition.
```sql
FIRST_VALUE(col)
```

## `LAST_VALUE`
- Returns the last value of the table or partition.
```sql
LAST_VALUE(col)
```

## Paging
- Paging is a technique used in window functions to split the data into (approximately) equal parts.
- Example: APIs use paging to reduce the amount of data sent to services.
## `NTILE`
- In SQL you use `NTILE`, which splits the data into approximately `n` equal pages.
```sql
NTILE(n) OVER (...)
```

## Aggregate Window Functions
These are SQL aggregation functions, such as `SUM()`, `COUNT()`, `AVG()`, `MIN()`, and `MAX()`, used with the `OVER()` clause to calculate metrics over a set of related rows without grouping or reducing the number of rows in the result.

## `FRAME`
- The `FRAME` clause is used in a window function to control the number of rows included in the calculation. A window function produces a numeric result, and the rows specified in `FRAME` determine the result. Here's the syntax:

| Parameters                                         | Description                                                                   |
| -------------------------------------------------- | ----------------------------------------------------------------------------- |
| `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` | Includes the current row and all rows before the current row                 |
| `ROWS BETWEEN N PRECEDING AND CURRENT ROW`         | Includes the current row and a specified number of rows before the current row |
| `ROWS BETWEEN CURRENT ROW AND CURRENT ROW`         | Includes only the current row                                                 |
| `ROWS BETWEEN N PRECEDING AND M FOLLOWING`         | Includes specified rows before and after the current row                     |
| `ROWS BETWEEN CURRENT ROW AND M FOLLOWING`         | Includes the current row and a specified number of rows after the current row |
| `ROWS BETWEEN CURRENT ROW AND UNBOUNDED FOLLOWING` | Includes the current row and all rows after the current row                   |

## `ROWS` vs `RANGE`
`ROWS BETWEEN` defines the window frame by the physical position of rows relative to the current row, while `RANGE BETWEEN` defines the frame logically, based on the values of the `ORDER BY` column.
Key differences

- **How they delimit the window:**
	- `ROWS BETWEEN`: counts an exact number of rows before or after the current row, ignoring repeated values.
	- `RANGE BETWEEN`: considers all rows that fall within a range of values relative to the current row. 

- **Duplicate values in `ORDER BY`:**
    - `ROWS BETWEEN`: treats each row individually, generating accumulations row by row even if the sort value is the same.
    - `RANGE BETWEEN`: groups rows with the same value in the `ORDER BY` column (or within the defined range), applying the same calculation to the group.

## When to use each one
- Use **`ROWS BETWEEN`** for strict running totals by row position or moving averages of a fixed number of preceding/following records.
- Use **`RANGE BETWEEN`** when the business rule depends on equal values or ranges of values (such as dates or numbers within an interval).
