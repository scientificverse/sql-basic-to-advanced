# 16 Subqueries

<sub>Level 4 · Subqueries, CTEs and Views · [Contents](../README.md)</sub>

A subquery is a query inside another query. Where it sits decides what it is allowed to return and how often it runs — and those two facts explain every subquery rule there is.

**In this chapter you will learn**

- The three positions: `SELECT`, `FROM`, `WHERE` — and what each one requires
- Scalar subqueries, derived tables, `IN`, `EXISTS`, `ANY` and `ALL`
- Correlated versus uncorrelated, and why it matters for speed
- The `NOT IN` NULL trap, properly explained at last

## 1. Three places a subquery can live

| Position | Must return | Called | Typical use |
|---|---|---|---|
| In `SELECT` | **one row, one column** | scalar subquery | a total to compare each row against |
| In `FROM` | a table | derived table / inline view | pre-aggregate, then join |
| In `WHERE` | a column of values, or a yes/no | `IN` / `EXISTS` / comparison | filter against another table |

**A scalar subquery in SELECT: one value, reused on every row**

```sql
SELECT name,
       price,
       (SELECT ROUND(AVG(price), 2) FROM products)       AS avg_price,
       ROUND(price - (SELECT AVG(price) FROM products), 2) AS diff_from_avg
FROM   products
ORDER  BY diff_from_avg DESC
LIMIT  5;
```

<sub><b>Result</b></sub>

```text
+-----------------------------+---------+-----------+---------------+
| name                        | price   | avg_price | diff_from_avg |
+-----------------------------+---------+-----------+---------------+
| Noise Cancelling Headphones | 7999.00 |   1788.43 |       6210.57 |
| Mechanical Keyboard         | 4599.00 |   1788.43 |       2810.57 |
| USB-C Hub                   | 1899.00 |   1788.43 |        110.57 |
| Cotton Bedsheet             | 1799.00 |   1788.43 |         10.57 |
| Building Blocks             | 1499.00 |   1788.43 |       -289.43 |
+-----------------------------+---------+-----------+---------------+
5 rows in set
```

> [!IMPORTANT]
> A **scalar** subquery must return at most one row and one column. If it returns none you get NULL. The engine notices that it does not depend on the outer row, so it evaluates it **once**, not once per row.

**What if it returns 14 rows?**

```sql
SELECT name, (SELECT price FROM products) AS oops FROM products LIMIT 2;
```

<sub><b>Result</b></sub>

```text
ERROR 1242: Subquery returns more than 1 row
```

MySQL refuses — error 1242 — and so do PostgreSQL and SQL Server. (SQLite silently takes the first row instead, which is far more dangerous.) The trap is that the error appears only **when the data allows two rows**: a subquery that returned one row in testing fails on production data. Bound every scalar subquery with `ORDER BY ... LIMIT 1` so the row it picks is the row you chose.

## 2. Derived tables: a subquery in FROM

Anything that returns rows can stand in for a table. This is how you aggregate first and filter second — the thing `WHERE` cannot do because it runs before grouping.

**Aggregate inside, filter outside**

```sql
SELECT   t.customer_id, t.orders, t.last_order
FROM    (SELECT   customer_id,
                  COUNT(*)        AS orders,
                  MAX(order_date) AS last_order
         FROM     orders
         WHERE    status = 'completed'
         GROUP BY customer_id) AS t
WHERE    t.orders >= 3
ORDER BY t.orders DESC, t.customer_id;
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
|          12 |      3 | 2024-05-03 |
|          13 |      3 | 2024-05-27 |
|          14 |      3 | 2024-05-24 |
+-------------+--------+------------+
8 rows in set
```

<p align="center"><img src="../images/16-subqueries-1.png" alt="The outer WHERE can filter on orders because by then it is an ordinary column of an ordinary table. This is the same thi" width="723"></p>

