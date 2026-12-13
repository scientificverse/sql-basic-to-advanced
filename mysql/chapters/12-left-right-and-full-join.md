# 12 LEFT, RIGHT and FULL JOIN

<sub>Level 3 · Joining Tables · [Contents](../README.md)</sub>

Inner joins answer "what matched?". Outer joins answer the far more interesting question: "**what did not?**" — customers who never bought, products never sold, orders never paid.

**In this chapter you will learn**

- `LEFT JOIN`: keep every left row, NULL-fill the rest
- Why a condition in `WHERE` secretly cancels a LEFT JOIN
- The anti-join pattern: `LEFT JOIN ... WHERE right IS NULL`
- `RIGHT JOIN`, and `FULL OUTER JOIN` — which MySQL does not have — built by hand

## 1. LEFT JOIN keeps everything on the left

<p align="center"><img src="../images/12-left-right-and-full-join-1.png" alt="customers LEFT JOIN orders: matched customers pair up (blue). Customers 19 and 20 never ordered — a LEFT JOIN keeps them" width="723"></p>

<sub>`customers LEFT JOIN orders`: matched customers pair up (blue). Customers 19 and 20 never ordered — a LEFT JOIN keeps them anyway (orange) and fills every `orders` column with NULL. An inner join would have deleted them.</sub>

**Customers 19 and 20 appear with NULLs where their order should be**

```sql
SELECT c.customer_id, c.name, o.order_id, o.order_date, o.status
FROM   customers AS c
LEFT JOIN orders AS o ON o.customer_id = c.customer_id
WHERE  c.customer_id IN (1, 19, 20)
ORDER  BY c.customer_id, o.order_id;
```

<sub><b>Result</b></sub>

```text
+-------------+-------------+----------+------------+-----------+
| customer_id | name        | order_id | order_date | status    |
+-------------+-------------+----------+------------+-----------+
|           1 | Anushka Rao |     1035 | 2024-04-24 | completed |
|          19 | Sam Olsen   |     NULL | NULL       | NULL      |
|          20 | Tara Devi   |     NULL | NULL       | NULL      |
+-------------+-------------+----------+------------+-----------+
3 rows in set
```

> [!IMPORTANT]
> `LEFT JOIN` = "every row of the left table, plus whatever matched on the right, or NULLs if nothing did". The left table's row count is a **floor**: the result can only be bigger (if a left row matches several right rows), never smaller.

**Three counts worth understanding**

```sql
SELECT (SELECT COUNT(*) FROM customers)                            AS customers,
       (SELECT COUNT(*) FROM customers c JOIN orders o
               ON o.customer_id = c.customer_id)                   AS inner_join_rows,
       (SELECT COUNT(*) FROM customers c LEFT JOIN orders o
               ON o.customer_id = c.customer_id)                   AS left_join_rows;
```

<sub><b>Result</b></sub>

```text
+-----------+-----------------+----------------+
| customers | inner_join_rows | left_join_rows |
+-----------+-----------------+----------------+
|        20 |              60 |             64 |
+-----------+-----------------+----------------+
1 row in set
```

The inner join gives 60 — one row per order. The left join gives 64: the same 60, plus one NULL-filled row for each of the four customers who have never ordered.

## 2. The trap: a WHERE on the right table

This is the single most common outer-join bug, and it is invisible.

**A LEFT JOIN that is secretly an INNER JOIN**

```sql
SELECT COUNT(*) AS rows_returned
FROM   customers AS c
LEFT JOIN orders AS o ON o.customer_id = c.customer_id
WHERE  o.status = 'completed';
```

<sub><b>Result</b></sub>

```text
+---------------+
| rows_returned |
+---------------+
|            44 |
+---------------+
1 row in set
```

The NULL-filled rows have `o.status = NULL`. `NULL = 'completed'` is UNKNOWN, so `WHERE` drops them — every row the LEFT JOIN worked to keep is thrown away one clause later. The result is exactly an inner join.

**The fix: move the condition into ON**

```sql
SELECT COUNT(*) AS rows_returned
FROM   customers AS c
LEFT JOIN orders AS o
       ON o.customer_id = c.customer_id
      AND o.status = 'completed';
```

