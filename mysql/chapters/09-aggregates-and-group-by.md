# 9 Aggregates and GROUP BY

<sub>Level 2 · Functions and Grouping · [Contents](../README.md)</sub>

This is the chapter that turns rows into information. Every dashboard, every metric and most interview questions are one `GROUP BY` away.

**In this chapter you will learn**

- The five aggregate functions and exactly what each ignores
- What `GROUP BY` does, drawn row by row
- The golden rule: every selected column is either grouped or aggregated
- Grouping by several keys, by an expression, and conditional (pivot) aggregation

## 1. Aggregates fold many rows into one

**No GROUP BY = one single group containing every row**

```sql
SELECT COUNT(*)           AS n_products,
       COUNT(supplier_id) AS with_supplier,
       SUM(price)         AS total_price,
       AVG(price)         AS avg_price,
       MIN(price)         AS cheapest,
       MAX(price)         AS dearest,
       MAX(price) - MIN(price) AS spread
FROM   products;
```

<sub><b>Result</b></sub>

```text
+------------+---------------+-------------+-------------+----------+---------+---------+
| n_products | with_supplier | total_price | avg_price   | cheapest | dearest | spread  |
+------------+---------------+-------------+-------------+----------+---------+---------+
|         14 |            12 |    25038.00 | 1788.428571 |   349.00 | 7999.00 | 7650.00 |
+------------+---------------+-------------+-------------+----------+---------+---------+
1 row in set
```

| Function | Ignores NULL? | Works on text? | Notes |
|---|---|---|---|
| `COUNT(*)` | no — counts rows | n/a | the only one that counts rows, not values |
| `COUNT(col)` | **yes** | yes | `COUNT(*) - COUNT(col)` = number of NULLs |
| `COUNT(DISTINCT col)` | yes | yes | expensive: must remember every value seen |
| `SUM(col)` | yes | no | returns NULL — not 0 — if every value is NULL |
| `AVG(col)` | yes | no | = `SUM / COUNT(col)`; skipped NULLs are not zeros |
| `MIN` / `MAX` | yes | **yes** | alphabetical on text, chronological on dates |
| `GROUP_CONCAT(col)` | yes | yes | glue the values together (Postgres: `STRING_AGG`) |

> [!WARNING]
> `SUM` of an empty set is **NULL**, not 0. A query that reports "revenue: (blank)" for a quiet day is usually this. Wrap it: `COALESCE(SUM(amount), 0)`.

**A filter that matches nothing**

```sql
SELECT SUM(amount)                AS sum_of_nothing,
       COALESCE(SUM(amount), 0)   AS safe_sum,
       COUNT(*)                   AS rows_seen
FROM   payments
WHERE  method = 'bitcoin';
```

<sub><b>Result</b></sub>

```text
+----------------+----------+-----------+
| sum_of_nothing | safe_sum | rows_seen |
+----------------+----------+-----------+
| NULL           |     0.00 |         0 |
+----------------+----------+-----------+
1 row in set
```

## 2. GROUP BY, drawn

`GROUP BY key` does two things: it sorts rows into piles by their key, and it then runs every aggregate once per pile. The result has **exactly one row per distinct key**.

<p align="center"><img src="../images/09-aggregates-and-group-by-1.png" alt="Step 1 — the rows arrive, carrying their key." width="723"></p>

<sub>Step 1 — the rows arrive, carrying their key.</sub>

**Step 2 — one row per pile**

<p align="center"><img src="../images/09-aggregates-and-group-by-2.png" alt="Three book rows became one row. The individual prices are gone; only what the aggregates computed survives." width="723"></p>

<sub>Three book rows became one row. The individual prices are gone; only what the aggregates computed survives.</sub>

```sql
SELECT   category,
         COUNT(*)              AS n,
         ROUND(AVG(price), 2)  AS avg_price,
         MIN(price)            AS cheapest,
         MAX(price)            AS dearest
FROM     products
GROUP BY category
ORDER BY n DESC, category;
```

