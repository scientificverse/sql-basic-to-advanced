# 1 SELECT in Depth

<sub>Level 1 · Reading One Table · [Contents](../README.md)</sub>

`SELECT` is not just a list of columns. It is an expression language that runs once per row, and knowing what belongs in it saves you from doing work in Python that the database would have done for free.

**In this chapter you will learn**

- Selecting columns, expressions, literals and function calls
- `DISTINCT`, and the difference between `DISTINCT a, b` and `DISTINCT a`
- String concatenation and simple formatting
- When to compute in SQL and when to compute in your application

## 1. Everything in SELECT runs once per row

The `SELECT` list is evaluated for every surviving row. Columns, arithmetic, function calls and plain constants can all sit side by side.

```sql
SELECT product_id,
       name,
       price,
       'INR'                AS currency,        -- a constant, same on every row
       price * 0.18         AS tax,             -- arithmetic on this row's price
       UPPER(category)      AS category_code,   -- a function call
       LENGTH(name)         AS name_length
FROM   products
ORDER  BY product_id
LIMIT  5;
```

<sub><b>Result</b></sub>

```text
+------------+--------------+---------+----------+-----------+---------------+-------------+
| product_id | name         | price   | currency | tax       | category_code | name_length |
+------------+--------------+---------+----------+-----------+---------------+-------------+
|          1 | Clean Code   |  450.00 | INR      |   81.0000 | BOOKS         |          10 |
|          2 | SQL Puzzles  |  399.00 | INR      |   71.8200 | BOOKS         |          11 |
|          3 | Deep Learni… | 1250.00 | INR      |  225.0000 | BOOKS         |          13 |
|          4 | Noise Cance… | 7999.00 | INR      | 1439.8200 | ELECTRONICS   |          27 |
|          5 | Mechanical … | 4599.00 | INR      |  827.8200 | ELECTRONICS   |          19 |
+------------+--------------+---------+----------+-----------+---------------+-------------+
5 rows in set
```

| Code | What MySQL does |
|---|---|
| `SELECT product_id,` | an ordinary column: copy this row's value. |
| `'INR' AS currency,` | a literal. The engine does not read a column at all — every row gets the same text. |
| `price * 0.18 AS tax,` | an expression using *this* row's `price`. Row 1 and row 2 get different answers. |
| `UPPER(category) AS category_code,` | a **scalar function**: one input value per row, one output value per row. |
| `LENGTH(name) AS name_length` | another scalar function. Chapter 6 has the full set. |
| `FROM   products` | where the rows come from. |
| `ORDER  BY product_id LIMIT 5;` | sort, then keep five. |

> [!IMPORTANT]
> A **scalar** function (`UPPER`, `ROUND`, `LENGTH`) turns one value into one value, row by row. An **aggregate** function (`COUNT`, `SUM`, `AVG`) turns *many rows* into one value. Mixing them up is the single most common error in Level 2 — keep the two words apart from today.

## 2. Putting values together: concatenation

**CONCAT glues text (and numbers) together**

```sql
SELECT CONCAT(name, ' (', category, ')')        AS label,
       CONCAT('Product #', product_id)          AS reference,
       CONCAT(LEFT(name, 1), '. ', category)    AS short_form
FROM   products
ORDER  BY product_id
LIMIT  3;
```

<sub><b>Result</b></sub>

```text
+-----------------------+------------+------------+
| label                 | reference  | short_form |
+-----------------------+------------+------------+
| Clean Code (books)    | Product #1 | C. books   |
| SQL Puzzles (books)   | Product #2 | S. books   |
| Deep Learning (books) | Product #3 | D. books   |
+-----------------------+------------+------------+
3 rows in set
```

`CONCAT` takes any number of arguments and converts numbers to text for you. `CONCAT_WS` — *with separator* — puts the same separator between every piece.

```sql
SELECT CONCAT_WS(' | ', name, category, price) AS row_as_text
FROM   products
ORDER  BY product_id
LIMIT  3;
```

<sub><b>Result</b></sub>

```text
+---------------------------------+
| row_as_text                     |
+---------------------------------+
| Clean Code | books | 450.00     |
| SQL Puzzles | books | 399.00    |
| Deep Learning | books | 1250.00 |
+---------------------------------+
3 rows in set
```

