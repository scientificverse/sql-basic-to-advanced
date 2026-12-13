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
┌────────────┬──────────────────┬───────┬──────────┬─────────┬───────────────┬─────────────┐
│ product_id │ name             │ price │ currency │ tax     │ category_code │ name_length │
├────────────┼──────────────────┼───────┼──────────┼─────────┼───────────────┼─────────────┤
│          1 │ Clean Code       │   450 │ INR      │      81 │ BOOKS         │          10 │
│          2 │ SQL Puzzles      │   399 │ INR      │   71.82 │ BOOKS         │          11 │
│          3 │ Deep Learning    │  1250 │ INR      │     225 │ BOOKS         │          13 │
│          4 │ Noise Cancellin… │  7999 │ INR      │ 1439.82 │ ELECTRONICS   │          27 │
│          5 │ Mechanical Keyb… │  4599 │ INR      │  827.82 │ ELECTRONICS   │          19 │
└────────────┴──────────────────┴───────┴──────────┴─────────┴───────────────┴─────────────┘
(5 rows)
```

| Code | What the database does |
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

**|| glues text together**

```sql
SELECT name || ' (' || category || ')'                 AS label,
       'Order #' || order_id                           AS reference,
       SUBSTR(name, 1, 1) || '. ' || category          AS short_form
FROM   products
JOIN   orders ON 1 = 1          -- ignore this line for now; chapter 13 explains it
LIMIT  3;
```

<sub><b>Result</b></sub>

```text
┌────────────────────┬─────────────┬────────────┐
│ label              │ reference   │ short_form │
├────────────────────┼─────────────┼────────────┤
│ Clean Code (books) │ Order #1000 │ C. books   │
│ Clean Code (books) │ Order #1001 │ C. books   │
│ Clean Code (books) │ Order #1002 │ C. books   │
└────────────────────┴─────────────┴────────────┘
(3 rows)
```

| Task | SQLite | PostgreSQL | MySQL |
|---|---|---|---|
| Join two strings | `a \|\| b` | `a \|\| b` | `CONCAT(a, b)` |
| Join with separator | `a \|\| '-' \|\| b` | `CONCAT_WS('-', a, b)` | `CONCAT_WS('-', a, b)` |
| NULL in the middle | `whole result is NULL` | `whole result is NULL` | `CONCAT` skips NULL |

> [!WARNING]
> `'Hello ' || NULL` is **NULL**, not `'Hello '`. One missing middle name blanks the whole label. Wrap anything nullable: `'Hello ' || COALESCE(middle_name, '')`.

**Customer 9 has no city — watch the third column**

```sql
SELECT name,
       city,
       name || ', ' || city                     AS broken_when_city_is_null,
       name || ', ' || COALESCE(city, 'unknown') AS safe