<sub><b>Result</b></sub>

```text
+---------------+
| rows_returned |
+---------------+
|            48 |
+---------------+
1 row in set
```

| Clause | When it runs | Effect on a LEFT JOIN |
|---|---|---|
| `ON` | while rows are being paired | decides what counts as a match; unmatched left rows are still kept |
| `WHERE` | after the join is built | filters the finished rows — the NULL-filled rows fail and **vanish** |

<sub>For an inner join these are interchangeable. For an outer join they are two different questions.</sub>

> [!TIP]
> Rule of thumb: in an outer join, a condition **about the right-hand table** belongs in `ON`. A condition about the left-hand table belongs in `WHERE`. The exception is `IS NULL`, which is the anti-join below.

**Every customer, including the zeros**

```sql
SELECT   c.customer_id, c.name,
         COUNT(o.order_id) AS completed_orders
FROM     customers AS c
LEFT JOIN orders  AS o
       ON o.customer_id = c.customer_id
      AND o.status      = 'completed'
GROUP BY c.customer_id, c.name
ORDER BY completed_orders, c.customer_id
LIMIT    8;
```

<sub><b>Result</b></sub>

```text
+-------------+--------------+------------------+
| customer_id | name         | completed_orders |
+-------------+--------------+------------------+
|          10 | Julia Mendes |                0 |
|          11 | Karan Shah   |                0 |
|          19 | Sam Olsen    |                0 |
|          20 | Tara Devi    |                0 |
|           1 | Anushka Rao  |                1 |
|          15 | Omar Yusuf   |                1 |
|          18 | Riya Kapoor  |                1 |
|           2 | Ben Carter   |                2 |
+-------------+--------------+------------------+
8 rows in set
```

> [!NOTE]
> `COUNT(o.order_id)` gives 0 for the unmatched customers because `COUNT(column)` ignores NULL. `COUNT(*)` would have given **1** for them — it counts the NULL-filled row. That one character is the difference between a correct report and a wrong one.

## 3. Anti-joins: finding what is missing

Keep every left row, then keep only the ones where the right side came back NULL. That is an **anti-join**, and it answers every "who hasn't...?" question.

**Customers who have never ordered anything**

```sql
SELECT c.customer_id, c.name, c.country, c.signup_date
FROM   customers AS c
LEFT JOIN orders AS o ON o.customer_id = c.customer_id
WHERE  o.order_id IS NULL
ORDER  BY c.customer_id;
```

<sub><b>Result</b></sub>

```text
+-------------+--------------+----------+-------------+
| customer_id | name         | country  | signup_date |
+-------------+--------------+----------+-------------+
|          10 | Julia Mendes | Portugal | 2023-06-30  |
|          11 | Karan Shah   | India    | 2023-07-15  |
|          19 | Sam Olsen    | Norway   | 2024-01-09  |
|          20 | Tara Devi    | India    | 2024-02-21  |
+-------------+--------------+----------+-------------+
4 rows in set
```

**Products nobody has ever bought**

```sql
SELECT p.product_id, p.name, p.category, p.launch_date
FROM   products AS p
LEFT JOIN order_items AS i ON i.product_id = p.product_id
WHERE  i.order_item_id IS NULL;
```

<sub><b>Result</b></sub>

```text
+------------+------------------+----------+-------------+
| product_id | name             | category | launch_date |
+------------+------------------+----------+-------------+
|         14 | Resistance Bands | sports   | 2024-03-01  |
+------------+------------------+----------+-------------+
1 row in set
```

**Completed orders with no payment — money that was never collected**

```sql
SELECT o.order_id, o.order_date, o.status, o.channel
FROM   orders AS o
LEFT JOIN payments AS p ON p.order_id = o.order_id
WHERE  p.payment_id IS NULL
  AND  o.status = 'completed'
ORDER  BY o.order_date;
```

<sub><b>Result</b></sub>

```text
+----------+------------+-----------+---------+
| order_id | order_date | status    | channel |
+----------+------------+-----------+---------+
|     1008 | 2024-01-04 | completed | mobile  |
|     1016 | 2024-02-29 | completed | web     |
|     1043 | 2024-05-08 | completed | web     |
|     1048 | 2024-05-08 | completed | mobile  |
|     1042 | 2024-05-27 | completed | mobile  |
|     1057 | 2024-06-09 | completed | web     |
+----------+------------+-----------+---------+
6 rows in set
```