> [!WARNING]
> **In MySQL, `||` is not concatenation.** By default it is an old synonym for `OR`, so `'Hello' || 'World'` returns **0** (with warnings) instead of `HelloWorld`. Standard SQL, PostgreSQL, SQLite and Oracle all use `||` to join text — which is why code copied from them goes silently wrong in MySQL. In MySQL, always use `CONCAT`.

**The trap, with the warnings MySQL prints**

```sql
SELECT CONCAT('Hello', 'World') AS concat_works,
       'Hello' || 'World'       AS pipes_do_not;
```

<sub><b>Result</b></sub>

```text
+--------------+--------------+
| concat_works | pipes_do_not |
+--------------+--------------+
| HelloWorld   |            0 |
+--------------+--------------+
1 row in set
Warning (Code 1287): '|| as a synonym for OR' is deprecated and will be removed in a future release. Please use OR instead
Warning (Code 1292): Truncated incorrect DOUBLE value: 'Hello'
Warning (Code 1292): Truncated incorrect DOUBLE value: 'World'
```

| Task | MySQL | PostgreSQL | SQLite |
|---|---|---|---|
| Join two strings | `CONCAT(a, b)` | `a \|\| b` | `a \|\| b` |
| Join with separator | `CONCAT_WS('-', a, b)` | `CONCAT_WS('-', a, b)` | `a \|\| '-' \|\| b` |
| One piece is NULL | `CONCAT` → NULL; `CONCAT_WS` skips it | `\|\|` → NULL; `CONCAT` skips it | `whole result is NULL` |

> [!WARNING]
> `CONCAT('Hello ', NULL)` is **NULL**, not `'Hello '`. One missing middle name blanks the whole label. Wrap anything nullable — `CONCAT('Hello ', COALESCE(middle_name, ''))` — or use `CONCAT_WS`, which simply skips NULL arguments.

**Customer 9 has no city — watch the third column**

```sql
SELECT name,
       city,
       CONCAT(name, ', ', city)                      AS broken_when_city_is_null,
       CONCAT(name, ', ', COALESCE(city, 'unknown')) AS safe,
       CONCAT_WS(', ', name, city)                   AS ws_skips_null
FROM   customers
WHERE  customer_id IN (1, 9)
ORDER  BY customer_id;
```

<sub><b>Result</b></sub>

```text
+-------------+---------+---------------------+---------------------+----------------------+
| name        | city    | broken_when_city_is_null | safe                | ws_skips_null        |
+-------------+---------+---------------------+---------------------+----------------------+
| Anushka Rao | Chennai | Anushka Rao, Chenn… | Anushka Rao, Chenn… | Anushka Rao, Chennai |
| Ivan Petrov | NULL    | NULL                | Ivan Petrov, unkno… | Ivan Petrov          |
+-------------+---------+---------------------+---------------------+----------------------+
2 rows in set
```

## 3. DISTINCT: one row per different value

`DISTINCT` removes duplicate **result rows** — after the `SELECT` list is computed, which is why it always applies to *all* the selected columns together.

**Without DISTINCT: 14 rows, with repeats**

```sql
SELECT category FROM products ORDER BY category;
```

<sub><b>Result</b></sub>

```text
+-------------+
| category    |
+-------------+
| books       |
| books       |
| books       |
| electronics |
| electronics |
| electronics |
| home        |
| home        |
| home        |
| sports      |
| sports      |
| sports      |
| toys        |
| toys        |
+-------------+
14 rows in set
```

**With DISTINCT: one row per category**

```sql
SELECT DISTINCT category FROM products ORDER BY category;
```

<sub><b>Result</b></sub>

```text
+-------------+
| category    |
+-------------+
| books       |
| electronics |
| home        |
| sports      |
| toys        |
+-------------+
5 rows in set
```

**What DISTINCT does**

<p align="center"><img src="../images/01-select-in-depth-1.png" alt="Left: the raw column, with repeats. Right: what survives. The engine must sort or hash the values to find the duplicates" width="723"></p>

<sub>Left: the raw column, with repeats. Right: what survives. The engine must sort or hash the values to find the duplicates, so DISTINCT is never free.</sub>

### `DISTINCT a, b` is not `DISTINCT a` plus `b`

