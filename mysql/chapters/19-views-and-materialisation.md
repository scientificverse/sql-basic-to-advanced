# 19 Views and Materialisation

<sub>Level 4 · Subqueries, CTEs and Views · [Contents](../README.md)</sub>

A view gives a query a permanent name. It is how a team stops copying the same 40 lines into twelve dashboards — and how definitions of "active customer" stop disagreeing.

**In this chapter you will learn**

- Creating and using a view; what it does and does not store
- Views for a shared definition, for security, and for a stable interface
- Materialised views: storing the result, and the refresh problem
- Temporary tables, and when to use one instead

## 1. A view is a saved query

**Create it once, query it like a table (the example is rolled back afterwards)**

```sql
CREATE VIEW completed_order_value AS
SELECT   o.order_id,
         o.customer_id,
         o.order_date,
         SUM(i.quantity * i.unit_price * (1 - i.discount)) AS order_value
FROM     orders AS o
JOIN     order_items AS i ON i.order_id = o.order_id
WHERE    o.status = 'completed'
GROUP BY o.order_id, o.customer_id, o.order_date;

SELECT   order_id, order_date, ROUND(order_value, 2) AS value
FROM     completed_order_value
ORDER BY order_value DESC
LIMIT    5;
```

<sub><b>Result</b></sub>

```text
+----------+------------+----------+
| order_id | order_date | value    |
+----------+------------+----------+
|     1035 | 2024-04-24 | 25533.60 |
|     1013 | 2024-02-13 | 21847.00 |
|     1016 | 2024-02-29 | 17095.50 |
|     1008 | 2024-01-04 | 15998.00 |
|     1020 | 2024-03-25 | 13995.05 |
+----------+------------+----------+
5 rows in set
```

> [!IMPORTANT]
> A view stores **the query text, not the rows**. Every time you select from it the underlying query runs again, against the current data. It costs nothing to create and nothing to store; it costs exactly what its query costs, every time.

**Views compose: you can group, join and filter a view like any table**

```sql
CREATE VIEW customer_summary AS
SELECT   c.customer_id, c.name, c.country,
         COUNT(o.order_id)                              AS orders,
         COALESCE(MAX(o.order_date), '—')               AS last_order
FROM     customers AS c
LEFT JOIN orders  AS o ON o.customer_id = c.customer_id
                      AND o.status      = 'completed'
GROUP BY c.customer_id, c.name, c.country;

-- Now a hard question becomes an easy one:
SELECT country, COUNT(*) AS customers, SUM(orders) AS orders
FROM   customer_summary
GROUP  BY country
ORDER  BY orders DESC
LIMIT  5;
```

<sub><b>Result</b></sub>

```text
+---------+-----------+--------+
| country | customers | orders |
+---------+-----------+--------+
| India   |         7 |     13 |
| France  |         1 |      5 |
| Italy   |         1 |      5 |
| Brazil  |         1 |      3 |
| Germany |         1 |      3 |
+---------+-----------+--------+
5 rows in set
```

## 2. What views are actually for

| Purpose | Why a view helps |
|---|---|
| **One definition of a metric** | "Active customer" is defined once. Twelve dashboards reading the view cannot disagree with each other. |
| **Hiding complexity** | A five-table join with three filters becomes `FROM order_facts`. Analysts who do not know the schema can still ask questions. |
| **Security** | Grant access to a view that excludes `email` and `salary` instead of to the base table. The user can query what they need and nothing else. |
| **A stable interface** | Refactor the tables underneath; keep the view's columns the same and nothing downstream breaks. |

> [!WARNING]
> Views compose, which is their strength and their trap. A view on a view on a view, each with its own joins, produces a query the planner must untangle all at once. Three levels is usually fine; ten levels is how a 200-millisecond dashboard becomes a 40-second one.

## 3. Materialised views: storing the answer

A **materialised view** really does store its rows. Reads are fast because nothing is recomputed — and the data is as old as the last refresh.

|  | View | Materialised view | Temp table |
|---|---|---|---|
| Stores rows? | no | **yes** | yes |
| Always current? | yes | no — until refreshed | no |
| Read cost | the query's cost | a table scan | a table scan |
| Can be indexed? | no | yes | yes |
| Lives for | forever, until dropped | forever, until dropped | the session |
| Where | everywhere | Postgres, Oracle, warehouses (not SQLite/MySQL) | everywhere |

**The PostgreSQL version**

```sql
-- PostgreSQL. SQLite and MySQL have no materialised views.
CREATE MATERIALIZED VIEW daily_revenue AS
SELECT   order_date, SUM(amount) AS revenue
FROM     payments p JOIN orders o USING (order_id)
GROUP BY order_date;

REFRESH MATERIALIZED VIEW CONCURRENTLY daily_revenue;
```

