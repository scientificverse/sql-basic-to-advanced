# 10 HAVING and Advanced Grouping

<sub>Level 2 · Functions and Grouping · [Contents](../README.md)</sub>

`HAVING` filters groups. `ROLLUP` and `GROUPING SETS` compute subtotals in one pass. Together they answer the "which segments matter?" questions that reports are made of.

**In this chapter you will learn**

- `HAVING` versus `WHERE`, with the row counts to prove it
- Using `HAVING` to find duplicates — the most useful two lines in SQL
- Subtotals and grand totals with `GROUP BY ROLLUP`
- `GROUPING SETS` and `CUBE` for several breakdowns in one query

## 1. HAVING filters groups, not rows

**Customers with 5 or more orders**

```sql
SELECT   customer_id, COUNT(*) AS orders
FROM     orders
GROUP BY customer_id
HAVING   COUNT(*) >= 5
ORDER BY orders DESC, customer_id;
```

<sub><b>Result</b></sub>

```text
┌─────────────┬────────┐
│ customer_id │ orders │
├─────────────┼────────┤
│           7 │      8 │
│           5 │      6 │
│          17 │      6 │
│           9 │      5 │
└─────────────┴────────┘
(4 rows)
```

<p align="center"><img src="../images/10-having-and-advanced-grouping-1.png" alt="HAVING is a WHERE for the rows that GROUP BY produced." width="723"></p>

<sub>`HAVING` is a `WHERE` for the rows that `GROUP BY` produced.</sub>

**Both in one query — and they mean different things**

```sql
SELECT   customer_id,
         COUNT(*)                                              AS all_orders,
         SUM(CASE WHEN status = 'completed' THEN 1 ELSE 0 END) AS completed
FROM     orders
WHERE    order_date >= '2024-03-01'     -- WHERE: filters ORDERS, before grouping
GROUP BY customer_id
HAVING   COUNT(*) >= 3                  -- HAVING: filters CUSTOMERS, after grouping
ORDER BY all_orders DESC, customer_id;
```

<sub><b>Result</b></sub>

```text
┌─────────────┬────────────┬───────────┐
│ customer_id │ all_orders │ completed │
├─────────────┼────────────┼───────────┤
│           9 │          5 │         2 │
│           7 │          4 │         3 │
│          12 │          4 │         3 │
│           5 │          3 │         3 │
│           6 │          3 │         3 │
│          13 │          3 │         3 │
│          16 │          3 │         2 │
│          17 │          3 │         2 │
└─────────────┴────────────┴───────────┘
(8 rows)
```

> [!IMPORTANT]
> Read it out loud: "**of the orders since March**, group by customer, and keep **the customers** with at least three." `WHERE` picks the rows that go in; `HAVING` picks the groups that come out. Swapping them gives a different — and usually wrong — answer.

## 2. The duplicate finder

These two lines are the most reused snippet in all of SQL. Any time you suspect a key is not as unique as someone promised, this tells you in one query.

**Which orders were paid more than once?**

```sql
SELECT   order_id, COUNT(*) AS payments
FROM     payments
GROUP BY order_id
HAVING   COUNT(*) > 1
ORDER BY payments DESC;
```

<sub><b>Result</b></sub>

```text
┌──────────┬──────────┐
│ order_id │ payments │
├──────────┼──────────┤
│     1029 │        2 │
└──────────┴──────────┘
(1 row)
```

There it is — the deliberate data bug in the `shop` database. One order has two payment rows. In chapter 15 you will see what that single duplicate does to a revenue report when somebody joins `orders` to `payments` without noticing.

**Now look at the actual duplicate rows**

```sql
SELECT   p.order_id, p.payment_id, p.amount, p.method, p.paid_at
FROM     payments p
WHERE    p.order_id IN (SELECT order_id FROM payments GROUP BY order_id HAVING COUNT(*) > 1)
ORDER BY p.order_id, p.payment_id;
```

<sub><b>Result</b></sub>

