# 17 Common Table Expressions

<sub>Level 4 · Subqueries, CTEs and Views · [Contents](../README.md)</sub>

A CTE is a subquery with a name, written *before* the query that uses it. Same power as a derived table, enormously better to read — and the foundation of every complicated query in the rest of this book.

**In this chapter you will learn**

- `WITH name AS (...)` and why it reads better than a nested subquery
- Chaining several CTEs so each step can be tested on its own
- Referring to a CTE more than once
- What a CTE costs: materialisation, inlining, and the optimisation fence

## 1. The same query, two ways

**With a derived table — you read it inside-out**

```sql
SELECT   t.customer_id, t.orders, t.last_order
FROM    (SELECT   customer_id, COUNT(*) AS orders, MAX(order_date) AS last_order
         FROM     orders WHERE status = 'completed'
         GROUP BY customer_id) AS t
WHERE    t.orders >= 3
ORDER BY t.orders DESC
LIMIT    5;
```

<sub><b>Result</b></sub>

```text
+-------------+--------+------------+
| customer_id | orders | last_order |
+-------------+--------+------------+
|           7 |      6 | 2024-05-21 |
|           5 |      5 | 2024-06-13 |
|          17 |      5 | 2024-06-24 |
|           4 |      3 | 2024-06-28 |
|           6 |      3 | 2024-06-28 |
+-------------+--------+------------+
5 rows in set
```

**With a CTE — you read it top to bottom**

```sql
WITH completed_per_customer AS (
    SELECT   customer_id,
             COUNT(*)        AS orders,
             MAX(order_date) AS last_order
    FROM     orders
    WHERE    status = 'completed'
    GROUP BY customer_id
)
SELECT   customer_id, orders, last_order
FROM     completed_per_customer
WHERE    orders >= 3
ORDER BY orders DESC
LIMIT    5;
```

<sub><b>Result</b></sub>

```text
+-------------+--------+------------+
| customer_id | orders | last_order |
+-------------+--------+------------+
|           7 |      6 | 2024-05-21 |
|           5 |      5 | 2024-06-13 |
|          17 |      5 | 2024-06-24 |
|           4 |      3 | 2024-06-28 |
|           6 |      3 | 2024-06-28 |
+-------------+--------+------------+
5 rows in set
```

> [!IMPORTANT]
> Identical results, identical plans in most engines. The difference is entirely for humans: the CTE has a **name that says what it is**, and the steps appear in the order you think about them. On a query with four nested levels, that difference is the whole ballgame.

## 2. Chaining CTEs

Each CTE can use the ones defined before it. That turns a frightening query into a short pipeline you can read — and test — one line at a time.

**Three named steps and a final query**

```sql
WITH line_totals AS (             -- step 1: value of each order line
    SELECT order_id,
           product_id,
           quantity * unit_price * (1 - discount) AS line_value
    FROM   order_items
),
order_totals AS (                 -- step 2: value of each order
    SELECT   order_id, ROUND(SUM(line_value), 2) AS order_value
    FROM     line_totals
    GROUP BY order_id
),
customer_totals AS (              -- step 3: value per customer
    SELECT   o.customer_id,
             COUNT(*)                        AS orders,
             ROUND(SUM(t.order_value), 2)    AS revenue
    FROM     order_totals AS t
    JOIN     orders AS o ON o.order_id = t.order_id
    WHERE    o.status = 'completed'
    GROUP BY o.customer_id
)
SELECT   c.name, c.city, ct.orders, ct.revenue
FROM     customer_totals AS ct
JOIN     customers AS c ON c.customer_id = ct.customer_id
ORDER BY ct.revenue DESC
LIMIT    6;
```

<sub><b>Result</b></sub>

```text
+---------------+-----------+--------+----------+
| name          | city      | orders | revenue  |
+---------------+-----------+--------+----------+
| Gopal Iyer    | Chennai   |      6 | 42361.70 |
| Quentin Blake | Paris     |      5 | 26355.35 |
| Divya Menon   | Kochi     |      3 | 25660.50 |
| Anushka Rao   | Chennai   |      1 | 25533.60 |
| Elena Rossi   | Milan     |      5 | 22817.15 |
| Chen Wei      | Singapore |      2 | 21631.80 |
+---------------+-----------+--------+----------+
6 rows in set
```

> [!TIP]
> While writing a chained CTE, replace the final `SELECT` with `SELECT * FROM step_2` to see what that step actually produced. Debugging a 60-line CTE query is five seconds of work; debugging a 60-line nested subquery is an afternoon.

### Using a CTE more than once

A derived table must be repeated if you need it twice. A CTE is written once and referenced as often as you like — including joined to itself.

**A CTE joined to itself: month-over-month change**

