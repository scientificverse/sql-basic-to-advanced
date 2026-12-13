# 20 The OVER Clause

<sub>Level 5 · Window Functions · [Contents](../README.md)</sub>

An aggregate collapses rows. A window function computes the same kind of number but **keeps every row**. That one difference is the whole idea.

**In this chapter you will learn**

- Aggregate versus window: what each does to the row count
- `OVER ()`, `PARTITION BY` and `ORDER BY` inside `OVER`
- Where window functions sit in the logical order, and why you cannot filter on them
- Named windows, and conditional aggregates without `FILTER`

## 1. Keep the rows, add the number

**GROUP BY: 14 rows in, 5 rows out**

```sql
SELECT   category, ROUND(AVG(price), 2) AS avg_price
FROM     products
GROUP BY category
ORDER BY category;
```

<sub><b>Result</b></sub>

```text
+-------------+-----------+
| category    | avg_price |
+-------------+-----------+
| books       |    699.67 |
| electronics |   4832.33 |
| home        |   1149.00 |
| sports      |    932.33 |
| toys        |   1099.00 |
+-------------+-----------+
5 rows in set
```

**The window version: 14 rows in, 14 rows out — each carrying its group's average**

```sql
SELECT name, category, price,
       ROUND(AVG(price) OVER (PARTITION BY category), 2) AS category_avg,
       ROUND(price - AVG(price) OVER (PARTITION BY category), 2) AS vs_category
FROM   products
ORDER  BY category, price DESC;
```

<sub><b>Result</b></sub>

```text
+-----------------------------+-------------+---------+--------------+-------------+
| name                        | category    | price   | category_avg | vs_category |
+-----------------------------+-------------+---------+--------------+-------------+
| Deep Learning               | books       | 1250.00 |       699.67 |      550.33 |
| Clean Code                  | books       |  450.00 |       699.67 |     -249.67 |
| SQL Puzzles                 | books       |  399.00 |       699.67 |     -300.67 |
| Noise Cancelling Headphones | electronics | 7999.00 |      4832.33 |     3166.67 |
| Mechanical Keyboard         | electronics | 4599.00 |      4832.33 |     -233.33 |
| USB-C Hub                   | electronics | 1899.00 |      4832.33 |    -2933.33 |
| Cotton Bedsheet             | home        | 1799.00 |      1149.00 |      650.00 |
| Desk Lamp                   | home        | 1299.00 |      1149.00 |      150.00 |
| Ceramic Mug                 | home        |  349.00 |      1149.00 |     -800.00 |
| Yoga Mat                    | sports      | 1199.00 |       932.33 |      266.67 |
| Resistance Bands            | sports      |  899.00 |       932.33 |      -33.33 |
| Water Bottle                | sports      |  699.00 |       932.33 |     -233.33 |
| Building Blocks             | toys        | 1499.00 |      1099.00 |      400.00 |
| Wooden Puzzle               | toys        |  699.00 |      1099.00 |     -400.00 |
+-----------------------------+-------------+---------+--------------+-------------+
14 rows in set
```

> [!IMPORTANT]
> `AVG(price)` collapses. `AVG(price) OVER (PARTITION BY category)` does not. The window function computes over a **window** of related rows and writes the answer onto every one of them. You never lose a row, so you can compare each row against its own group in the same query.

<p align="center"><img src="../images/20-the-over-clause-1.png" alt="Every book row gets the same books average; every electronics row gets the electronics average. The partition is the win" width="723"></p>

<sub>Every book row gets the same books average; every electronics row gets the electronics average. The partition is the window.</sub>

## 2. The three parts of OVER

**OVER () versus OVER (PARTITION BY ...)**

```sql
SELECT name, category, price,
       ROUND(AVG(price) OVER (), 2)                        AS avg_all,
       ROUND(AVG(price) OVER (PARTITION BY category), 2)   AS avg_cat,
       COUNT(*)         OVER ()                            AS n_all,
       COUNT(*)         OVER (PARTITION BY category)       AS n_cat
FROM   products
ORDER  BY category, price DESC
LIMIT  8;
```

<sub><b>Result</b></sub>