**Distinct *pairs***

```sql
SELECT DISTINCT category, supplier_id
FROM   products
ORDER  BY category, supplier_id;
```

<sub><b>Result</b></sub>

```text
+-------------+-------------+
| category    | supplier_id |
+-------------+-------------+
| books       |           1 |
| books       |           2 |
| electronics |           3 |
| electronics |           4 |
| home        |           5 |
| home        |           6 |
| sports      |        NULL |
| sports      |           8 |
| toys        |           7 |
+-------------+-------------+
9 rows in set
```

That returned more rows than there are categories, because the pair `(books, 1)` is different from `(books, 2)`. `DISTINCT` always applies to the whole output row — there is no way to make it apply to just one of several columns. When you want "one row per category, plus some other column", you want `GROUP BY` (chapter 9) or a window function (chapter 24).

**COUNT and DISTINCT together**

```sql
SELECT COUNT(*)                   AS all_rows,
       COUNT(category)            AS non_null_categories,
       COUNT(DISTINCT category)   AS different_categories,
       COUNT(DISTINCT supplier_id) AS different_suppliers
FROM   products;
```

<sub><b>Result</b></sub>

```text
+----------+---------------------+----------------------+---------------------+
| all_rows | non_null_categories | different_categories | different_suppliers |
+----------+---------------------+----------------------+---------------------+
|       14 |                  14 |                    5 |                   8 |
+----------+---------------------+----------------------+---------------------+
1 row in set
```

> [!NOTE]
> `COUNT(DISTINCT supplier_id)` is 8 even though two products have no supplier — like every aggregate, it ignores NULL. If "no supplier" should count as its own group, say so: `COUNT(DISTINCT COALESCE(supplier_id, -1))`.

## 4. Should this be computed in SQL or in Python?

| Do it in SQL | Do it in your application |
|---|---|
| Filtering, grouping, joining, sorting, ranking — anything that **reduces** the number of rows. | Anything that needs a library the database does not have (a model, an API call, a chart). |
| Simple formatting that every consumer needs (rounding, date truncation, category labels). | Presentation that differs per user interface (locale, currency symbols, colours). |
| Window calculations: running totals, ranks, period-over-period. | Iterative or recursive business logic that genuinely needs a loop. |

> [!IMPORTANT]
> The guiding rule is **move the computation to the data, not the data to the computation**. A `WHERE` clause that drops 99% of rows before they cross the network is worth more than any optimisation you can write afterwards.

#### ✗ `SELECT DISTINCT` used to paper over a bad join

**Wrong**

```sql
SELECT DISTINCT c.name
FROM   customers c
JOIN   orders o ON ...
JOIN   order_items i ON ...;
```

**Right**

```sql
SELECT c.name
FROM   customers c
WHERE  EXISTS (
  SELECT 1 FROM orders o
  WHERE o.customer_id = c.customer_id);
```

If you added `DISTINCT` because the row count looked too big, you have hidden a fan-out, not fixed it (chapter 15). `DISTINCT` also forces a sort over the whole inflated result.

#### ✗ Concatenating a nullable column

**Wrong**

```sql
SELECT CONCAT(name, ', ', city)
FROM customers;
```

**Right**

```sql
SELECT CONCAT(name, ', ',
       COALESCE(city, ''))
FROM customers;
```

One NULL turns the whole `CONCAT` NULL. Customer 9's label would simply vanish.

#### ✗ Integer division by accident

**Wrong**

```sql
SELECT 7 DIV 2 AS half;  -- 3
```

**Right**

```sql
SELECT 7 / 2 AS half;    -- 3.5000
```

In MySQL `/` always keeps the decimals and `DIV` is integer division. In PostgreSQL, SQL Server and SQLite, `7 / 2` is **3** — so SQL that is correct in MySQL can go wrong when moved. Chapter 8 covers this properly.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `EASY` How many rows does this return?

```sql
SELECT DISTINCT country FROM customers;
```

**Q2.** `TRICKY` What is the difference between these two?

```sql
SELECT COUNT(DISTINCT city) FROM customers;
SELECT COUNT(*) FROM (SELECT DISTINCT city FROM customers) AS t;
```

**Q3.** `CODE` Write a query giving each customer a display label like `Anushka Rao <anushka@example.com>`, falling back to `Anushka Rao <no email>` when the email is missing.