The trade is always the same: **storage and staleness in exchange for speed**. Refresh too often and you pay the full query cost anyway; refresh too rarely and people make decisions on yesterday's numbers. Deciding the refresh interval is a product decision, not a technical one.

### The portable version: a table you rebuild

**CREATE TABLE AS SELECT — the poor man's materialised view, works everywhere**

```sql
CREATE TABLE daily_revenue AS
SELECT   o.order_date, ROUND(SUM(p.amount), 2) AS revenue
FROM     payments AS p
JOIN     orders   AS o ON o.order_id = p.order_id
GROUP BY o.order_date;

SELECT * FROM daily_revenue ORDER BY revenue DESC LIMIT 5;
```

<sub><b>Result</b></sub>

```text
+------------+----------+
| order_date | revenue  |
+------------+----------+
| 2024-04-24 | 25533.60 |
| 2024-02-13 | 21847.00 |
| 2024-04-15 | 17335.75 |
| 2024-02-07 | 16145.20 |
| 2024-03-25 | 13995.05 |
+------------+----------+
5 rows in set
```

`CREATE TABLE ... AS SELECT` (often shortened to CTAS) is the backbone of every data pipeline ever built: compute a result, store it, index it, and let everything downstream read the stored version. Chapter 29 builds a whole warehouse layer out of it.

### Temporary tables

**A temp table: computed once, used by several later statements**

```sql
CREATE TEMPORARY TABLE big_spenders AS
SELECT   o.customer_id, SUM(i.quantity * i.unit_price * (1 - i.discount)) AS revenue
FROM     orders AS o
JOIN     order_items AS i ON i.order_id = o.order_id
WHERE    o.status = 'completed'
GROUP BY o.customer_id
HAVING   SUM(i.quantity * i.unit_price * (1 - i.discount)) > 20000;

SELECT   c.name, ROUND(b.revenue, 2) AS revenue
FROM     big_spenders AS b
JOIN     customers AS c ON c.customer_id = b.customer_id
ORDER BY b.revenue DESC;
```

<sub><b>Result</b></sub>

```text
+---------------+----------+
| name          | revenue  |
+---------------+----------+
| Gopal Iyer    | 42361.70 |
| Quentin Blake | 26355.35 |
| Divya Menon   | 25660.50 |
| Anushka Rao   | 25533.60 |
| Elena Rossi   | 22817.15 |
| Chen Wei      | 21631.80 |
+---------------+----------+
6 rows in set
```

> [!NOTE]
> A temporary table exists only for your session and disappears when you disconnect. It is the right tool when one expensive intermediate result feeds several queries — exactly where a CTE would be recomputed each time.

## 4. Updating through a view

A **simple** view — one table, no aggregation, no `DISTINCT`, no joins — is often updatable: `UPDATE` and `INSERT` pass through to the underlying table. Anything with a `GROUP BY` or a join is not, because there is no single underlying row to change.

**An updatable view: the UPDATE passes through to customers**

```sql
CREATE VIEW indian_customers AS
SELECT customer_id, name, email, city, country
FROM   customers
WHERE  country = 'India'
WITH CHECK OPTION;

UPDATE indian_customers SET city = 'Chennai' WHERE customer_id = 11;
SELECT customer_id, name, city FROM customers WHERE customer_id = 11;
```

<sub><b>Result</b></sub>

```text
Query OK, 1 row affected

+-------------+------------+---------+
| customer_id | name       | city    |
+-------------+------------+---------+
|          11 | Karan Shah | Chennai |
+-------------+------------+---------+
1 row in set
```

**WITH CHECK OPTION refuses to push a row out of the view**

```sql
UPDATE indian_customers SET country = 'UK' WHERE customer_id = 11;
```

<sub><b>Result</b></sub>

```text
ERROR 1369: CHECK OPTION failed 'shop.indian_customers'
```

`WITH CHECK OPTION` stops an update that would make the row **vanish from the view that just updated it** — without it, setting `country = 'UK'` would succeed and the customer would silently disappear from `indian_customers`. PostgreSQL behaves the same way; SQLite has no updatable views at all.

#### ✗ `SELECT *` in a view

**Wrong**

```sql
CREATE VIEW v AS
SELECT * FROM orders;
```

**Right**

```sql
CREATE VIEW v AS
SELECT order_id, customer_id,
       order_date, status
FROM   orders;
```

