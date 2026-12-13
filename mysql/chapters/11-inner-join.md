# 11 INNER JOIN

<sub>Level 3 · Joining Tables · [Contents](../README.md)</sub>

An inner join pairs each row of one table with the matching rows of another and keeps only the pairs that matched. It is how a schema diagram turns into a query.

**In this chapter you will learn**

- The `JOIN ... ON` syntax and what the `ON` condition really does
- Table aliases, and qualifying columns that exist in both tables
- Joining three or more tables
- `USING`, natural joins, and the old comma syntax — which to use and which to avoid

## 1. Pairing rows

`orders` knows a `customer_id`, not a customer *name*. The name lives in `customers`. A join fetches it.

<p align="center"><img src="../images/11-inner-join-1.png" alt="Green lines are matches. Order 99's customer does not exist and the customers 9 and 3 have no order here — an INNER JOIN" width="723"></p>

<sub>Green lines are matches. Order 99's customer does not exist and the customers 9 and 3 have no order here — an INNER JOIN keeps only the matched (blue) rows and drops every red one from **both** sides.</sub>

**Your first join**

```sql
SELECT o.order_id, o.order_date, o.status,
       c.name, c.city
FROM   orders    AS o
JOIN   customers AS c ON c.customer_id = o.customer_id
ORDER  BY o.order_id
LIMIT  6;
```

<sub><b>Result</b></sub>

```text
+----------+------------+-----------+---------------+---------+
| order_id | order_date | status    | name          | city    |
+----------+------------+-----------+---------------+---------+
|     1000 | 2024-01-06 | pending   | Priya Nair    | Chennai |
|     1001 | 2024-01-24 | completed | Quentin Blake | Paris   |
|     1002 | 2024-01-23 | pending   | Gopal Iyer    | Chennai |
|     1003 | 2024-01-25 | completed | Elena Rossi   | Milan   |
|     1004 | 2024-01-08 | completed | Nadia Haddad  | Cairo   |
|     1005 | 2024-01-12 | completed | Gopal Iyer    | Chennai |
+----------+------------+-----------+---------------+---------+
6 rows in set
```

| Code | What MySQL does |
|---|---|
| `FROM orders AS o` | the first (left) table, aliased `o`. |
| `JOIN customers AS c` | the second (right) table, aliased `c`. `JOIN` alone means `INNER JOIN`. |
| `ON c.customer_id = o.customer_id` | the **join condition**: for every pair of rows, is this TRUE? Here it is foreign key = primary key, read straight off the schema diagram. |
| `SELECT o.order_id, ..., c.name` | pick columns from either table; qualify them with the alias so the reader knows where each one came from. |

> [!IMPORTANT]
> An inner join keeps a row **only if the `ON` condition is TRUE for some pair**. Rows with no partner disappear — from both tables, silently. That silence is the source of most join bugs, and chapter 12 is the cure.

### Aliases are not optional in practice

Both tables have a column called `customer_id`. Without a qualifier the engine cannot tell which you mean:

**Ambiguous column**

```sql
SELECT customer_id FROM orders JOIN customers ON customers.customer_id = orders.customer_id;
```

<sub><b>Result</b></sub>

```text
ERROR 1052: Column 'customer_id' in field list is ambiguous
```

> [!TIP]
> Give every table a short alias (`o`, `c`, `i`, `p`) and qualify **every** column, even the unambiguous ones. It costs two characters and it means your query still reads correctly when someone adds a column to one of the tables next year.

## 2. Joining three tables

Joins chain. Each new `JOIN` takes everything built so far and pairs it with one more table.

<p align="center"><img src="../images/11-inner-join-2.png" alt="Two hops: orders → order_items → products. The query below walks exactly this path." width="723"></p>

<sub>Two hops: orders → order_items → products. The query below walks exactly this path.</sub>

**One order, its lines, and the product behind each line**

```sql
SELECT o.order_id,
       o.order_date,
       p.name      AS product,
       i.quantity,
       i.unit_price,
       ROUND(i.quantity * i.unit_price * (1 - i.discount), 2) AS line_total
FROM   orders      AS o
JOIN   order_items AS i ON i.order_id   = o.order_id
JOIN   products    AS p ON p.product_id = i.product_id
WHERE  o.order_id = 1005
ORDER  BY p.name;
```

<sub><b>Result</b></sub>

```text
+----------+------------+--------------+----------+------------+------------+
| order_id | order_date | product      | quantity | unit_price | line_total |
+----------+------------+--------------+----------+------------+------------+
|     1005 | 2024-01-12 | USB-C Hub    |        3 |    1899.00 |    4557.60 |
|     1005 | 2024-01-12 | Water Bottle |        1 |     699.00 |     699.00 |
+----------+------------+--------------+----------+------------+------------+
2 rows in set
```

<p align="center"><img src="../images/11-inner-join-3.png" alt="Note the row count grew at the first join — one order has many lines. That is fan-out, and chapter 15 is about what it d" width="723"></p>

<sub>Note the row count **grew** at the first join — one order has many lines. That is fan-out, and chapter 15 is about what it does to a `SUM`.</sub>