> [!IMPORTANT]
> Always test `IS NULL` on a column that **cannot** be NULL in the right table — its primary key. If you test a nullable column (`WHERE p.method IS NULL`) you cannot tell "no matching row" from "matched, but that column was empty".

### Three ways to write an anti-join

| Pattern | Written | Notes |
|---|---|---|
| LEFT JOIN + IS NULL | `LEFT JOIN b ON ... WHERE b.pk IS NULL` | Explicit, fast, works everywhere. The default choice. |
| `NOT EXISTS` | `WHERE NOT EXISTS (SELECT 1 FROM b WHERE ...)` | Reads closest to the English. Immune to NULL traps. Usually the same plan. |
| `NOT IN` | `WHERE a.id NOT IN (SELECT id FROM b)` | **Dangerous** — returns nothing if the subquery yields any NULL. |

**Same answer, two spellings**

```sql
SELECT (SELECT COUNT(*) FROM customers c
        LEFT JOIN orders o ON o.customer_id = c.customer_id
        WHERE o.order_id IS NULL)                                       AS via_left_join,
       (SELECT COUNT(*) FROM customers c
        WHERE NOT EXISTS (SELECT 1 FROM orders o
                          WHERE o.customer_id = c.customer_id))         AS via_not_exists;
```

<sub><b>Result</b></sub>

```text
+---------------+----------------+
| via_left_join | via_not_exists |
+---------------+----------------+
|             4 |              4 |
+---------------+----------------+
1 row in set
```

## 4. RIGHT JOIN and FULL OUTER JOIN

`a RIGHT JOIN b` is `b LEFT JOIN a` with the tables written the other way round. It exists, it is legal, and almost nobody uses it — mixing left and right joins in one query makes the reading order impossible to follow.

**A RIGHT JOIN — the same anti-join as before, read backwards**

```sql
SELECT p.name, i.order_id
FROM   order_items AS i
RIGHT JOIN products AS p ON p.product_id = i.product_id
WHERE  i.order_id IS NULL;
```

<sub><b>Result</b></sub>

```text
+------------------+----------+
| name             | order_id |
+------------------+----------+
| Resistance Bands | NULL     |
+------------------+----------+
1 row in set
```

`FULL OUTER JOIN` keeps everything from **both** sides: matched pairs, unmatched left rows with NULLs on the right, and unmatched right rows with NULLs on the left. It is the right tool for reconciliation — "what is in system A but not B, in B but not A, and in both?"

<p align="center"><img src="../images/12-left-right-and-full-join-2.png" alt="FULL OUTER JOIN: matched pairs in blue, plus the left-only and right-only rows (orange) each padded with NULLs." width="723"></p>

<sub>FULL OUTER JOIN: matched pairs in blue, plus the left-only and right-only rows (orange) each padded with NULLs.</sub>

**Retention with FULL OUTER JOIN — standard SQL, but not MySQL**

```sql
WITH last_month(customer_id) AS (SELECT DISTINCT customer_id FROM orders
                                 WHERE order_date >= '2024-05-01' AND order_date < '2024-06-01'),
     this_month(customer_id) AS (SELECT DISTINCT customer_id FROM orders
                                 WHERE order_date >= '2024-06-01' AND order_date < '2024-07-01')
SELECT COALESCE(l.customer_id, t.customer_id) AS customer_id,
       CASE WHEN l.customer_id IS NULL THEN 'new this month'
            WHEN t.customer_id IS NULL THEN 'churned'
            ELSE                            'retained' END AS bucket
FROM   last_month AS l
FULL OUTER JOIN this_month AS t ON t.customer_id = l.customer_id
ORDER  BY bucket, customer_id;
```

<sub><b>Result</b></sub>

```text
ERROR 1064: You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'FULL OUTER JOIN this_month AS t ON t.customer_id = l.customer_id
ORDER  BY bucke' at line 10
```