**Q4.** `MEDIUM` Why might `SELECT DISTINCT` be slow on a 50-million-row table while `SELECT` is fast?

### Interview Corner: What interviewers ask

**Q: What is the difference between a scalar function and an aggregate function?**

**A:** A scalar function maps one row to one value (`UPPER`, `ROUND`, `SUBSTR`). An aggregate maps a group of rows to one value (`SUM`, `COUNT`, `AVG`). A window function is a third kind: it maps a group of rows to one value *per row*, keeping all the rows.

**Q: Does `DISTINCT` work on one column of a multi-column SELECT?**

**A:** No. `DISTINCT` always de-duplicates the whole output row. `SELECT DISTINCT ON (col)` exists in PostgreSQL only; everywhere else use `ROW_NUMBER() OVER (PARTITION BY col ...)` and keep row 1, which is chapter 24's dedup pattern.

**Q: `COUNT(*)` vs `COUNT(1)` vs `COUNT(col)` — which is fastest?**

**A:** `COUNT(*)` and `COUNT(1)` are identical in every modern engine — the planner rewrites them to the same thing, and `COUNT(1)` is not faster despite the folklore. `COUNT(col)` is different in meaning: it skips NULLs and may need to read that column.

### Cheat Sheet: Revise this in 60 seconds

- **SELECT list** — columns, literals, arithmetic, scalar functions — once per row
- **Alias** — `expr AS name`
- **Concatenate** — `CONCAT(a, b)`, `CONCAT_WS(sep, a, b)` — never `||` in MySQL
- **NULL in `CONCAT`** — poisons the whole string — `COALESCE`, or `CONCAT_WS` skips it
- **`DISTINCT`** — de-duplicates the **whole** output row; costs a sort or hash
- **`COUNT(DISTINCT x)`** — ignores NULL
- **Scalar vs aggregate** — one row → one value  vs  many rows → one value
- **Rule of thumb** — reduce rows in SQL; format for humans in the app

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

The number of *different* countries, counting NULL as one value if any country were NULL (`country` is NOT NULL here, so that cannot happen). Note that `DISTINCT` does count one NULL as a value, unlike `COUNT(col)` which ignores it.

<sub><b>Result</b></sub>

```text
+-----------+
| country   |
+-----------+
| India     |
| UK        |
| Singapore |
| Italy     |
| UAE       |
| Japan     |
| Russia    |
| Portugal  |
| Germany   |
| Brazil    |
| Egypt     |
| Kenya     |
+-----------+
... 2 more rows
14 rows in set
```

</details>

<details><summary><b>Q2</b> answer</summary>

One. `COUNT(DISTINCT city)` ignores NULL; the subquery version keeps NULL as one distinct row and then counts it. A real source of off-by-one disagreements between two analysts' numbers.

<sub><b>Result</b></sub>

```text
+----------------------+
| COUNT(DISTINCT city) |
+----------------------+
|                   17 |
+----------------------+
1 row in set

+----------+
| COUNT(*) |
+----------+
|       18 |
+----------+
1 row in set
```

</details>

<details><summary><b>Q3</b> answer</summary>

```sql
SELECT customer_id,
       CONCAT(name, ' <', COALESCE(email, 'no email'), '>') AS label
FROM   customers
WHERE  customer_id IN (1, 4, 14)
ORDER  BY customer_id;
```

<sub><b>Result</b></sub>

```text
+-------------+-----------------------------------+
| customer_id | label                             |
+-------------+-----------------------------------+
|           1 | Anushka Rao <anushka@example.com> |
|           4 | Divya Menon <no email>            |
|          14 | Nadia Haddad <no email>           |
+-------------+-----------------------------------+
3 rows in set
```

</details>

<details><summary><b>Q4</b> answer</summary>

`SELECT` streams rows out as it finds them. `DISTINCT` must remember every value seen so far — a hash table or a sort — so it uses memory proportional to the number of distinct values and cannot return the first row until it has read everything.

</details>

---

[← 0.6 How the Database Runs Your Query](00.6-how-the-database-runs-your-query.md) · [Contents](../README.md) · [2 WHERE: Choosing Rows →](02-where-choosing-rows.md)