> [!NOTE]
> The join order you *write* is not the order the engine *executes*. The planner is free to start with `products` if that is cheaper. Write joins in the order that reads best — following the schema — and let the planner worry about speed.

**The shape of nine out of ten analytics queries**

```sql
SELECT   c.name        AS customer,
         c.city,
         COUNT(DISTINCT o.order_id) AS orders,
         SUM(i.quantity)            AS units,
         ROUND(SUM(i.quantity * i.unit_price * (1 - i.discount)), 2) AS revenue
FROM     customers   AS c
JOIN     orders      AS o ON o.customer_id = c.customer_id
JOIN     order_items AS i ON i.order_id    = o.order_id
WHERE    o.status = 'completed'
GROUP BY c.customer_id, c.name, c.city
ORDER BY revenue DESC
LIMIT    6;
```

<sub><b>Result</b></sub>

```text
+---------------+-----------+--------+-------+----------+
| customer      | city      | orders | units | revenue  |
+---------------+-----------+--------+-------+----------+
| Gopal Iyer    | Chennai   |      6 |    16 | 42361.70 |
| Quentin Blake | Paris     |      5 |    12 | 26355.35 |
| Divya Menon   | Kochi     |      3 |    10 | 25660.50 |
| Anushka Rao   | Chennai   |      1 |     7 | 25533.60 |
| Elena Rossi   | Milan     |      5 |     9 | 22817.15 |
| Chen Wei      | Singapore |      2 |    11 | 21631.80 |
+---------------+-----------+--------+-------+----------+
6 rows in set
```

Join down to the grain you need, filter, group back up. Notice `COUNT(DISTINCT o.order_id)` — after joining to `order_items` there is one row per *line*, so a plain `COUNT(*)` would count lines and call them orders.

## 3. ON, USING, NATURAL and the comma

| Syntax | Example | Verdict |
|---|---|---|
| `JOIN ... ON` | `JOIN c ON c.customer_id = o.customer_id` | **Use this.** Explicit, works for any condition, survives renamed columns. |
| `JOIN ... USING` | `JOIN customers USING (customer_id)` | Fine when the columns have the same name. Returns *one* merged column, not two. |
| `NATURAL JOIN` | `FROM orders NATURAL JOIN customers` | **Avoid.** Joins on every same-named column automatically — add a `created_at` to both tables and the query silently changes meaning. |
| `FROM a, b WHERE ...` | `FROM orders o, customers c WHERE c.customer_id = o.customer_id` | Old style. Works, but forget the `WHERE` and you get a cross join of everything. |

**USING — note customer_id appears once and needs no qualifier**

```sql
SELECT order_id, customer_id, name
FROM   orders
JOIN   customers USING (customer_id)
ORDER  BY order_id
LIMIT  3;
```

<sub><b>Result</b></sub>

```text
+----------+-------------+---------------+
| order_id | customer_id | name          |
+----------+-------------+---------------+
|     1000 |          16 | Priya Nair    |
|     1001 |          17 | Quentin Blake |
|     1002 |           7 | Gopal Iyer    |
+----------+-------------+---------------+
3 rows in set
```

> [!WARNING]
> `NATURAL JOIN` is the only SQL feature this book tells you never to use. It depends on column *names* rather than on anything you wrote, so a schema change in a table you have never opened can quietly change your results.

## 4. Filtering: ON versus WHERE

For an **inner** join, a condition means the same thing in `ON` and in `WHERE` — the planner even rewrites one into the other. For an **outer** join they are completely different, which is chapter 12's biggest idea. Start the habit now:

- Put the **relationship** in `ON` — how the two tables connect.
- Put the **filter** in `WHERE` — which rows of the result you want.

```sql
SELECT COUNT(*) AS condition_in_on
FROM   orders o JOIN customers c
       ON c.customer_id = o.customer_id AND c.country = 'India';
```

<sub><b>Result</b></sub>

```text
+-----------------+
| condition_in_on |
+-----------------+
|              19 |
+-----------------+
1 row in set
```

**Identical for an inner join — remember this is *not* true for LEFT JOIN**

```sql
SELECT COUNT(*) AS condition_in_where
FROM   orders o JOIN customers c ON c.customer_id = o.customer_id
WHERE  c.country = 'India';
```

<sub><b>Result</b></sub>

```text
+--------------------+
| condition_in_where |
+--------------------+
|                 19 |
+--------------------+
1 row in set
```

#### ✗ Forgetting the ON condition

**Wrong**

```sql
SELECT *
FROM   orders, customers;
```

**Right**

```sql
SELECT *
FROM   orders o
JOIN   customers c
  ON c.customer_id = o.customer_id;
```

The first is a cross join: 60 × 20 = 1,200 rows of nonsense. With the `JOIN ... ON` syntax the engine reminds you; with a comma it does not.

#### ✗ Joining on the wrong column

**Wrong**

```sql
ON c.customer_id = o.order_id
```

**Right**

```sql
ON c.customer_id = o.customer_id
```

Both are integers, so there is no error — just a plausible-looking result built from unrelated rows. Always read a join condition as *foreign key = primary key*.