The view's columns are fixed when it is created in some engines and re-resolved in others — either way, adding a column to the table changes or breaks the view unpredictably.

#### ✗ Deep view stacks

**Wrong**

```sql
view A on view B on view C
on view D
```

**Right**

```sql
flatten, or materialise an
intermediate layer
```

Each layer hides filters and joins from the reader *and* from your own cost estimate.

#### ✗ Expecting a view to be fast

**Wrong**

```sql
SELECT * FROM slow_view;
```

**Right**

```sql
CREATE TABLE snapshot AS
SELECT * FROM slow_view;
```

A view is a macro, not a cache. If the underlying query takes 30 seconds, so does every query against the view.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `EASY` Does `CREATE VIEW` copy data?

**Q2.** `MEDIUM` A dashboard reads a view that joins six tables, and it is slow. Name three options.

**Q3.** `CODE` Write a view giving each product with its total units sold and revenue, including products with no sales.

**Q4.** `TRICKY` When is a temp table better than a CTE?

### Interview Corner: What interviewers ask

**Q: What is a view?**

**A:** A named, stored query. It holds no data; selecting from it runs the query against current data. Used for shared definitions, hiding complexity, column-level security and stable interfaces over a changing schema.

**Q: View versus materialised view?**

**A:** A view recomputes every time and is always current. A materialised view stores the result set — fast to read, stale until refreshed, and it can be indexed. Choose by how fresh the answer must be versus how expensive the query is.

**Q: Can you update data through a view?**

**A:** Through a simple single-table view with no aggregation or `DISTINCT`, usually yes. Aggregated or joined views are not directly updatable; PostgreSQL allows `INSTEAD OF` triggers to make them writable explicitly.

**Q: How do you keep a materialised view fresh?**

**A:** A scheduled refresh (`REFRESH MATERIALIZED VIEW`, ideally `CONCURRENTLY` so readers are not blocked), incremental refresh if the engine supports it, or an event-driven rebuild from your pipeline. State the acceptable staleness before choosing.

### Cheat Sheet: Revise this in 60 seconds

- **View** — `CREATE VIEW v AS SELECT ...` — stores the query, not rows
- **Always current** — and always costs the query's full price
- **Use for** — shared definitions, hiding complexity, security, stable interfaces
- **Materialised view** — stores rows; fast; stale until `REFRESH`; indexable
- **Not in** — SQLite or MySQL — use CTAS instead
- **CTAS** — `CREATE TABLE t AS SELECT ...` — the portable snapshot
- **Temp table** — session-scoped; good for expensive intermediates used repeatedly
- **Updatable view** — single table, no aggregation/DISTINCT/join
- **Avoid** — `SELECT *` in a view; deep stacks of views

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

No. It stores the query definition. The rows are produced fresh each time the view is queried, so a view is always current and never takes up space.

</details>

<details><summary><b>Q2</b> answer</summary>

(1) Materialise it — a materialised view or a CTAS table refreshed on a schedule. (2) Index the underlying tables on the join and filter columns. (3) Reduce what the view does — pre-aggregate to the grain the dashboard actually needs instead of leaving it at row level.

</details>

<details><summary><b>Q3</b> answer</summary>

```sql
CREATE VIEW product_sales AS
SELECT   p.product_id, p.name, p.category,
         COALESCE(SUM(i.quantity), 0) AS units,
         COALESCE(SUM(i.quantity * i.unit_price * (1 - i.discount)), 0) AS revenue
FROM     products AS p
LEFT JOIN order_items AS i ON i.product_id = p.product_id
GROUP BY p.product_id, p.name, p.category;

SELECT name, units, ROUND(revenue, 2) AS revenue
FROM   product_sales ORDER BY revenue DESC LIMIT 5;
```

<sub><b>Result</b></sub>

```text
+-----------------------------+-------+-----------+
| name                        | units | revenue   |
+-----------------------------+-------+-----------+
| Noise Cancelling Headphones |    17 | 133583.30 |
| Mechanical Keyboard         |    17 |  74503.80 |
| Cotton Bedsheet             |    26 |  44975.00 |
| USB-C Hub                   |    15 |  26965.80 |
| Deep Learning               |    21 |  25062.50 |
+-----------------------------+-------+-----------+
5 rows in set
```

</details>

<details><summary><b>Q4</b> answer</summary>

When the intermediate result is large and used more than once (a CTE may be recomputed), when you want an index or statistics on it, or when the work spans several statements. A CTE lives for exactly one statement.

</details>

---

[← 18 Recursive CTEs](18-recursive-ctes.md) · [Contents](../README.md) · [20 The OVER Clause →](20-the-over-clause.md)