```sql
WITH monthly AS (
    SELECT   DATE_FORMAT(o.order_date, '%Y-%m')                          AS month,
             ROUND(SUM(i.quantity * i.unit_price * (1 - i.discount)), 2) AS revenue
    FROM     orders AS o
    JOIN     order_items AS i ON i.order_id = o.order_id
    WHERE    o.status = 'completed'
    GROUP BY month
)
SELECT   this.month,
         this.revenue,
         prev.revenue                                  AS prev_month,
         ROUND(this.revenue - prev.revenue, 2)         AS diff,
         ROUND(100.0 * (this.revenue - prev.revenue) / prev.revenue, 1) AS pct
FROM     monthly AS this
LEFT JOIN monthly AS prev
       ON prev.month = DATE_FORMAT(STR_TO_DATE(CONCAT(this.month, '-01'), '%Y-%m-%d')
                                   - INTERVAL 1 MONTH, '%Y-%m')
ORDER BY this.month;
```

<sub><b>Result</b></sub>

```text
+---------+----------+------------+-----------+-------+
| month   | revenue  | prev_month | diff      | pct   |
+---------+----------+------------+-----------+-------+
| 2024-01 | 33791.10 |       NULL |      NULL |  NULL |
| 2024-02 | 60809.70 |   33791.10 |  27018.60 |  80.0 |
| 2024-03 | 47267.90 |   60809.70 | -13541.80 | -22.3 |
| 2024-04 | 72898.05 |   47267.90 |  25630.15 |  54.2 |
| 2024-05 | 37211.65 |   72898.05 | -35686.40 | -49.0 |
| 2024-06 | 35051.00 |   37211.65 |  -2160.65 |  -5.8 |
+---------+----------+------------+-----------+-------+
6 rows in set
```

> [!NOTE]
> Chapter 22 does this in one line with `LAG()`. Both are worth knowing — the self-join version is what you write when the engine has no window functions, and it makes very clear what `LAG` is actually doing.

## 3. What a CTE costs

| Engine | Default behaviour | How to control it |
|---|---|---|
| PostgreSQL ≥ 12 | **inlined** into the main query (optimised together) | `MATERIALIZED` / `NOT MATERIALIZED` |
| PostgreSQL &lt; 12 | always materialised — an optimisation fence | none |
| MySQL 8 | merged when it can be; otherwise materialised **once** and reused | optimiser hints `MERGE` / `NO_MERGE` |
| SQLite | usually inlined; may materialise if used twice | `MATERIALIZED` hint (3.35+) |
| BigQuery / Snowflake | usually re-executed per reference | write to a temp table |

> [!WARNING]
> A CTE referenced **three times** may be *computed* three times. If it is expensive, materialise it deliberately — a temporary table (chapter 19) or your engine's `MATERIALIZED` keyword — instead of hoping the planner is kind.

**A CTE referenced twice: what did MySQL decide?**

```sql
EXPLAIN FORMAT=TREE
WITH big AS (SELECT customer_id, COUNT(*) n FROM orders GROUP BY customer_id)
SELECT a.customer_id, a.n, b.n
FROM   big a JOIN big b ON b.customer_id = a.customer_id;
```

<sub><b>Result</b></sub>

```text
-> Nested loop inner join  (cost=132 rows=256)
    -> Table scan on a  (cost=14..16.6 rows=16)
        -> Materialize CTE big if needed  (cost=13.8..13.8 rows=16)
            -> Group aggregate: count(0)  (cost=12.2 rows=16)
                -> Covering index scan on orders using fk_orders_customer  (cost=6.25 rows=60)
    -> Index lookup on b using <auto_key0> (customer_id=a.customer_id)  (cost=14.1..15.4 rows=6)
        -> Materialize CTE big if needed (query plan printed elsewhere)  (cost=13.8..13.8 rows=16)
```

`Materialize CTE big if needed` appears under both `a` and `b`, and the second one says *(query plan printed elsewhere)*: MySQL computed the CTE **once**, stored it in a temporary table, and read that stored copy twice. It even built an automatic index on it (`<auto_key0>`) for the join. Another engine might have recomputed it instead — the only way to know is to read the plan.

### CTEs do not create loops

A plain CTE is evaluated once, in order. It cannot refer to itself or to a CTE defined *after* it — that needs the `RECURSIVE` keyword, which is the next chapter.

### Problem 1: Top product per category, with its share `MEDIUM` <sub>CTE · aggregation · correlated subquery</sub>

For every category, show the best-selling product by units, how many units it sold, and what share of the category's units that is.

> **Approach**  
> Three steps, three CTEs: units per product; units per category; then join them and keep the top product of each category.

```sql
WITH product_units AS (
    SELECT   p.category, p.product_id, p.name, SUM(i.quantity) AS units
    FROM     order_items AS i
    JOIN     products    AS p ON p.product_id = i.product_id
    GROUP BY p.category, p.product_id, p.name
),
category_units AS (
    SELECT   category, SUM(units) AS cat_units
    FROM     product_units
    GROUP BY category
)
SELECT   pu.category,
         pu.name                                        AS top_product,
         pu.units,
         c.cat_units,
         ROUND(100.0 * pu.units / c.cat_units, 1)       AS share_pct
FROM     product_units AS pu
JOIN     category_units AS c ON c.category = pu.category
WHERE    pu.units = (SELECT MAX(units) FROM product_units p2
                     WHERE p2.category = pu.category)
ORDER BY pu.units DESC;
```

<sub><b>Result</b></sub>