**MySQL has no `FULL OUTER JOIN`.** PostgreSQL, SQL Server, Oracle, SQLite (since 3.39) and every warehouse do. In MySQL you build it from two halves: a `LEFT JOIN` (everything on the left, matched or not), plus the right-side rows that matched nothing, stacked with `UNION ALL`:

**The same retention table in MySQL — LEFT JOIN + right-only rows**

```sql
WITH last_month AS (SELECT DISTINCT customer_id FROM orders
                    WHERE order_date >= '2024-05-01' AND order_date < '2024-06-01'),
     this_month AS (SELECT DISTINCT customer_id FROM orders
                    WHERE order_date >= '2024-06-01' AND order_date < '2024-07-01')
SELECT l.customer_id,
       CASE WHEN t.customer_id IS NULL THEN 'churned' ELSE 'retained' END AS bucket
FROM   last_month AS l
LEFT JOIN this_month AS t ON t.customer_id = l.customer_id       -- left side, matched or not
UNION ALL
SELECT t.customer_id, 'new this month'
FROM   this_month AS t
LEFT JOIN last_month AS l ON l.customer_id = t.customer_id
WHERE  l.customer_id IS NULL                                     -- right side, unmatched only
ORDER  BY bucket, customer_id;
```

<sub><b>Result</b></sub>

```text
+-------------+----------------+
| customer_id | bucket         |
+-------------+----------------+
|           7 | churned        |
|           8 | churned        |
|          13 | churned        |
|          14 | churned        |
|          16 | churned        |
|           2 | new this month |
|           4 | new this month |
|           6 | new this month |
|          17 | new this month |
|           5 | retained       |
|           9 | retained       |
|          12 | retained       |
+-------------+----------------+
12 rows in set
```

> [!IMPORTANT]
> Use `UNION ALL`, not `UNION`, and make sure the second half keeps **only** the unmatched rows (`WHERE l.customer_id IS NULL`). Otherwise the matched pairs appear twice. Chapter 14 covers `UNION ALL` in full.

#### ✗ Right-table filter in WHERE

**Wrong**

```sql
LEFT JOIN orders o
     ON o.customer_id = c.customer_id
WHERE o.status = 'completed'
```

**Right**

```sql
LEFT JOIN orders o
     ON o.customer_id = c.customer_id
    AND o.status = 'completed'
```

The left version silently becomes an inner join. If your LEFT JOIN returns exactly as many rows as the inner join, this is almost always why.

#### ✗ `COUNT(*)` after a LEFT JOIN

**Wrong**

```sql
SELECT c.name, COUNT(*) AS orders
FROM customers c
LEFT JOIN orders o ON ...
GROUP BY c.name;
```

**Right**

```sql
SELECT c.name,
       COUNT(o.order_id) AS orders
FROM customers c
LEFT JOIN orders o ON ...
GROUP BY c.name;
```

`COUNT(*)` counts the NULL-filled row, so a customer with no orders is reported as having 1.

#### ✗ Anti-join on a nullable column

**Wrong**

```sql
LEFT JOIN payments p ON ...
WHERE  p.method IS NULL
```

**Right**

```sql
LEFT JOIN payments p ON ...
WHERE  p.payment_id IS NULL
```

`method` could be NULL on a row that *did* match. Test the primary key, which never is.

#### ✗ `NOT IN` with a nullable subquery

**Wrong**

```sql
WHERE product_id NOT IN
  (SELECT supplier_id FROM products)
```

**Right**

```sql
WHERE NOT EXISTS (
  SELECT 1 FROM products p2
  WHERE p2.supplier_id = p.product_id)
```

`supplier_id` has NULLs, so the `NOT IN` version returns zero rows — always, silently.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `MEDIUM` What is the difference in row count?

```sql
SELECT COUNT(*) AS a FROM products p LEFT JOIN order_items i ON i.product_id = p.product_id;
SELECT COUNT(*) AS b FROM products p JOIN order_items i ON i.product_id = p.product_id;
```

**Q2.** `CODE` Rewrite as a LEFT JOIN anti-join: "reviews written by customers who have never ordered".

**Q3.** `TRICKY` A colleague's LEFT JOIN returns the same number of rows as the inner join. Name two possible reasons.

**Q4.** `CODE` Write a query showing every product and how many times it was ordered, including the ones never ordered.