<sub>The outer `WHERE` can filter on `orders` because by then it is an ordinary column of an ordinary table. This is the same thing `HAVING` does — written as two steps.</sub>

> [!WARNING]
> A derived table **must** have an alias in most engines (`) AS t`). Forgetting it is one of the most common syntax errors in PostgreSQL and MySQL. SQLite is lenient.

> [!NOTE]
> Chapter 17 rewrites this exact query as a CTE. The CTE version reads top-to-bottom instead of inside-out, which is why professionals reach for it first.

## 3. IN, EXISTS, ANY and ALL

### `IN` — is this value in that list of values?

**Customers who have ever returned an order**

```sql
SELECT customer_id, name, city
FROM   customers
WHERE  customer_id IN (SELECT customer_id FROM orders WHERE status = 'returned')
ORDER  BY customer_id;
```

<sub><b>Result</b></sub>

```text
+-------------+--------------+-----------+
| customer_id | name         | city      |
+-------------+--------------+-----------+
|           3 | Chen Wei     | Singapore |
|           5 | Elena Rossi  | Milan     |
|          14 | Nadia Haddad | Cairo     |
|          18 | Riya Kapoor  | Delhi     |
+-------------+--------------+-----------+
4 rows in set
```

### `EXISTS` — is there at least one matching row?

**The same question, asked the other way round**

```sql
SELECT c.customer_id, c.name, c.city
FROM   customers AS c
WHERE  EXISTS (SELECT 1 FROM orders o
               WHERE o.customer_id = c.customer_id
                 AND o.status = 'returned')
ORDER  BY c.customer_id;
```

<sub><b>Result</b></sub>

```text
+-------------+--------------+-----------+
| customer_id | name         | city      |
+-------------+--------------+-----------+
|           3 | Chen Wei     | Singapore |
|           5 | Elena Rossi  | Milan     |
|          14 | Nadia Haddad | Cairo     |
|          18 | Riya Kapoor  | Delhi     |
+-------------+--------------+-----------+
4 rows in set
```

Both return the same rows. The difference is in how they read and how they behave with NULLs:

|  | `IN (subquery)` | `EXISTS (subquery)` |
|---|---|---|
| Asks | "is my value one of these?" | "does a matching row exist?" |
| Subquery returns | one column of values | anything — `SELECT 1` is the convention |
| Correlated? | usually not | always (it references the outer row) |
| Stops early? | sometimes | **yes** — at the first match |
| NULL-safe? | `IN` yes, **`NOT IN` no** | yes, both ways |
| Best for | short lists, simple value sets | existence checks, anti-joins, big tables |

> [!TIP]
> `SELECT 1` inside `EXISTS` is idiomatic: the engine never looks at the selected value, only at whether a row came back. `SELECT *` is equally valid and equally fast — the convention just signals *"I am testing existence, not fetching data"*.

### The `NOT IN` trap, finally explained

**Zero rows — and the answer is not zero**

```sql
SELECT COUNT(*) AS products_not_supplied_by_a_known_supplier
FROM   products
WHERE  product_id NOT IN (SELECT supplier_id FROM products);
```

<sub><b>Result</b></sub>

```text
+-------------------------------------------+
| products_not_supplied_by_a_known_supplier |
+-------------------------------------------+
|                                         0 |
+-------------------------------------------+
1 row in set
```

`supplier_id` contains NULLs. `x NOT IN (1, 2, NULL)` expands to `x <> 1 AND x <> 2 AND x <> NULL`. That last term is UNKNOWN, so the whole `AND` chain is UNKNOWN or FALSE — **never TRUE**. The query can only ever return nothing.

**NOT EXISTS gives the real answer**

```sql
SELECT COUNT(*) AS with_not_exists
FROM   products AS p
WHERE  NOT EXISTS (SELECT 1 FROM products s WHERE s.supplier_id = p.product_id);
```

<sub><b>Result</b></sub>

```text
+-----------------+
| with_not_exists |
+-----------------+
|               6 |
+-----------------+
1 row in set
```