```text
+-------------+-----------------------------+-------+-----------+-----------+
| category    | top_product                 | units | cat_units | share_pct |
+-------------+-----------------------------+-------+-----------+-----------+
| home        | Cotton Bedsheet             |    26 |        47 |      55.3 |
| books       | Deep Learning               |    21 |        48 |      43.8 |
| sports      | Yoga Mat                    |    18 |        31 |      58.1 |
| electronics | Noise Cancelling Headphones |    17 |        49 |      34.7 |
| electronics | Mechanical Keyboard         |    17 |        49 |      34.7 |
| toys        | Building Blocks             |    11 |        20 |      55.0 |
+-------------+-----------------------------+-------+-----------+-----------+
6 rows in set
```

Chapter 24 replaces that `WHERE ... = (SELECT MAX ...)` with `ROW_NUMBER() OVER (PARTITION BY category ORDER BY units DESC) = 1`, which is faster and also decides what to do about ties.

#### ✗ Repeating a derived table instead of naming it

**Wrong**

```sql
FROM (SELECT ...) a
JOIN (SELECT ...) b ON ...
```

**Right**

```sql
WITH t AS (SELECT ...)
SELECT ... FROM t a JOIN t b ON ...
```

Two copies of the same subquery drift apart the moment someone edits one of them.

#### ✗ A comma before the first CTE

**Wrong**

```sql
WITH , a AS (...)
```

**Right**

```sql
WITH a AS (...), b AS (...)
```

`WITH` once at the top; commas only *between* CTEs; no comma before the final `SELECT`.

#### ✗ Assuming a CTE is a temp table

**Wrong**

```sql
WITH t AS (expensive query)
SELECT ... FROM t
JOIN t ...
JOIN t ...;
```

**Right**

```sql
CREATE TEMPORARY TABLE t AS
  expensive query;
SELECT ... FROM t ...;
```

A CTE is a name, not storage. Referenced repeatedly, it may be recomputed every time.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `EASY` Is a CTE faster than the equivalent subquery?

**Q2.** `CODE` Rewrite as a CTE chain: categories whose average product price is above the overall average.

**Q3.** `MEDIUM` Can a CTE reference another CTE defined after it?

**Q4.** `TRICKY` When would you use a temporary table instead of a CTE?

### Interview Corner: What interviewers ask

**Q: What is a CTE and why use one?**

**A:** A named temporary result set defined with `WITH`, valid for one statement. It makes multi-step logic readable top to bottom, lets you reference the same intermediate result several times, and is the only way to write recursion in SQL.

**Q: Is a CTE materialised?**

**A:** It depends on the engine. PostgreSQL 12+ inlines by default and offers `MATERIALIZED` to force the opposite; older versions always materialised. Assume nothing: if the CTE is expensive and used repeatedly, check the plan.

**Q: CTE versus subquery versus temp table?**

**A:** Subquery and CTE are the same power — CTE is more readable and reusable within the statement. A temp table persists across statements, can be indexed and analysed, and is the right answer when an intermediate result is large and reused.

### Cheat Sheet: Revise this in 60 seconds

- **Syntax** — `WITH a AS (...), b AS (...) SELECT ... FROM b`
- **Scope** — one statement; later CTEs can use earlier ones
- **Readability** — top-to-bottom instead of inside-out
- **Reuse** — reference the same CTE many times
- **Debug** — swap the final SELECT for `SELECT * FROM step_n`
- **Cost** — usually inlined; may be recomputed per reference
- **Expensive + reused** — materialise, or use a temp table
- **Recursion** — needs `WITH RECURSIVE` — next chapter

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

Usually identical — most engines inline it. It is a readability feature, not a performance feature. The exceptions are PostgreSQL before 12 (where a CTE was an optimisation fence) and any engine where a repeatedly-referenced CTE gets recomputed.

</details>

<details><summary><b>Q2</b> answer</summary>

```sql
WITH overall AS (
    SELECT AVG(price) AS avg_all FROM products
),
per_category AS (
    SELECT category, AVG(price) AS avg_cat FROM products GROUP BY category
)
SELECT   c.category,
         ROUND(c.avg_cat, 2) AS avg_cat,
         ROUND(o.avg_all, 2) AS avg_all
FROM     per_category AS c
CROSS JOIN overall AS o
WHERE    c.avg_cat > o.avg_all
ORDER BY c.avg_cat DESC;
```

<sub><b>Result</b></sub>

```text
+-------------+---------+---------+
| category    | avg_cat | avg_all |
+-------------+---------+---------+
| electronics | 4832.33 | 1788.43 |
+-------------+---------+---------+
1 row in set
```

</details>

<details><summary><b>Q3</b> answer</summary>

No — CTEs are visible only to the CTEs that follow them and to the final query. Forward references require `WITH RECURSIVE`, and even then only for self-reference.

</details>

<details><summary><b>Q4</b> answer</summary>

When the same expensive result is needed many times, when you want an index on the intermediate result, or when the pipeline spans several statements. A CTE lives for one statement only.

</details>

---

[← 16 Subqueries](16-subqueries.md) · [Contents](../README.md) · [18 Recursive CTEs →](18-recursive-ctes.md)