```text
┌──────────┬────────────┬────────┬────────┬─────────────────────┐
│ order_id │ payment_id │ amount │ method │ paid_at             │
├──────────┼────────────┼────────┼────────┼─────────────────────┤
│     1029 │       5016 │   4149 │ card   │ 2024-03-13 09:51:00 │
│     1029 │       5046 │   4149 │ card   │ 2024-03-13 09:51:00 │
└──────────┴────────────┴────────┴────────┴─────────────────────┘
(2 rows)
```

> [!TIP]
> Make this a reflex. New table, first three queries: `COUNT(*)`; the NULL profile from chapter 3; and this duplicate check on whatever column is supposed to be the key. Five minutes that save a week.

**Checking a composite key — none here, which is itself worth knowing**

```sql
SELECT   product_id, customer_id, COUNT(*) AS n
FROM     reviews
GROUP BY product_id, customer_id
HAVING   COUNT(*) > 1;
```

<sub><b>Result</b></sub>

```text
┌────────────┬─────────────┬───┐
│ product_id │ customer_id │ n │
├────────────┼─────────────┼───┤
└────────────┴─────────────┴───┘
(0 rows)
```

## 3. Subtotals: ROLLUP, GROUPING SETS and CUBE

A report usually wants the breakdown *and* the total. Running two queries and gluing them together works, but `ROLLUP` does it in one pass, with the engine computing the subtotals from the same scan.

**ROLLUP — every category, plus a grand total row**

```sql
-- PostgreSQL, MySQL 8, SQL Server, BigQuery, Snowflake, Spark.
-- SQLite has no ROLLUP, so the runnable version is below.
SELECT   COALESCE(category, '— ALL —')  AS category,
         COUNT(*)                       AS products,
         ROUND(SUM(price), 2)           AS total_price
FROM     products
GROUP BY ROLLUP(category)
ORDER BY category = '— ALL —', category;
```

In the extra row, `category` is NULL — that is how `ROLLUP` marks a subtotal, and `COALESCE` turns the marker into a readable label. With two keys, `ROLLUP(channel, status)` gives you one row per `(channel, status)` pair, then a subtotal per channel, then one grand total.

| Form | Produces | Where |
|---|---|---|
| `GROUP BY ROLLUP(a, b)` | `(a,b)`, `(a)`, `()` — a hierarchy of subtotals | Postgres, MySQL 8, SQL Server, warehouses |
| `GROUP BY CUBE(a, b)` | every combination: `(a,b)`, `(a)`, `(b)`, `()` | same, minus MySQL |
| `GROUP BY GROUPING SETS ((a), (b), ())` | exactly the breakdowns you list | same |
| `UNION ALL` of grouped queries | the same rows, written by hand | **everywhere** |

> [!WARNING]
> A NULL in a `ROLLUP` result is ambiguous: it could be a subtotal marker *or* a genuine NULL in the data. The standard provides `GROUPING(col)`, which returns 1 for a subtotal row — use it rather than guessing. SQLite has neither `ROLLUP` nor `GROUPING`.

### The portable version, which SQLite can run

**One grouped query + one total query, stacked with UNION ALL**

```sql
SELECT   category, products, total_price
FROM (
    SELECT   category, COUNT(*) AS products, ROUND(SUM(price), 2) AS total_price,
             0 AS sort_key
    FROM     products
    GROUP BY category
    UNION ALL
    SELECT   '— ALL —', COUNT(*), ROUND(SUM(price), 2), 1
    FROM     products
)
ORDER BY sort_key, category;
```

<sub><b>Result</b></sub>

```text
┌─────────────┬──────────┬─────────────┐
│ category    │ products │ total_price │
├─────────────┼──────────┼─────────────┤
│ books       │        3 │        2099 │
│ electronics │        3 │       14497 │
│ home        │        3 │        3447 │
│ sports      │        3 │        2797 │
│ toys        │        2 │        2198 │
│ — ALL —     │       14 │       25038 │
└─────────────┴──────────┴─────────────┘
(6 rows)
```

`UNION ALL` simply puts one result under another (chapter 14). Two details are worth stealing. The extra `sort_key` column — 0 for the real rows, 1 for the total — pins the total to the bottom whatever the labels are. And the whole thing is wrapped in a subquery, because `ORDER BY` on a `UNION` can only name result columns, never an expression.

**GROUPING SETS ((channel), (status), ()), written by hand**