```text
+-----------------------------+-------------+---------+---------+---------+-------+-------+
| name                        | category    | price   | avg_all | avg_cat | n_all | n_cat |
+-----------------------------+-------------+---------+---------+---------+-------+-------+
| Deep Learning               | books       | 1250.00 | 1788.43 |  699.67 |    14 |     3 |
| Clean Code                  | books       |  450.00 | 1788.43 |  699.67 |    14 |     3 |
| SQL Puzzles                 | books       |  399.00 | 1788.43 |  699.67 |    14 |     3 |
| Noise Cancelling Headphones | electronics | 7999.00 | 1788.43 | 4832.33 |    14 |     3 |
| Mechanical Keyboard         | electronics | 4599.00 | 1788.43 | 4832.33 |    14 |     3 |
| USB-C Hub                   | electronics | 1899.00 | 1788.43 | 4832.33 |    14 |     3 |
| Cotton Bedsheet             | home        | 1799.00 | 1788.43 | 1149.00 |    14 |     3 |
| Desk Lamp                   | home        | 1299.00 | 1788.43 | 1149.00 |    14 |     3 |
+-----------------------------+-------------+---------+---------+---------+-------+-------+
8 rows in set
```

### `ORDER BY` inside `OVER` changes the meaning completely

**Without ORDER BY: the whole total. With it: a running total**

```sql
SELECT paid_at,
       ROUND(amount, 2)                                       AS amount,
       ROUND(SUM(amount) OVER (), 2)                          AS grand_total,
       ROUND(SUM(amount) OVER (ORDER BY paid_at, payment_id), 2) AS running_total
FROM   payments
ORDER  BY paid_at, payment_id
LIMIT  8;
```

<sub><b>Result</b></sub>

```text
+---------------------+----------+-------------+---------------+
| paid_at             | amount   | grand_total | running_total |
+---------------------+----------+-------------+---------------+
| 2024-01-08 08:24:00 | 10100.35 |   269406.20 |      10100.35 |
| 2024-01-11 21:54:00 |  3135.50 |   269406.20 |      13235.85 |
| 2024-01-12 21:05:00 |  5256.60 |   269406.20 |      18492.45 |
| 2024-01-22 18:59:00 |  2500.00 |   269406.20 |      20992.45 |
| 2024-01-24 15:23:00 |  1137.15 |   269406.20 |      22129.60 |
| 2024-01-25 08:00:00 |  1299.00 |   269406.20 |      23428.60 |
| 2024-02-06 21:03:00 |  2375.00 |   269406.20 |      25803.60 |
| 2024-02-07 17:15:00 |  5798.00 |   269406.20 |      31601.60 |
+---------------------+----------+-------------+---------------+
8 rows in set
```

> [!IMPORTANT]
> Adding `ORDER BY` inside `OVER` quietly adds a **default frame**: *everything from the start of the partition up to the current row*. That is why `SUM(...) OVER (ORDER BY x)` is a running total rather than a grand total. Chapter 23 makes the frame explicit.

<p align="center"><img src="../images/20-the-over-clause-2.png" alt="At row 3 the default frame covers rows 1–3, so the running sum is 450 + 399 + 1250. Rows 4 and 5 are outside the frame —" width="723"></p>

<sub>At row 3 the default frame covers rows 1–3, so the running sum is 450 + 399 + 1250. Rows 4 and 5 are outside the frame — they have not happened yet.</sub>

## 3. Where window functions run

<p align="center"><img src="../images/20-the-over-clause-3.png" alt="Window functions run after WHERE, GROUP BY and HAVING — and before ORDER BY." width="723"></p>

<sub>Window functions run **after** WHERE, GROUP BY and HAVING — and before ORDER BY.</sub>

Two consequences follow, and both are asked in interviews:

1. **You cannot filter on a window function in `WHERE` or `HAVING`** — they run before it exists. Wrap the query in a CTE and filter outside.
2. **A window function sees only the rows that survived `WHERE`.** `COUNT(*) OVER ()` after a filter counts the filtered rows, not the table.

**Filtering a window function directly**

```sql
SELECT name, price, RANK() OVER (ORDER BY price DESC) AS r
FROM   products
WHERE  RANK() OVER (ORDER BY price DESC) <= 3;
```

<sub><b>Result</b></sub>

```text
ERROR 3593: You cannot use the window function 'rank' in this context.'
```

**The fix: compute in a CTE, filter outside**

```sql
WITH ranked AS (
    SELECT name, category, price,
           RANK() OVER (ORDER BY price DESC) AS r
    FROM   products
)
SELECT name, category, price, r
FROM   ranked
WHERE  r <= 3
ORDER  BY r;
```

<sub><b>Result</b></sub>

```text
+-----------------------------+-------------+---------+---+
| name                        | category    | price   | r |
+-----------------------------+-------------+---------+---+
| Noise Cancelling Headphones | electronics | 7999.00 | 1 |
| Mechanical Keyboard         | electronics | 4599.00 | 2 |
| USB-C Hub                   | electronics | 1899.00 | 3 |
+-----------------------------+-------------+---------+---+
3 rows in set
```