#### ✗ Counting rows after a one-to-many join

**Wrong**

```sql
SELECT c.name, COUNT(*) AS orders
FROM customers c
JOIN orders o ON ...
JOIN order_items i ON ...
GROUP BY c.name;
```

**Right**

```sql
SELECT c.name,
       COUNT(DISTINCT o.order_id) AS orders
FROM customers c
JOIN orders o ON ...
JOIN order_items i ON ...
GROUP BY c.name;
```

After the second join there is one row per *line*. `COUNT(*)` counts lines. Chapter 15.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `EASY` How many rows does this return?

```sql
SELECT COUNT(*) AS n FROM orders o JOIN customers c ON c.customer_id = o.customer_id;
```

**Q2.** `MEDIUM` And this one?

```sql
SELECT COUNT(*) AS n FROM customers c JOIN orders o ON o.customer_id = c.customer_id;
```

**Q3.** `CODE` Write a query listing each review with the product name and the reviewer's name.

**Q4.** `TRICKY` Why is `NATURAL JOIN orders customers` dangerous in the `shop` database specifically?

### Interview Corner: What interviewers ask

**Q: What is an inner join?**

**A:** A join that returns only the row pairs where the `ON` condition is TRUE. Rows on either side with no match are dropped.

**Q: Does join order affect the result or the speed?**

**A:** Not the result for inner joins — they are commutative and associative. It can affect speed, but modern planners reorder joins themselves based on statistics, so write what reads clearly. (Outer joins are *not* freely reorderable.)

**Q: `ON` versus `WHERE` in a join?**

**A:** For an inner join they are equivalent. For an outer join, `ON` decides which rows *pair up* while still keeping the unmatched ones; `WHERE` filters the result afterwards and will throw the unmatched rows away — which turns a LEFT JOIN back into an inner join.

**Q: How do you join three tables?**

**A:** Chain the joins, each `ON` connecting the new table to something already in the query. Think of it as walking the schema diagram one edge at a time, and watch the row count at each hop.

### Cheat Sheet: Revise this in 60 seconds

- **Inner join** — `FROM a JOIN b ON b.fk = a.pk` — matched pairs only
- **`JOIN` alone** — means `INNER JOIN`
- **Alias everything** — `FROM orders o JOIN customers c` and qualify every column
- **Three tables** — chain the joins; each ON links to what is already there
- **`USING (col)`** — same-named columns; merges them into one output column
- **`NATURAL JOIN`** — never
- **Comma join** — old style; forget the WHERE and you get a cross join
- **FK = PK join** — never changes the child table's row count
- **After a 1 : N join** — `COUNT(DISTINCT parent_id)`, not `COUNT(*)`

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

60 — exactly the number of orders. Every order has exactly one customer (the foreign key guarantees it exists; the primary key guarantees there is only one), so a join on FK = PK never changes the left table's row count.

<sub><b>Result</b></sub>

```text
+----+
| n  |
+----+
| 60 |
+----+
1 row in set
```

</details>

<details><summary><b>Q2</b> answer</summary>

Also 60. An inner join is symmetric — swapping the two tables gives the same rows in a possibly different order. (That is *not* true for `LEFT JOIN`.)

<sub><b>Result</b></sub>

```text
+----+
| n  |
+----+
| 60 |
+----+
1 row in set
```

</details>

<details><summary><b>Q3</b> answer</summary>

```sql
SELECT   r.review_id, p.name AS product, c.name AS reviewer,
         r.rating, r.review_date
FROM     reviews   AS r
JOIN     products  AS p ON p.product_id  = r.product_id
JOIN     customers AS c ON c.customer_id = r.customer_id
ORDER BY r.review_date DESC
LIMIT    6;
```

<sub><b>Result</b></sub>

```text
+-----------+---------------+--------------+--------+-------------+
| review_id | product       | reviewer     | rating | review_date |
+-----------+---------------+--------------+--------+-------------+
|      9031 | Deep Learning | Karan Shah   |      4 | 2024-06-26  |
|      9039 | SQL Puzzles   | Julia Mendes |   NULL | 2024-06-22  |
|      9008 | SQL Puzzles   | Omar Yusuf   |      5 | 2024-06-22  |
|      9005 | Yoga Mat      | Nadia Haddad |      4 | 2024-06-18  |
|      9036 | Wooden Puzzle | Chen Wei     |      3 | 2024-06-18  |
|      9024 | Water Bottle  | Gopal Iyer   |      5 | 2024-06-16  |
+-----------+---------------+--------------+--------+-------------+
6 rows in set
```

</details>

<details><summary><b>Q4</b> answer</summary>

Because both tables would be matched on every identically-named column. Today that is only `customer_id`. The moment someone adds `created_at` or `city` to both, the join also requires those to be equal and most rows vanish — with no error and no clue in the query text.

</details>

---

[← 10 HAVING and Advanced Grouping](10-having-and-advanced-grouping.md) · [Contents](../README.md) · [12 LEFT, RIGHT and FULL JOIN →](12-left-right-and-full-join.md)