```sql
SELECT   channel AS dimension, 'channel' AS kind, COUNT(*) AS orders
FROM     orders GROUP BY channel
UNION ALL
SELECT   status, 'status', COUNT(*)
FROM     orders GROUP BY status
UNION ALL
SELECT   '— all —', 'total', COUNT(*)
FROM     orders
ORDER BY kind, orders DESC;
```

<sub><b>Result</b></sub>

```text
┌───────────┬─────────┬────────┐
│ dimension │ kind    │ orders │
├───────────┼─────────┼────────┤
│ web       │ channel │     33 │
│ mobile    │ channel │     26 │
│ store     │ channel │      1 │
│ completed │ status  │     44 │
│ pending   │ status  │      8 │
│ returned  │ status  │      5 │
│ cancelled │ status  │      3 │
│ — all —   │ total   │     60 │
└───────────┴─────────┴────────┘
(8 rows)
```

> [!NOTE]
> The hand-written form scans the table once per branch; `ROLLUP` and `GROUPING SETS` scan it once in total. On a small table nobody notices. On a billion rows it is the difference between one query and three.

## 4. Putting a whole report together

### Problem 1: Which categories are worth attention? `MEDIUM` <sub>GROUP BY · HAVING · JOIN</sub>

For each product category, show the number of products, how many have ever been ordered, total units sold and total revenue — but only for categories that actually sold more than 20 units, best revenue first.

> **Approach**  
> Join items to products so every sold unit knows its category, group by category, and use `HAVING` on the summed quantity — a condition on the *group*, so it cannot go in `WHERE`.

```sql
SELECT   p.category,
         COUNT(DISTINCT p.product_id)                       AS products,
         COUNT(DISTINCT i.product_id)                       AS products_sold,
         SUM(i.quantity)                                    AS units,
         ROUND(SUM(i.quantity * i.unit_price * (1 - i.discount)), 2) AS revenue
FROM     products p
JOIN     order_items i ON i.product_id = p.product_id
GROUP BY p.category
HAVING   SUM(i.quantity) > 20
ORDER BY revenue DESC;
```

<sub><b>Result</b></sub>

```text
┌─────────────┬──────────┬───────────────┬───────┬──────────┐
│ category    │ products │ products_sold │ units │ revenue  │
├─────────────┼──────────┼───────────────┼───────┼──────────┤
│ electronics │        3 │             3 │    49 │ 235052.9 │
│ home        │        3 │             3 │    47 │ 60345.05 │
│ books       │        3 │             3 │    48 │  35668.7 │
│ sports      │        2 │             2 │    31 │ 29565.15 │
└─────────────┴──────────┴───────────────┴───────┴──────────┘
(4 rows)
```

`COUNT(DISTINCT p.product_id)` and `COUNT(DISTINCT i.product_id)` differ wherever a category contains a product nobody ever bought — the join multiplied the other rows, so plain `COUNT(*)` would count order lines, not products. Chapter 15 is entirely about this effect.

#### ✗ Row condition in HAVING

**Wrong**

```sql
GROUP BY category
HAVING price > 1000
```

**Right**

```sql
WHERE  price > 1000
GROUP BY category
```

`price` is not grouped or aggregated, so the condition has no meaning per group. PostgreSQL errors; SQLite picks an arbitrary row's price.

#### ✗ Group condition in WHERE

**Wrong**

```sql
WHERE COUNT(*) > 5
GROUP BY customer_id
```

**Right**

```sql
GROUP BY customer_id
HAVING COUNT(*) > 5
```

`WHERE` runs before any group exists — "misuse of aggregate function COUNT()".

#### ✗ Filtering after grouping when you could filter before

**Wrong**

```sql
GROUP BY customer_id
HAVING MIN(order_date) >= '2024-03-01'
```

**Right**

```sql
WHERE  order_date >= '2024-03-01'
GROUP BY customer_id
```

These mean different things! The left keeps customers whose *first ever* order is recent; the right keeps recent orders of any customer. Decide which question you are asking — and when both work, `WHERE` is cheaper.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `EASY` What does this find?

```sql
SELECT email, COUNT(*) FROM customers GROUP BY email HAVING COUNT(*) > 1;
```