> [!NOTE]
> Memorise that two-step shape — *window in a CTE, filter in the outer query*. Chapter 24's top-N-per-group, deduplication and gaps-and-islands patterns are all built on it.

## 4. Named windows and conditional aggregates

When several columns use the same window, name it once with a `WINDOW` clause. Less typing, and a single place to change.

**One named window, four uses**

```sql
SELECT name, category, price,
       ROUND(AVG(price) OVER w, 2) AS cat_avg,
       MIN(price)       OVER w     AS cat_min,
       MAX(price)       OVER w     AS cat_max,
       COUNT(*)         OVER w     AS cat_n
FROM   products
WINDOW w AS (PARTITION BY category)
ORDER  BY category, price DESC
LIMIT  8;
```

<sub><b>Result</b></sub>

```text
+----------------------------+-------------+---------+---------+---------+---------+-------+
| name                       | category    | price   | cat_avg | cat_min | cat_max | cat_n |
+----------------------------+-------------+---------+---------+---------+---------+-------+
| Deep Learning              | books       | 1250.00 |  699.67 |  399.00 | 1250.00 |     3 |
| Clean Code                 | books       |  450.00 |  699.67 |  399.00 | 1250.00 |     3 |
| SQL Puzzles                | books       |  399.00 |  699.67 |  399.00 | 1250.00 |     3 |
| Noise Cancelling Headphon… | electronics | 7999.00 | 4832.33 | 1899.00 | 7999.00 |     3 |
| Mechanical Keyboard        | electronics | 4599.00 | 4832.33 | 1899.00 | 7999.00 |     3 |
| USB-C Hub                  | electronics | 1899.00 | 4832.33 | 1899.00 | 7999.00 |     3 |
| Cotton Bedsheet            | home        | 1799.00 | 1149.00 |  349.00 | 1799.00 |     3 |
| Desk Lamp                  | home        | 1299.00 | 1149.00 |  349.00 | 1799.00 |     3 |
+----------------------------+-------------+---------+---------+---------+---------+-------+
8 rows in set
```

**A condition on one aggregate — MySQL's way**

```sql
SELECT   category,
         COUNT(*)                                            AS products,
         SUM(price > 1000)                                   AS premium,
         ROUND(AVG(CASE WHEN price > 1000 THEN price END), 2) AS avg_premium
FROM     products
GROUP BY category
ORDER BY category;
```

<sub><b>Result</b></sub>

```text
+-------------+----------+---------+-------------+
| category    | products | premium | avg_premium |
+-------------+----------+---------+-------------+
| books       |        3 |       1 |     1250.00 |
| electronics |        3 |       3 |     4832.33 |
| home        |        3 |       2 |     1549.00 |
| sports      |        3 |       1 |     1199.00 |
| toys        |        2 |       1 |     1499.00 |
+-------------+----------+---------+-------------+
5 rows in set
```

Standard SQL (and PostgreSQL) write that as `COUNT(*) FILTER (WHERE price > 1000)` and `AVG(price) FILTER (WHERE price > 1000)`. MySQL has no `FILTER`, so put the condition inside the aggregate: `SUM(condition)` counts, and a `CASE` with no `ELSE` turns the unwanted rows into NULLs that `AVG` then ignores.

#### ✗ Filtering on a window function in WHERE

**Wrong**

```sql
WHERE ROW_NUMBER() OVER (...) = 1
```

**Right**

```sql
WITH t AS (SELECT ..., ROW_NUMBER()
           OVER (...) AS rn FROM ...)
SELECT * FROM t WHERE rn = 1;
```

Window functions are computed after `WHERE`. There is no way round it — wrap and filter.

#### ✗ Expecting `OVER (ORDER BY x)` to be a grand total

**Wrong**

```sql
SUM(amount) OVER (ORDER BY paid_at)
```

**Right**

```sql
SUM(amount) OVER ()
```

Adding `ORDER BY` adds the default running frame. If you wanted the total of everything, leave `ORDER BY` out of the `OVER`.

#### ✗ Mixing a window with GROUP BY carelessly

**Wrong**

```sql
SELECT category, COUNT(*),
       AVG(price) OVER ()
FROM products
GROUP BY category;
```

**Right**

```sql
SELECT category, COUNT(*) AS n,
       AVG(COUNT(*)) OVER () AS avg_group_size
FROM products
GROUP BY category;
```

After `GROUP BY`, the window sees the **grouped** rows, not the original ones — so `AVG(price)` is not even available. Window functions operate on whatever the previous steps produced.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `EASY` How many rows does each return?

```sql
SELECT AVG(price) FROM products;
SELECT AVG(price) OVER () FROM products;
```

**Q2.** `EASY` What does `COUNT(*) OVER (PARTITION BY customer_id)` give on the `orders` table?