**NOT IN also works — if you remove the NULLs yourself**

```sql
SELECT COUNT(*) AS not_in_with_null_filter
FROM   products
WHERE  product_id NOT IN (SELECT supplier_id FROM products WHERE supplier_id IS NOT NULL);
```

<sub><b>Result</b></sub>

```text
+-------------------------+
| not_in_with_null_filter |
+-------------------------+
|                       6 |
+-------------------------+
1 row in set
```

> [!IMPORTANT]
> **`NOT IN` + a nullable subquery = zero rows, silently.** Use `NOT EXISTS`, or add `WHERE col IS NOT NULL` to the subquery. This is one of the three or four most common SQL bugs in production, and it is a favourite interview question.

### `ANY` and `ALL`

**Dearer than every book**

```sql
SELECT name, price
FROM   products
WHERE  price > ALL (SELECT price FROM products WHERE category = 'books')
ORDER  BY price
LIMIT  4;
```

<sub><b>Result</b></sub>

```text
+-----------------+---------+
| name            | price   |
+-----------------+---------+
| Desk Lamp       | 1299.00 |
| Building Blocks | 1499.00 |
| Cotton Bedsheet | 1799.00 |
| USB-C Hub       | 1899.00 |
+-----------------+---------+
4 rows in set
```

**Dearer than at least one book**

```sql
SELECT name, price
FROM   products
WHERE  price > ANY (SELECT price FROM products WHERE category = 'books')
ORDER  BY price
LIMIT  4;
```

<sub><b>Result</b></sub>

```text
+------------------+--------+
| name             | price  |
+------------------+--------+
| Clean Code       | 450.00 |
| Water Bottle     | 699.00 |
| Wooden Puzzle    | 699.00 |
| Resistance Bands | 899.00 |
+------------------+--------+
4 rows in set
```

`> ALL` is the same as `> (SELECT MAX(...))`, and `> ANY` is `> (SELECT MIN(...))`. The `MAX`/`MIN` form is often clearer to read, and it also runs on SQLite, which has neither `ANY` nor `ALL`:

**The MAX form gives the same rows as > ALL**

```sql
SELECT name, price
FROM   products
WHERE  price > (SELECT MAX(price) FROM products WHERE category = 'books')   -- = > ALL
ORDER  BY price
LIMIT  4;
```

<sub><b>Result</b></sub>

```text
+-----------------+---------+
| name            | price   |
+-----------------+---------+
| Desk Lamp       | 1299.00 |
| Building Blocks | 1499.00 |
| Cotton Bedsheet | 1799.00 |
| USB-C Hub       | 1899.00 |
+-----------------+---------+
4 rows in set
```

> [!NOTE]
> One subtlety the `MAX`/`MIN` form changes: if the subquery returns **no rows**, `> ALL` is TRUE (vacuously true — it beats every one of nothing) while `> (SELECT MAX(...))` is NULL and the row is dropped. `IN` is exactly `= ANY`, and `NOT IN` is `<> ALL` — which is another way to see why a NULL in the list poisons it.

## 4. Correlated subqueries

An **uncorrelated** subquery can be run on its own — it does not mention the outer query. A **correlated** one references a column from the outer row, so conceptually it runs once per outer row.

**Each product compared with its own category's average**

```sql
SELECT p.name, p.category, p.price,
       (SELECT ROUND(AVG(p2.price), 2)
        FROM   products p2
        WHERE  p2.category = p.category) AS category_avg      -- correlated: uses p.category
FROM   products AS p
ORDER  BY p.category, p.price DESC
LIMIT  8;
```

<sub><b>Result</b></sub>