FROM   customers
WHERE  customer_id IN (1, 9)
ORDER  BY customer_id;
```

<sub><b>Result</b></sub>

```text
┌─────────────┬─────────┬──────────────────────────┬──────────────────────┐
│ name        │ city    │ broken_when_city_is_null │ safe                 │
├─────────────┼─────────┼──────────────────────────┼──────────────────────┤
│ Anushka Rao │ Chennai │ Anushka Rao, Chennai     │ Anushka Rao, Chennai │
│ Ivan Petrov │ NULL    │ NULL                     │ Ivan Petrov, unknown │
└─────────────┴─────────┴──────────────────────────┴──────────────────────┘
(2 rows)
```

## 3. DISTINCT: one row per different value

`DISTINCT` removes duplicate **result rows** — after the `SELECT` list is computed, which is why it always applies to *all* the selected columns together.

**Without DISTINCT: 14 rows, with repeats**

```sql
SELECT category FROM products ORDER BY category;
```

<sub><b>Result</b></sub>

```text
┌─────────────┐
│ category    │
├─────────────┤
│ books       │
│ books       │
│ books       │
│ electronics │
│ electronics │
│ electronics │
│ home        │
│ home        │
│ home        │
│ sports      │
│ sports      │
│ sports      │
│ toys        │
│ toys        │
└─────────────┘
(14 rows)
```

**With DISTINCT: one row per category**

```sql
SELECT DISTINCT category FROM products ORDER BY category;
```

<sub><b>Result</b></sub>

```text
┌─────────────┐
│ category    │
├─────────────┤
│ books       │
│ electronics │
│ home        │
│ sports      │
│ toys        │
└─────────────┘
(5 rows)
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
┌─────────────┬─────────────┐
│ category    │ supplier_id │
├─────────────┼─────────────┤
│ books       │           1 │
│ books       │           2 │
│ electronics │           3 │
│ electronics │           4 │
│ home        │           5 │
│ home        │           6 │
│ sports      │        NULL │
│ sports      │           8 │
│ toys        │           7 │
└─────────────┴─────────────┘
(9 rows)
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
┌──────────┬─────────────────────┬──────────────────────┬─────────────────────┐
│ all_rows │ non_null_categories │ different_categories │ different_suppliers │
├──────────┼─────────────────────┼──────────────────────┼─────────────────────┤
│       14 │                  14 │                    5 │                   8 │
└──────────┴─────────────────────┴──────────────────────┴─────────────────────┘
(1 row)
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
SELECT name || ', ' || city
FROM customers;
```

**Right**

```sql
SELECT name || ', ' || COALESCE(city, '')
FROM customers;
```

One NULL turns the whole expression NULL. Customer 9's label would simply vanish.

#### ✗ Integer division by accident

**Wrong**

```sql
SELECT price / 2 AS half
FROM products;
```

**Right**

```sql
SELECT price / 2.0 AS half
FROM products;
```

If `price` were an integer, `7 / 2` is `3` in SQL — it does not round, it truncates. Chapter 8 covers this properly; the habit is to write one side as a decimal.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `EASY` How many rows does this return?

```sql
SELECT DISTINCT country FROM customers;
```

**Q2.** `TRICKY` What is the difference between these two?

```sql
SELECT COUNT(DISTINCT city) FROM customers;
SELECT COUNT(*) FROM (SELECT DISTINCT city FROM customers);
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
- **Concatenate** — `a || b`; MySQL `CONCAT(a,b)`
- **NULL in `||`** — poisons the whole string — wrap in `COALESCE`
- **`DISTINCT`** — de-duplicates the **whole** output row; costs a sort or hash
- **`COUNT(DISTINCT x)`** — ignores NULL
- **Scalar vs aggregate** — one row → one value  vs  many rows → one value
- **Rule of thumb** — reduce rows in SQL; format for humans in the app

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

The number of *different* countries, counting NULL as one value if any country were NULL (`country` is NOT NULL here, so that cannot happen). Note that `DISTINCT` does count one NULL as a value, unlike `COUNT(col)` which ignores it.

<sub><b>Result</b></sub>

```text
┌───────────┐
│ country   │
├───────────┤
│ India     │
│ UK        │
│ Singapore │
│ Italy     │
│ UAE       │
│ Japan     │
│ Russia    │
│ Portugal  │
│ Germany   │
│ Brazil    │
│ Egypt     │
│ Kenya     │
└───────────┘
... 2 more rows
(14 rows)
```

</details>

<details><summary><b>Q2</b> answer</summary>

One. `COUNT(DISTINCT city)` ignores NULL; the subquery version keeps NULL as one distinct row and then counts it. A real source of off-by-one disagreements between two analysts' numbers.

<sub><b>Result</b></sub>

```text
┌──────────────────────┐
│ COUNT(DISTINCT city) │
├──────────────────────┤
│                   17 │
└──────────────────────┘
(1 row)

┌──────────┐
│ COUNT(*) │
├──────────┤
│       18 │
└──────────┘
(1 row)
```

</details>

<details><summary><b>Q3</b> answer</summary>

```sql
SELECT customer_id,
       name || ' <' || COALESCE(email, 'no email') || '>' AS label
FROM   customers
WHERE  customer_id IN (1, 4, 14)
ORDER  BY customer_id;
```

<sub><b>Result</b></sub>

```text
┌─────────────┬───────────────────────────────────┐
│ customer_id │ label                             │
├─────────────┼───────────────────────────────────┤
│           1 │ Anushka Rao <anushka@example.com> │
│           4 │ Divya Menon <no email>            │
│          14 │ Nadia Haddad <no email>           │
└─────────────┴───────────────────────────────────┘
(3 rows)
```

</details>

<details><summary><b>Q4</b> answer</summary>

`SELECT` streams rows out as it finds them. `DISTINCT` must remember every value seen so far — a hash table or a sort — so it uses memory proportional to the number of distinct values and cannot return the first row until it has read everything.

</details>

---

[← 0.6 How the Database Runs Your Query](00.6-how-the-database-runs-your-query.md) · [Contents](../README.md) · [2 WHERE: Choosing Rows →](02-where-choosing-rows.md)