<sub><b>Result</b></sub>

```text
+-------------+---+-----------+----------+---------+
| category    | n | avg_price | cheapest | dearest |
+-------------+---+-----------+----------+---------+
| books       | 3 |    699.67 |   399.00 | 1250.00 |
| electronics | 3 |   4832.33 |  1899.00 | 7999.00 |
| home        | 3 |   1149.00 |   349.00 | 1799.00 |
| sports      | 3 |    932.33 |   699.00 | 1199.00 |
| toys        | 2 |   1099.00 |   699.00 | 1499.00 |
+-------------+---+-----------+----------+---------+
5 rows in set
```

<p align="center"><img src="../images/09-aggregates-and-group-by-3.png" alt="The row count after GROUP BY is the number of distinct keys — always. If you know that number in advance, you know wheth" width="723"></p>

<sub>The row count after `GROUP BY` is the number of **distinct keys** — always. If you know that number in advance, you know whether your query is right.</sub>

> [!IMPORTANT]
> **The golden rule:** every column in the `SELECT` list must be either (a) listed in `GROUP BY`, or (b) inside an aggregate function. Anything else has no single value for the group, so there is no honest answer.

**Breaking the rule — MySQL 8 refuses**

```sql
SELECT   category, name, COUNT(*) AS n
FROM     products
GROUP BY category;
```

<sub><b>Result</b></sub>

```text
ERROR 1055: Expression #2 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'shop.products.name' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
```

`name` is neither grouped nor aggregated. There are three book names in the books group, so there is no honest single answer, and MySQL's default `ONLY_FULL_GROUP_BY` mode says so with error 1055. PostgreSQL refuses the same way. **Older MySQL** (before 5.7), and any server where someone removed that mode from `sql_mode`, instead returns one name from the group *arbitrarily* — a behaviour that caused years of quiet wrong reports, and that you will still meet in old code.

**If you genuinely want one value, say so**

```sql
SELECT   category, ANY_VALUE(name) AS some_name, MIN(name) AS first_name, COUNT(*) AS n
FROM     products
GROUP BY category
ORDER BY category;
```

<sub><b>Result</b></sub>

```text
+-------------+-----------------------------+---------------------+---+
| category    | some_name                   | first_name          | n |
+-------------+-----------------------------+---------------------+---+
| books       | Clean Code                  | Clean Code          | 3 |
| electronics | Noise Cancelling Headphones | Mechanical Keyboard | 3 |
| home        | Desk Lamp                   | Ceramic Mug         | 3 |
| sports      | Yoga Mat                    | Resistance Bands    | 3 |
| toys        | Wooden Puzzle               | Building Blocks     | 2 |
+-------------+-----------------------------+---------------------+---+
5 rows in set
```

`ANY_VALUE(name)` tells MySQL "any one will do" — it is the explicit, honest form of the old behaviour. `MIN(name)` is better still when you can say *which* one you want.

## 3. Grouping by several keys, and by an expression

**Two keys: one row per (category, band) pair that actually occurs**

```sql
SELECT   category,
         CASE WHEN price >= 1000 THEN 'premium' ELSE 'budget' END AS band,
         COUNT(*)             AS n,
         ROUND(AVG(price), 2) AS avg_price
FROM     products
GROUP BY category,
         CASE WHEN price >= 1000 THEN 'premium' ELSE 'budget' END
ORDER BY category, band;
```

<sub><b>Result</b></sub>

```text
+-------------+---------+---+-----------+
| category    | band    | n | avg_price |
+-------------+---------+---+-----------+
| books       | budget  | 2 |    424.50 |
| books       | premium | 1 |   1250.00 |
| electronics | premium | 3 |   4832.33 |
| home        | budget  | 1 |    349.00 |
| home        | premium | 2 |   1549.00 |
| sports      | budget  | 2 |    799.00 |
| sports      | premium | 1 |   1199.00 |
| toys        | budget  | 1 |    699.00 |
| toys        | premium | 1 |   1499.00 |
+-------------+---------+---+-----------+
9 rows in set
```