```text
+-----------------------------+-------------+---------+--------------+
| name                        | category    | price   | category_avg |
+-----------------------------+-------------+---------+--------------+
| Deep Learning               | books       | 1250.00 |       699.67 |
| Clean Code                  | books       |  450.00 |       699.67 |
| SQL Puzzles                 | books       |  399.00 |       699.67 |
| Noise Cancelling Headphones | electronics | 7999.00 |      4832.33 |
| Mechanical Keyboard         | electronics | 4599.00 |      4832.33 |
| USB-C Hub                   | electronics | 1899.00 |      4832.33 |
| Cotton Bedsheet             | home        | 1799.00 |      1149.00 |
| Desk Lamp                   | home        | 1299.00 |      1149.00 |
+-----------------------------+-------------+---------+--------------+
8 rows in set
```

<p align="center"><img src="../images/16-subqueries-2.png" alt="A correlated subquery is re-evaluated with each outer row's values substituted in. Written naively, that is n executions" width="723"></p>

<sub>A correlated subquery is re-evaluated with each outer row's values substituted in. Written naively, that is n executions.</sub>

> [!WARNING]
> Correlated subqueries are the classic performance trap: a table scan **per row** is O(n²). Modern planners often rewrite them into a join or a hash aggregate, but not always — and never when the subquery is complicated. Chapter 20's window functions do the same job in one pass.

**A preview of the better tool**

```sql
-- The same answer, computed once rather than once per row (chapter 20's way).
SELECT name, category, price,
       ROUND(AVG(price) OVER (PARTITION BY category), 2) AS category_avg
FROM   products
ORDER  BY category, price DESC
LIMIT  8;
```

<sub><b>Result</b></sub>

```text
+-----------------------------+-------------+---------+--------------+
| name                        | category    | price   | category_avg |
+-----------------------------+-------------+---------+--------------+
| Deep Learning               | books       | 1250.00 |       699.67 |
| Clean Code                  | books       |  450.00 |       699.67 |
| SQL Puzzles                 | books       |  399.00 |       699.67 |
| Noise Cancelling Headphones | electronics | 7999.00 |      4832.33 |
| Mechanical Keyboard         | electronics | 4599.00 |      4832.33 |
| USB-C Hub                   | electronics | 1899.00 |      4832.33 |
| Cotton Bedsheet             | home        | 1799.00 |      1149.00 |
| Desk Lamp                   | home        | 1299.00 |      1149.00 |
+-----------------------------+-------------+---------+--------------+
8 rows in set
```

### Correlated subqueries in UPDATE and DELETE

**A subquery choosing which rows to update (undone after the example)**

```sql
UPDATE products
SET    price = price * 1.1
WHERE  product_id IN (SELECT i.product_id
                      FROM   order_items i
                      GROUP BY i.product_id
                      HAVING SUM(i.quantity) > 15);
SELECT product_id, name, price
FROM   products
WHERE  product_id IN (SELECT i.product_id FROM order_items i
                      GROUP BY i.product_id HAVING SUM(i.quantity) > 15);
```

<sub><b>Result</b></sub>

```text
Query OK, 6 rows affected

+------------+-----------------------------+---------+
| product_id | name                        | price   |
+------------+-----------------------------+---------+
|          2 | SQL Puzzles                 |  438.90 |
|          3 | Deep Learning               | 1375.00 |
|          4 | Noise Cancelling Headphones | 8798.90 |
|          5 | Mechanical Keyboard         | 5058.90 |
|          9 | Cotton Bedsheet             | 1978.90 |
|         12 | Yoga Mat                    | 1318.90 |
+------------+-----------------------------+---------+
6 rows in set
```

### MySQL error 1093: updating a table you are also reading

**A classic MySQL refusal**

```sql
UPDATE products
SET    price = price * 0.9
WHERE  price > (SELECT AVG(price) FROM products);      -- cheaper than average? reprice the rest
```

<sub><b>Result</b></sub>

```text
ERROR 1093: You can't specify target table 'products' for update in FROM clause
```

MySQL will not let an `UPDATE` or `DELETE` read the **same** table in a subquery of its `WHERE` — the answer could change while rows are being modified. PostgreSQL allows it. The MySQL workaround is to make the subquery a derived table, which MySQL computes **before** the update starts:

**Wrap it in a derived table and MySQL accepts it**

```sql
UPDATE products
SET    price = price * 0.9
WHERE  price > (SELECT avg_price
                FROM  (SELECT AVG(price) AS avg_price FROM products) AS frozen);
SELECT name, price FROM products ORDER BY price DESC LIMIT 5;
```

<sub><b>Result</b></sub>

```text
Query OK, 4 rows affected
Warning (Code 1265): Data truncated for column 'avg_price' at row 1

+-----------------------------+---------+
| name                        | price   |
+-----------------------------+---------+
| Noise Cancelling Headphones | 7199.10 |
| Mechanical Keyboard         | 4139.10 |
| USB-C Hub                   | 1709.10 |
| Cotton Bedsheet             | 1619.10 |
| Building Blocks             | 1499.00 |
+-----------------------------+---------+
5 rows in set
```

#### ✗ `NOT IN` on a nullable column

**Wrong**

```sql
WHERE id NOT IN
  (SELECT supplier_id FROM products)
```

**Right**

```sql
WHERE NOT EXISTS (
  SELECT 1 FROM products s
  WHERE s.supplier_id = p.product_id)
```

One NULL in the subquery makes the result empty, always, with no error.

#### ✗ A scalar subquery that can return two rows

**Wrong**

```sql
SELECT (SELECT name FROM products
        WHERE category = p.category)
FROM ...
```

**Right**

```sql
SELECT (SELECT name FROM products
        WHERE category = p.category
        ORDER BY price DESC LIMIT 1)
FROM ...
```

"Subquery returned more than 1 row" — at runtime, on production data, long after the query worked in testing. Always bound a scalar subquery with `LIMIT 1` and an explicit `ORDER BY`.

#### ✗ A correlated subquery where a join would do

**Wrong**

```sql
SELECT c.name,
  (SELECT COUNT(*) FROM orders o
   WHERE o.customer_id = c.customer_id)
FROM customers c;
```

**Right**

```sql
SELECT c.name, COUNT(o.order_id)
FROM customers c
LEFT JOIN orders o
  ON o.customer_id = c.customer_id
GROUP BY c.customer_id, c.name;
```

Both are correct. The join version computes all the counts in one pass; the correlated version may run one query per customer. On 20 customers nobody cares; on 20 million it matters enormously.

#### ✗ Forgetting the derived table's alias

**Wrong**

```sql
SELECT * FROM (SELECT 1);
```

**Right**

```sql
SELECT * FROM (SELECT 1) AS t;
```

MySQL error 1248: *Every derived table must have its own alias*. PostgreSQL requires it too (before version 16).

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `EASY` What does this return and why?

```sql
SELECT name FROM products
WHERE price = (SELECT MAX(price) FROM products);
```

**Q2.** `EASY` Is this correlated or uncorrelated?

```sql
SELECT o.order_id
FROM   orders o
WHERE  o.order_date > (SELECT MIN(order_date) FROM orders);
```

**Q3.** `CODE` Write a query listing products whose price is above their category's average.

**Q4.** `MEDIUM` Why is `EXISTS` usually preferred over `IN` for a subquery on a large table?

### Interview Corner: What interviewers ask

**Q: Difference between a correlated and an uncorrelated subquery?**

**A:** An uncorrelated subquery is independent and evaluated once; a correlated one references the outer row and is logically evaluated per row. Correlated subqueries are often rewritten by the planner into joins, but they are the usual suspect when a query is unexpectedly slow.

**Q: `IN` vs `EXISTS` vs `JOIN`?**

**A:** `IN` and `EXISTS` test existence and never duplicate rows; a join can multiply them. Use `EXISTS` for existence, a join when you need columns from the other table, and `NOT EXISTS` rather than `NOT IN` whenever NULLs are possible.