**Q3.** `CODE` Write a query showing every product with its price, its category average, and whether it is above or below that average.

**Q4.** `MEDIUM` Why does `SUM(x) OVER (ORDER BY d)` give different numbers from `SUM(x) OVER ()`?

### Interview Corner: What interviewers ask

**Q: What is a window function?**

**A:** A function computed over a set of rows related to the current row, which returns a value **per row** rather than collapsing the rows. Defined by `OVER (PARTITION BY ... ORDER BY ... frame)`.

**Q: Window function versus GROUP BY?**

**A:** `GROUP BY` reduces many rows to one per group; a window keeps every row and attaches the group-level value to each. Use a window whenever you need both the detail and the aggregate — ranking, running totals, share-of-total, comparisons with a group average.

**Q: Can you use a window function in WHERE?**

**A:** No — windows are evaluated after `WHERE` and `HAVING`. Compute it in a subquery or CTE and filter in the outer query. (`QUALIFY` does this in one step in Snowflake, BigQuery and Teradata.)

**Q: What is the default frame?**

**A:** With `ORDER BY` in the `OVER` clause: `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`. Without `ORDER BY`: the entire partition. The `RANGE` default includes **peers** — all rows tied on the ordering key — which surprises people; `ROWS` is usually what you want.

### Cheat Sheet: Revise this in 60 seconds

- **Shape** — `f(x) OVER (PARTITION BY p ORDER BY o frame)`
- **Keeps rows** — unlike `GROUP BY`
- **`OVER ()`** — one window = all rows
- **`PARTITION BY`** — independent groups
- **`ORDER BY` inside `OVER`** — adds the default running frame
- **Runs** — after WHERE/GROUP BY/HAVING, before ORDER BY
- **Filter a window** — CTE + outer `WHERE` (or `QUALIFY`)
- **Named window** — `WINDOW w AS (...)` then `OVER w`
- **One-aggregate filter** — `SUM(cond)`, `AVG(CASE WHEN cond THEN x END)` — no `FILTER` in MySQL

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

1 and 14. The aggregate collapses; the window function writes the same average onto every row.

<sub><b>Result</b></sub>

```text
+-------------+
| AVG(price)  |
+-------------+
| 1788.428571 |
+-------------+
1 row in set

+--------------------+
| AVG(price) OVER () |
+--------------------+
|        1788.428571 |
|        1788.428571 |
|        1788.428571 |
|        1788.428571 |
|        1788.428571 |
|        1788.428571 |
|        1788.428571 |
|        1788.428571 |
|        1788.428571 |
|        1788.428571 |
|        1788.428571 |
|        1788.428571 |
+--------------------+
... 2 more rows
14 rows in set
```

</details>

<details><summary><b>Q2</b> answer</summary>

On every order row, the number of orders that customer has. The same information a `GROUP BY` would give, but attached to each order so you can filter or compare individual orders against it.

</details>

<details><summary><b>Q3</b> answer</summary>

```sql
SELECT   name, category, price,
         ROUND(AVG(price) OVER (PARTITION BY category), 2) AS cat_avg,
         CASE WHEN price >= AVG(price) OVER (PARTITION BY category)
              THEN 'above' ELSE 'below' END AS position
FROM     products
ORDER BY category, price DESC
LIMIT    8;
```

<sub><b>Result</b></sub>

```text
+-----------------------------+-------------+---------+---------+----------+
| name                        | category    | price   | cat_avg | position |
+-----------------------------+-------------+---------+---------+----------+
| Deep Learning               | books       | 1250.00 |  699.67 | above    |
| Clean Code                  | books       |  450.00 |  699.67 | below    |
| SQL Puzzles                 | books       |  399.00 |  699.67 | below    |
| Noise Cancelling Headphones | electronics | 7999.00 | 4832.33 | above    |
| Mechanical Keyboard         | electronics | 4599.00 | 4832.33 | below    |
| USB-C Hub                   | electronics | 1899.00 | 4832.33 | below    |
| Cotton Bedsheet             | home        | 1799.00 | 1149.00 | above    |
| Desk Lamp                   | home        | 1299.00 | 1149.00 | above    |
+-----------------------------+-------------+---------+---------+----------+
8 rows in set
```

</details>

<details><summary><b>Q4</b> answer</summary>

`ORDER BY` inside `OVER` introduces the default frame `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`, so each row sums only the rows up to and including itself. Without `ORDER BY`, the frame is the whole partition.

</details>

---

[← 19 Views and Materialisation](19-views-and-materialisation.md) · [Contents](../README.md) · [21 Ranking Rows →](21-ranking-rows.md)