### Interview Corner: What interviewers ask

**Q: Difference between INNER and LEFT JOIN?**

**A:** Inner keeps only matched pairs. Left keeps every row of the left table, padding the right side with NULLs where nothing matched. The left table's row count becomes a lower bound on the result.

**Q: How do you find rows in A with no match in B?**

**A:** `A LEFT JOIN B ON ... WHERE B.primary_key IS NULL`, or `WHERE NOT EXISTS (SELECT 1 FROM B WHERE ...)`. Avoid `NOT IN` on a nullable column.

**Q: Why did my LEFT JOIN turn into an INNER JOIN?**

**A:** A predicate on the right table in `WHERE`. The NULL-filled rows fail it and are removed. Move it into the `ON` clause.

**Q: What does FULL OUTER JOIN do, and when have you used one?**

**A:** Keeps unmatched rows from both sides. The usual use is reconciliation or retention: comparing two sets of keys to find what is only in A, only in B, or in both — one query instead of three.

### Cheat Sheet: Revise this in 60 seconds

- **LEFT JOIN** — all left rows + matches, NULLs where none
- **Row count** — ≥ left table's rows (more if a left row matches many)
- **Right filter** — put it in `ON`, not `WHERE`
- **Anti-join** — `LEFT JOIN b ON ... WHERE b.pk IS NULL`
- **Test for absence** — always on the right table's **primary key**
- **Counting** — `COUNT(right.col)` gives 0; `COUNT(*)` gives 1
- **`NOT EXISTS`** — the safe alternative to `NOT IN`
- **RIGHT JOIN** — legal; just write it as a LEFT JOIN the other way round
- **FULL OUTER** — not in MySQL: `LEFT JOIN` + `UNION ALL` + right-only rows

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

`a` is one bigger than `b`. There are 138 order lines; the left join adds one NULL-filled row for the single product that has never been ordered.

<sub><b>Result</b></sub>

```text
+-----+
| a   |
+-----+
| 139 |
+-----+
1 row in set

+-----+
| b   |
+-----+
| 138 |
+-----+
1 row in set
```

</details>

<details><summary><b>Q2</b> answer</summary>

```sql
SELECT   r.review_id, r.customer_id, r.product_id, r.rating
FROM     reviews AS r
LEFT JOIN orders AS o ON o.customer_id = r.customer_id
WHERE    o.order_id IS NULL
ORDER BY r.review_id
LIMIT    5;
```

<sub><b>Result</b></sub>

```text
+-----------+-------------+------------+--------+
| review_id | customer_id | product_id | rating |
+-----------+-------------+------------+--------+
|      9002 |          11 |         12 |      4 |
|      9031 |          11 |          3 |      4 |
|      9039 |          10 |          2 |   NULL |
|      9040 |          10 |          6 |      3 |
+-----------+-------------+------------+--------+
4 rows in set
```

</details>

<details><summary><b>Q3</b> answer</summary>

(1) A filter on the right table sits in `WHERE` instead of `ON`, cancelling the outer join. (2) Every left row genuinely has a match, which is normal when joining a child table up to its parent via a foreign key.

</details>

<details><summary><b>Q4</b> answer</summary>

```sql
SELECT   p.product_id, p.name,
         COUNT(i.order_item_id) AS times_ordered
FROM     products AS p
LEFT JOIN order_items AS i ON i.product_id = p.product_id
GROUP BY p.product_id, p.name
ORDER BY times_ordered, p.product_id
LIMIT    6;
```

<sub><b>Result</b></sub>

```text
+------------+------------------+---------------+
| product_id | name             | times_ordered |
+------------+------------------+---------------+
|         14 | Resistance Bands |             0 |
|          1 | Clean Code       |             5 |
|         10 | Wooden Puzzle    |             6 |
|          7 | Desk Lamp        |             7 |
|          8 | Ceramic Mug      |             8 |
|         11 | Building Blocks  |            10 |
+------------+------------------+---------------+
6 rows in set
```

</details>

---

[← 11 INNER JOIN](11-inner-join.md) · [Contents](../README.md) · [13 Self Joins and CROSS JOIN →](13-self-joins-and-cross-join.md)