**Q: Why does `NOT IN` sometimes return no rows?**

**A:** Because a NULL in the subquery's values makes every comparison UNKNOWN, so the negated condition is never TRUE. Use `NOT EXISTS`, or filter the NULLs out of the subquery.

**Q: Where can a subquery appear?**

**A:** `SELECT` (scalar), `FROM` (derived table), `WHERE`/`HAVING` (predicate), `JOIN` (as a table), and in `INSERT`, `UPDATE` and `DELETE`. Some engines also allow them in `ORDER BY` and `GROUP BY`.

### Cheat Sheet: Revise this in 60 seconds

- **In `SELECT`** — scalar — exactly one row, one column, else error/NULL
- **In `FROM`** — derived table — needs an alias
- **In `WHERE`** — `IN`, `EXISTS`, `ANY`, `ALL`, or a scalar comparison
- **`IN` = `= ANY`** — `> ALL` = `> MAX`, `> ANY` = `> MIN`
- **`NOT IN` + NULL** — returns nothing — use `NOT EXISTS`
- **`EXISTS`** — stops at the first match; `SELECT 1` by convention
- **Correlated** — mentions the outer row; conceptually runs per row
- **Scalar subquery** — bound it with `ORDER BY ... LIMIT 1`
- **Faster alternative** — pre-aggregate + join, or a window function

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

The most expensive product. The subquery is uncorrelated — it is computed once and the result is used as a constant. If two products tied at the maximum, both would be returned.

<sub><b>Result</b></sub>

```text
+-----------------------------+
| name                        |
+-----------------------------+
| Noise Cancelling Headphones |
+-----------------------------+
1 row in set
```

</details>

<details><summary><b>Q2</b> answer</summary>

Uncorrelated — the subquery never mentions `o`. It runs once. A correlated version would be `WHERE o.order_date > (SELECT MIN(order_date) FROM orders o2 WHERE o2.customer_id = o.customer_id)` — each order compared with *its own customer's* first order.

<sub><b>Result</b></sub>

```text
+----------+
| order_id |
+----------+
|     1000 |
|     1001 |
|     1002 |
|     1003 |
|     1004 |
|     1005 |
|     1006 |
|     1007 |
|     1009 |
|     1010 |
|     1011 |
|     1012 |
+----------+
... 47 more rows
59 rows in set
```

</details>

<details><summary><b>Q3</b> answer</summary>

```sql
SELECT   p.name, p.category, p.price,
         ROUND((SELECT AVG(price) FROM products p2
                WHERE p2.category = p.category), 2) AS cat_avg
FROM     products AS p
WHERE    p.price > (SELECT AVG(price) FROM products p2
                    WHERE p2.category = p.category)
ORDER BY p.category;
```

<sub><b>Result</b></sub>

```text
+-----------------------------+-------------+---------+---------+
| name                        | category    | price   | cat_avg |
+-----------------------------+-------------+---------+---------+
| Deep Learning               | books       | 1250.00 |  699.67 |
| Noise Cancelling Headphones | electronics | 7999.00 | 4832.33 |
| Desk Lamp                   | home        | 1299.00 | 1149.00 |
| Cotton Bedsheet             | home        | 1799.00 | 1149.00 |
| Yoga Mat                    | sports      | 1199.00 |  932.33 |
| Building Blocks             | toys        | 1499.00 | 1099.00 |
+-----------------------------+-------------+---------+---------+
6 rows in set
```

</details>

<details><summary><b>Q4</b> answer</summary>

`EXISTS` can stop at the first matching row and is immune to the NULL problem in its negated form. `IN` may have to materialise the whole value list first. Planners often converge on the same plan, but `EXISTS` is the safer thing to write.

</details>

---

[← 15 Join Pitfalls: Fan-Out and Duplicates](15-join-pitfalls-fan-out-and-duplicates.md) · [Contents](../README.md) · [17 Common Table Expressions →](17-common-table-expressions.md)