With two keys the result has one row per **combination that exists in the data** — not every possible combination. A category with no budget products simply has no budget row. (Chapter 10 shows `ROLLUP` and chapter 12's `LEFT JOIN` onto a spine for when you need the empty ones too.)

> [!NOTE]
> Standard SQL makes you repeat the whole expression in `GROUP BY`, because `GROUP BY` runs before `SELECT` creates the alias. MySQL (like PostgreSQL) is kind and lets you write `GROUP BY category, band`; SQL Server does not. The clean portable fix is a CTE — chapter 17.

## 4. Conditional aggregation: pivoting rows into columns

Chapter 5 introduced `SUM(CASE WHEN ... THEN 1 ELSE 0 END)`. Combined with `GROUP BY`, it builds a full cross-tab in one pass.

**Months down, statuses across — a pivot table in plain SQL**

```sql
SELECT   DATE_FORMAT(order_date, '%Y-%m') AS month,
         COUNT(*)                                                   AS all_orders,
         SUM(CASE WHEN status = 'completed' THEN 1 ELSE 0 END)      AS completed,
         SUM(CASE WHEN status = 'pending'   THEN 1 ELSE 0 END)      AS pending,
         SUM(CASE WHEN status = 'cancelled' THEN 1 ELSE 0 END)      AS cancelled,
         SUM(CASE WHEN status = 'returned'  THEN 1 ELSE 0 END)      AS returned
FROM     orders
GROUP BY month
ORDER BY month;
```

<sub><b>Result</b></sub>

```text
+---------+------------+-----------+---------+-----------+----------+
| month   | all_orders | completed | pending | cancelled | returned |
+---------+------------+-----------+---------+-----------+----------+
| 2024-01 |         10 |         5 |       2 |         1 |        2 |
| 2024-02 |         10 |         7 |       1 |         0 |        2 |
| 2024-03 |         10 |         8 |       1 |         1 |        0 |
| 2024-04 |         10 |         7 |       2 |         0 |        1 |
| 2024-05 |         10 |        10 |       0 |         0 |        0 |
| 2024-06 |         10 |         7 |       2 |         1 |        0 |
+---------+------------+-----------+---------+-----------+----------+
6 rows in set
```

**COUNT(DISTINCT ...) inside a group**

```sql
SELECT   channel,
         COUNT(DISTINCT customer_id)                              AS customers,
         COUNT(*)                                                 AS orders,
         ROUND(1.0 * COUNT(*) / COUNT(DISTINCT customer_id), 2)   AS orders_per_customer
FROM     orders
GROUP BY channel
ORDER BY orders DESC;
```

<sub><b>Result</b></sub>

```text
+---------+-----------+--------+---------------------+
| channel | customers | orders | orders_per_customer |
+---------+-----------+--------+---------------------+
| web     |        14 |     33 |                2.36 |
| mobile  |        13 |     26 |                2.00 |
| store   |         1 |      1 |                1.00 |
+---------+-----------+--------+---------------------+
3 rows in set
```

### Gluing a group's values together

**GROUP_CONCAT (PostgreSQL: STRING_AGG(name, ' | ' ORDER BY name))**

```sql
SELECT   category,
         COUNT(*) AS n,
         GROUP_CONCAT(name ORDER BY name SEPARATOR ' | ') AS products
FROM     products
GROUP BY category
ORDER BY category;
```

<sub><b>Result</b></sub>

```text
+-------------+---+---------------------------------------------------------------+
| category    | n | products                                                      |
+-------------+---+---------------------------------------------------------------+
| books       | 3 | Clean Code | Deep Learning | SQL Puzzles                      |
| electronics | 3 | Mechanical Keyboard | Noise Cancelling Headphones | USB-C Hub |
| home        | 3 | Ceramic Mug | Cotton Bedsheet | Desk Lamp                     |
| sports      | 3 | Resistance Bands | Water Bottle | Yoga Mat                    |
| toys        | 2 | Building Blocks | Wooden Puzzle                               |
+-------------+---+---------------------------------------------------------------+
5 rows in set
```

> [!TIP]
> `GROUP_CONCAT` is excellent for a quick "what is actually in this group?" check while debugging — far faster than scrolling through the raw rows. `ORDER BY` inside it fixes the order of the pieces, and `SEPARATOR` chooses what goes between them (a comma by default).

> [!WARNING]
> `GROUP_CONCAT` silently **cuts its result at 1,024 characters** (the `group_concat_max_len` setting) and only warns. Gluing thousands of ids into one string for an `IN (...)` list will quietly lose most of them. Raise the limit with `SET SESSION group_concat_max_len = 1000000;` — or, better, use a join instead of a string.

#### ✗ Selecting an ungrouped column

**Wrong**

```sql
SELECT category, name, COUNT(*)
FROM   products
GROUP  BY category;
```

**Right**

```sql
SELECT category,
       GROUP_CONCAT(name) AS names,
       COUNT(*)
FROM   products
GROUP  BY category;
```

If you want one name, say *which* one (`MIN(name)`, or chapter 24's top-1 per group). Letting the engine pick is a bug waiting for a different query plan.

#### ✗ Expecting `SUM` of nothing to be 0

**Wrong**

```sql
SELECT SUM(amount) AS revenue
FROM   payments
WHERE  paid_at >= '2025-01-01';
```

**Right**

```sql
SELECT COALESCE(SUM(amount), 0)
       AS revenue
FROM   payments
WHERE  paid_at >= '2025-01-01';
```

An empty set sums to NULL. Dashboards show it as blank, and arithmetic on it stays NULL.

#### ✗ Counting rows when you meant things

**Wrong**

```sql
SELECT COUNT(*) AS customers
FROM   orders;
```

**Right**

```sql
SELECT COUNT(DISTINCT customer_id)
       AS customers
FROM   orders;
```

`COUNT(*)` on `orders` counts *orders*. The most common reporting error there is: a metric whose name does not match what it counts.

#### ✗ Grouping by a column that is unique

**Wrong**

```sql
GROUP BY order_id
```

**Right**

```sql
GROUP BY customer_id
```

Grouping by a key that is already unique gives one row per input row — the aggregation does nothing and the query is just a slower `SELECT`.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `EASY` How many rows does this return?

```sql
SELECT country, COUNT(*) FROM customers GROUP BY country;
```

**Q2.** `EASY` What is the difference?

```sql
SELECT COUNT(*) AS a, COUNT(ship_city) AS b, COUNT(DISTINCT ship_city) AS c FROM orders;
```

**Q3.** `CODE` Write a query giving, per customer, their number of orders and their most recent order date, for customers with at least one order.

**Q4.** `TRICKY` Why does `AVG(rating)` differ from `SUM(rating) / COUNT(*)`?

**Q5.** `CODE` Write one query returning, per category, how many products cost more than the overall average price.

### Interview Corner: What interviewers ask

**Q: What is the rule for what can appear in SELECT with GROUP BY?**

**A:** Every output column must be in the `GROUP BY` list or inside an aggregate. Standard SQL allows one extra case: columns functionally dependent on the grouped primary key (PostgreSQL implements this).

**Q: `COUNT(*)` vs `COUNT(column)` vs `COUNT(DISTINCT column)`?**

**A:** Rows; non-NULL values; distinct non-NULL values. Cost rises in that order — `COUNT(DISTINCT)` needs a hash or sort over the values.

**Q: How do you pivot rows into columns in SQL?**

**A:** Conditional aggregation: `SUM(CASE WHEN key = 'a' THEN value ELSE 0 END) AS a, ...`, one expression per output column, with `GROUP BY` on the row key. Some engines have a `PIVOT` keyword, but the `CASE` form is portable and explicit.

**Q: What happens to NULLs in `GROUP BY`?**

**A:** They form one group of their own. That differs from `=` comparison, which never matches NULL to NULL — a deliberate inconsistency in the standard.

### Cheat Sheet: Revise this in 60 seconds

- **Aggregates** — `COUNT SUM AVG MIN MAX` (+ `GROUP_CONCAT`)
- **All ignore NULL** — except `COUNT(*)`
- **`SUM` of nothing** — NULL → wrap in `COALESCE(..., 0)`
- **`GROUP BY k`** — one output row per distinct value of `k`
- **Golden rule** — every SELECT column is grouped **or** aggregated
- **Several keys** — one row per combination **present in the data**
- **Group by expression** — repeat the expression (alias is not portable)
- **Pivot** — `SUM(CASE WHEN k='a' THEN v ELSE 0 END)` per column
- **Distinct things** — `COUNT(DISTINCT customer_id)`, not `COUNT(*)`

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

One per distinct country in `customers`. The rule is always: the number of distinct values of the grouping key.

<sub><b>Result</b></sub>

```text
+-----------+----------+
| country   | COUNT(*) |
+-----------+----------+
| India     |        7 |
| UK        |        1 |
| Singapore |        1 |
| Italy     |        1 |
| UAE       |        1 |
| Japan     |        1 |
| Russia    |        1 |
| Portugal  |        1 |
| Germany   |        1 |
| Brazil    |        1 |
| Egypt     |        1 |
| Kenya     |        1 |
+-----------+----------+
... 2 more rows
14 rows in set
```

</details>

<details><summary><b>Q2</b> answer</summary>

`a` counts all 60 orders. `b` skips the orders with no ship city. `c` counts how many *different* cities appear, ignoring NULL. Three different questions, three different numbers.

<sub><b>Result</b></sub>

```text
+----+----+----+
| a  | b  | c  |
+----+----+----+
| 60 | 52 | 13 |
+----+----+----+
1 row in set
```

</details>

<details><summary><b>Q3</b> answer</summary>

```sql
SELECT   customer_id,
         COUNT(*)        AS orders,
         MAX(order_date) AS last_order
FROM     orders
GROUP BY customer_id
ORDER BY orders DESC, last_order DESC
LIMIT    8;
```

<sub><b>Result</b></sub>

```text
+-------------+--------+------------+
| customer_id | orders | last_order |
+-------------+--------+------------+
|           7 |      8 | 2024-05-21 |
|          17 |      6 | 2024-06-24 |
|           5 |      6 | 2024-06-13 |
|           9 |      5 | 2024-06-25 |
|           6 |      4 | 2024-06-28 |
|          12 |      4 | 2024-06-13 |
|          16 |      4 | 2024-05-27 |
|          14 |      4 | 2024-05-24 |
+-------------+--------+------------+
8 rows in set
```

</details>

<details><summary><b>Q4</b> answer</summary>

`AVG` divides by `COUNT(rating)` — the non-NULL count — while `COUNT(*)` counts every row including unrated ones. If any rating is NULL, the second expression is smaller. (And in integer arithmetic it would truncate too.)

</details>

<details><summary><b>Q5</b> answer</summary>

The subquery is evaluated once, not per row — chapter 16 covers the details.

```sql
SELECT   category,
         COUNT(*) AS above_average
FROM     products
WHERE    price > (SELECT AVG(price) FROM products)
GROUP BY category
ORDER BY above_average DESC;
```

<sub><b>Result</b></sub>

```text
+-------------+---------------+
| category    | above_average |
+-------------+---------------+
| electronics |             3 |
| home        |             1 |
+-------------+---------------+
2 rows in set
```

</details>

---

[← 8 Numbers, Rounding and Division](08-numbers-rounding-and-division.md) · [Contents](../README.md) · [10 HAVING and Advanced Grouping →](10-having-and-advanced-grouping.md)