**Q2.** `MEDIUM` Rewrite without `HAVING`: customers with more than 3 completed orders.

**Q3.** `TRICKY` Which is right for "categories whose average price is above 1000"?

```sql
-- A
SELECT category FROM products WHERE price > 1000 GROUP BY category;
-- B
SELECT category FROM products GROUP BY category HAVING AVG(price) > 1000;
```

**Q4.** `CODE` Write a query listing every `(order_id, product_id)` pair that appears more than once in `order_items`.

### Interview Corner: What interviewers ask

**Q: Difference between WHERE and HAVING?**

**A:** `WHERE` filters rows before grouping and cannot use aggregates; `HAVING` filters groups after aggregation and is the only place an aggregate condition is allowed. Use `WHERE` whenever both would work — it reduces the data earlier.

**Q: How do you find duplicate rows?**

**A:** `GROUP BY` the columns that should be unique, `HAVING COUNT(*) > 1`. To see the duplicate rows themselves, feed that back as a subquery or use `ROW_NUMBER() OVER (PARTITION BY key ORDER BY ...) > 1` — chapter 24.

**Q: Can HAVING be used without GROUP BY?**

**A:** Yes. The whole result is treated as one group, so `SELECT COUNT(*) FROM t HAVING COUNT(*) > 100` returns a row only if the table has more than 100 rows. Rare, but legal.

**Q: What is ROLLUP?**

**A:** A `GROUP BY` extension producing subtotal rows for each prefix of the grouping keys plus a grand total, in one scan. Subtotal rows have NULL in the rolled-up columns; `GROUPING(col)` distinguishes those from real NULLs.

### Cheat Sheet: Revise this in 60 seconds

- **WHERE** — filters rows, before grouping, no aggregates
- **HAVING** — filters groups, after grouping, aggregates only
- **Both?** — use WHERE — cheaper
- **Find duplicates** — `GROUP BY key HAVING COUNT(*) > 1`
- **See the duplicates** — feed that back as `WHERE key IN (...)`
- **Subtotals** — `GROUP BY ROLLUP(a, b)`; NULL marks a subtotal
- **Label subtotals** — `COALESCE(a, '— all —')`; `GROUPING(a)` where supported
- **Several breakdowns** — `GROUPING SETS`, or `UNION ALL` of grouped queries
- **HAVING without GROUP BY** — legal — the whole table is one group

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

Duplicate emails — none here, because the column is declared `UNIQUE`. Running it on a table where you *expect* zero rows is a cheap integrity test.

<sub><b>Result</b></sub>

```text
┌───────┬──────────┐
│ email │ COUNT(*) │
├───────┼──────────┤
│ NULL  │        2 │
└───────┴──────────┘
(1 row)
```

</details>

<details><summary><b>Q2</b> answer</summary>

You cannot drop `HAVING` entirely — the condition is on an aggregate. You can move it outside: `SELECT * FROM (SELECT customer_id, COUNT(*) n FROM orders WHERE status='completed' GROUP BY customer_id) WHERE n > 3`. That is exactly what a CTE does more readably (chapter 17).

</details>

<details><summary><b>Q3</b> answer</summary>

**B**. A finds categories that contain at least one expensive product — a completely different question. This pair is a standard interview test.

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

┌─────────────┐
│ category    │
├─────────────┤
│ electronics │
│ home        │
│ toys        │
└─────────────┘
(3 rows)
```

</details>

<details><summary><b>Q4</b> answer</summary>

If this returns rows, the same product was added to one order on two lines — which may be legitimate (two different discounts) or a bug. Either way, you want to know.

```sql
SELECT   order_id, product_id, COUNT(*) AS lines
FROM     order_items
GROUP BY order_id, product_id
HAVING   COUNT(*) > 1
ORDER BY lines DESC
LIMIT    5;
```

<sub><b>Result</b></sub>

```text
┌──────────┬────────────┬───────┐
│ order_id │ product_id │ lines │
├──────────┼────────────┼───────┤
└──────────┴────────────┴───────┘
(0 rows)
```

</details>

---

[← 9 Aggregates and GROUP BY](09-aggregates-and-group-by.md) · [Contents](../README.md) · [11 INNER JOIN →](11-inner-join.md)
