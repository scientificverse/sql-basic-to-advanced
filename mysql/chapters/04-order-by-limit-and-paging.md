# 4 ORDER BY, LIMIT and Paging

<sub>Level 1 · Reading One Table · [Contents](../README.md)</sub>

Sorting is the last thing a query does and the most expensive thing it often does. This chapter covers doing it correctly, doing it cheaply, and paging through a big result without the classic duplicate-row bug.

**In this chapter you will learn**

- Sorting by one key, several keys, an expression or a position
- Where NULLs land, and how to move them
- `LIMIT` / `OFFSET`, and why `ORDER BY` must make every row unique
- Keyset paging: what real applications use instead of OFFSET

## 1. One key, many keys, any expression

**Two sort keys**

```sql
SELECT name, category, price
FROM   products
ORDER  BY category ASC,     -- first key: alphabetical
          price    DESC     -- within a category: dearest first
LIMIT  8;
```

<sub><b>Result</b></sub>

```text
+-----------------------------+-------------+---------+
| name                        | category    | price   |
+-----------------------------+-------------+---------+
| Deep Learning               | books       | 1250.00 |
| Clean Code                  | books       |  450.00 |
| SQL Puzzles                 | books       |  399.00 |
| Noise Cancelling Headphones | electronics | 7999.00 |
| Mechanical Keyboard         | electronics | 4599.00 |
| USB-C Hub                   | electronics | 1899.00 |
| Cotton Bedsheet             | home        | 1799.00 |
| Desk Lamp                   | home        | 1299.00 |
+-----------------------------+-------------+---------+
8 rows in set
```

`ASC` is the default and can be left out; `DESC` applies **only to the key it follows**. `ORDER BY a, b DESC` sorts `a` ascending and `b` descending — a very common misreading.

**ORDER BY category, price DESC**

<p align="center"><img src="../images/04-order-by-limit-and-paging-1.png" alt="The first key groups the result visually; the second key orders inside each block. Note this is not GROUP BY — every row" width="723"></p>

<sub>The first key groups the result visually; the second key orders inside each block. Note this is *not* GROUP BY — every row is still here.</sub>

### You can sort by things you are not showing

**Sorting by a column that is not in the SELECT list**

```sql
SELECT name, category
FROM   products
ORDER  BY price DESC
LIMIT  3;
```

<sub><b>Result</b></sub>

```text
+-----------------------------+-------------+
| name                        | category    |
+-----------------------------+-------------+
| Noise Cancelling Headphones | electronics |
| Mechanical Keyboard         | electronics |
| USB-C Hub                   | electronics |
+-----------------------------+-------------+
3 rows in set
```

Legal and useful — `ORDER BY` runs after `SELECT` but it can still see the underlying table. (The exception is `SELECT DISTINCT`, where the column really has been thrown away.)

### Sorting by an expression, an alias, or a position

**ORDER BY 2 means the second selected column**

```sql
SELECT name,
       price - cost AS margin
FROM   products
ORDER  BY 2 DESC        -- the 2nd column of the SELECT list
LIMIT  4;
```

<sub><b>Result</b></sub>

```text
+-----------------------------+---------+
| name                        | margin  |
+-----------------------------+---------+
| Noise Cancelling Headphones | 2799.00 |
| Mechanical Keyboard         | 1699.00 |
| Cotton Bedsheet             |  919.00 |
| USB-C Hub                   |  909.00 |
+-----------------------------+---------+
4 rows in set
```

> [!WARNING]
> `ORDER BY 2` is compact and fragile: insert a column into the `SELECT` list and the sort silently changes. Use the alias (`ORDER BY margin DESC`) in anything you keep. Ordinal positions are fine in a throwaway query, never in a view or a report.

## 2. Where NULLs land, and custom orders

**MySQL puts NULLs first in ASC order**

```sql
SELECT customer_id, name, city
FROM   customers
ORDER  BY city
LIMIT  4;
```

<sub><b>Result</b></sub>

```text
+-------------+--------------+---------+
| customer_id | name         | city    |
+-------------+--------------+---------+
|           9 | Ivan Petrov  | NULL    |
|          12 | Lena Fischer | Berlin  |
|          14 | Nadia Haddad | Cairo   |
|           7 | Gopal Iyer   | Chennai |
+-------------+--------------+---------+
4 rows in set
```

**Portable: push NULLs to the end**

```sql
SELECT customer_id, name, city
FROM   customers
ORDER  BY city IS NULL, city
LIMIT  4;
```

<sub><b>Result</b></sub>

```text
+-------------+--------------+---------+
| customer_id | name         | city    |
+-------------+--------------+---------+
|          12 | Lena Fischer | Berlin  |
|          14 | Nadia Haddad | Cairo   |
|           1 | Anushka Rao  | Chennai |
|           7 | Gopal Iyer   | Chennai |
+-------------+--------------+---------+
4 rows in set
```

### A custom order that is not alphabetical

You often need a business order — pending before completed before cancelled — that no sort direction gives you. Sort by a `CASE` expression (chapter 5 covers `CASE` in full).

**Sorting by business meaning**

```sql
SELECT   status, COUNT(*) AS n
FROM     orders
GROUP BY status
ORDER BY CASE status
           WHEN 'pending'   THEN 1
           WHEN 'completed' THEN 2
           WHEN 'returned'  THEN 3
           WHEN 'cancelled' THEN 4
           ELSE 9
         END;
```

<sub><b>Result</b></sub>

```text
+-----------+----+
| status    | n  |
+-----------+----+
| pending   |  8 |
| completed | 44 |
| returned  |  5 |
| cancelled |  3 |
+-----------+----+
4 rows in set
```

## 3. LIMIT, OFFSET, and the paging bug

**Page 1: the first five**

```sql
SELECT order_id, order_date, status
FROM   orders
ORDER  BY order_date, order_id
LIMIT  5;
```

<sub><b>Result</b></sub>

```text
+----------+------------+-----------+
| order_id | order_date | status    |
+----------+------------+-----------+
|     1008 | 2024-01-04 | completed |
|     1000 | 2024-01-06 | pending   |
|     1004 | 2024-01-08 | completed |
|     1006 | 2024-01-11 | returned  |
|     1005 | 2024-01-12 | completed |
+----------+------------+-----------+
5 rows in set
```

**Page 2: skip five, take five**

```sql
SELECT order_id, order_date, status
FROM   orders
ORDER  BY order_date, order_id
LIMIT  5 OFFSET 5;
```

<sub><b>Result</b></sub>

```text
+----------+------------+-----------+
| order_id | order_date | status    |
+----------+------------+-----------+
|     1009 | 2024-01-19 | cancelled |
|     1007 | 2024-01-22 | returned  |
|     1002 | 2024-01-23 | pending   |
|     1001 | 2024-01-24 | completed |
|     1003 | 2024-01-25 | completed |
+----------+------------+-----------+
5 rows in set
```

> [!IMPORTANT]
> **`ORDER BY` must be deterministic for paging to work.** If two rows tie on every sort key, the engine may put them either way round on each run — so a row can appear on page 1 *and* page 2, while another never appears at all. Always add a unique tiebreaker, usually the primary key: `ORDER BY order_date, order_id`.

**Without a tiebreaker**

<p align="center"><img src="../images/04-order-by-limit-and-paging-2.png" alt="Three orders share a date. With ORDER BY order_date alone, nothing decides their relative order, so the page boundary cu" width="723"></p>

<sub>Three orders share a date. With `ORDER BY order_date` alone, nothing decides their relative order, so the page boundary cuts them differently on different runs.</sub>

| Task | MySQL | PostgreSQL | SQLite |
|---|---|---|---|
| First 10 rows | `LIMIT 10` | `LIMIT 10` / `FETCH FIRST 10 ROWS ONLY` | `LIMIT 10` |
| Skip 20, take 10 | `LIMIT 20, 10` | `LIMIT 10 OFFSET 20` | `LIMIT 10 OFFSET 20` |

### Why real applications avoid OFFSET

`LIMIT 10 OFFSET 100000` does not jump to row 100,000. The engine produces the first 100,010 rows in order and throws 100,000 of them away. Page 1 is instant; page 10,000 crawls. **Keyset paging** (also called seek paging) remembers where the last page ended:

```sql
-- Page 1
SELECT order_id, order_date
FROM   orders
ORDER  BY order_date, order_id
LIMIT  3;
```

<sub><b>Result</b></sub>

```text
+----------+------------+
| order_id | order_date |
+----------+------------+
|     1008 | 2024-01-04 |
|     1000 | 2024-01-06 |
|     1004 | 2024-01-08 |
+----------+------------+
3 rows in set
```

**Keyset paging: constant cost, no duplicates**

```sql
-- Page 2: "give me what comes after (2024-01-06, 1000)"
SELECT order_id, order_date
FROM   orders
WHERE  (order_date, order_id) > ('2024-01-06', 1000)
ORDER  BY order_date, order_id
LIMIT  3;
```

<sub><b>Result</b></sub>

```text
+----------+------------+
| order_id | order_date |
+----------+------------+
|     1004 | 2024-01-08 |
|     1006 | 2024-01-11 |
|     1005 | 2024-01-12 |
+----------+------------+
3 rows in set
```

> [!NOTE]
> `(a, b) > (x, y)` is **row-value comparison**: it compares `a` with `x` first and falls back to `b` vs `y` only on a tie — exactly matching the sort order. MySQL, PostgreSQL and SQLite all support it; the spelled-out form is `a > x OR (a = x AND b > y)`. This is how infinite-scroll feeds are built.

## 4. What sorting costs

| Operation | Time | Space | Why |
|---|---|---|---|
| `ORDER BY` with a matching index | O(1) to start, rows stream out | O(1) | the index is already in that order — the engine just walks it |
| `ORDER BY` with no index | O(n log n) | O(n) | a full sort; may spill to disk if the result is big |
| `ORDER BY ... LIMIT k`, no index | O(n log k) | O(k) | a top-k heap: the engine only keeps the best k rows seen so far |
| `ORDER BY RAND() LIMIT 1` | O(n log n) | O(n) | sorts the **whole** table to pick one row — never do this on a big table |

<sub>Add `LIMIT` to a sort whenever you can: it turns a full sort into a small heap.</sub>

**Sort above Table scan means: no index in that order, a real sort is happening**

```sql
EXPLAIN FORMAT=TREE
SELECT * FROM orders ORDER BY order_date;
```

<sub><b>Result</b></sub>

```text
-> Sort: orders.order_date  (cost=6.25 rows=60)
    -> Table scan on orders  (cost=6.25 rows=60)
```

#### ✗ Paging without a unique tiebreaker

**Wrong**

```sql
ORDER BY order_date
LIMIT 10 OFFSET 10;
```

**Right**

```sql
ORDER BY order_date, order_id
LIMIT 10 OFFSET 10;
```

Ties make page boundaries non-deterministic: rows repeat on one page and vanish from another.

#### ✗ `DESC` on only the first key by mistake

**Wrong**

```sql
ORDER BY DESC category, price
```

**Right**

```sql
ORDER BY category DESC, price DESC
```

The first is a syntax error; the common *silent* version is `ORDER BY category, price DESC` when you meant both descending.

#### ✗ `ORDER BY` inside a subquery

**Wrong**

```sql
SELECT * FROM (
  SELECT * FROM orders
  ORDER BY order_date)
WHERE status = 'completed';
```

**Right**

```sql
SELECT * FROM orders
WHERE  status = 'completed'
ORDER  BY order_date;
```

A subquery's order is not guaranteed to survive into the outer query — the planner may discard it. Sort at the **outermost** level, once.

#### ✗ `ORDER BY RAND()` for a sample

**Wrong**

```sql
SELECT * FROM events
ORDER BY RAND() LIMIT 100;
```

**Right**

```sql
SELECT * FROM events
WHERE  event_id % 100 = 0
LIMIT  100;
```

The first sorts every row to pick 100. For real sampling use `TABLESAMPLE` (Postgres), `FARM_FINGERPRINT` bucketing (BigQuery), or a modulo/hash filter — chapter 33.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `EASY` What does this sort by?

```sql
SELECT name, category, price FROM products ORDER BY category, price DESC LIMIT 5;
```

**Q2.** `MEDIUM` A paged API returns 20 rows per page sorted by `signup_date`. A user reports seeing the same customer on page 2 and page 3. What is wrong?

**Q3.** `CODE` Write a query for the 3rd page of products, 4 per page, cheapest first.

**Q4.** `TRICKY` Why is `ORDER BY ... LIMIT 10` often far cheaper than `ORDER BY ...` alone?

### Interview Corner: What interviewers ask

**Q: How do you paginate efficiently over millions of rows?**

**A:** Keyset (seek) paging: sort by a unique, indexed key and ask for rows *after* the last key of the previous page. Cost is constant per page, unlike `OFFSET`, which must generate and discard every skipped row.

**Q: Is the order of rows without `ORDER BY` ever guaranteed?**

**A:** No. Not by insert order, not by primary key, not even by what it did last time. Parallel scans, index choices and storage layout all change it.

**Q: Where do NULLs sort?**

**A:** Implementation-defined. MySQL (and SQLite) treat NULL as smallest — first in ASC, last in DESC; PostgreSQL treats it as largest. MySQL has no `NULLS FIRST/LAST`, so say it with `ORDER BY col IS NULL, col`.

### Cheat Sheet: Revise this in 60 seconds

- **Multiple keys** — `ORDER BY a, b DESC` — `DESC` binds to `b` only
- **Sort by alias** — allowed; sort by position `ORDER BY 2` — allowed but fragile
- **Custom order** — `ORDER BY CASE status WHEN ... THEN 1 ... END`
- **NULLs** — first in ASC; move them with `ORDER BY x IS NULL, x`
- **Paging** — `LIMIT n OFFSET m`; MySQL `LIMIT m, n`
- **Paging needs** — a **unique** tiebreaker in ORDER BY
- **Big offsets** — use keyset: `WHERE (a, id) > (last_a, last_id)`
- **Top-k** — `ORDER BY x LIMIT k` → heap, not full sort
- **Never** — `ORDER BY RAND()` on a large table

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

`category` ascending, and *within each category* `price` descending. `DESC` attaches only to `price`.

<sub><b>Result</b></sub>

```text
+-----------------------------+-------------+---------+
| name                        | category    | price   |
+-----------------------------+-------------+---------+
| Deep Learning               | books       | 1250.00 |
| Clean Code                  | books       |  450.00 |
| SQL Puzzles                 | books       |  399.00 |
| Noise Cancelling Headphones | electronics | 7999.00 |
| Mechanical Keyboard         | electronics | 4599.00 |
+-----------------------------+-------------+---------+
5 rows in set
```

</details>

<details><summary><b>Q2</b> answer</summary>

Several customers share a `signup_date` and there is no tiebreaker, so their order is not stable between the two queries. Fix: `ORDER BY signup_date, customer_id`.

</details>

<details><summary><b>Q3</b> answer</summary>

```sql
SELECT product_id, name, price
FROM   products
ORDER  BY price, product_id
LIMIT  4 OFFSET 8;
```

<sub><b>Result</b></sub>

```text
+------------+-----------------+---------+
| product_id | name            | price   |
+------------+-----------------+---------+
|          7 | Desk Lamp       | 1299.00 |
|         11 | Building Blocks | 1499.00 |
|          9 | Cotton Bedsheet | 1799.00 |
|          6 | USB-C Hub       | 1899.00 |
+------------+-----------------+---------+
4 rows in set
```

</details>

<details><summary><b>Q4</b> answer</summary>

The engine can keep a bounded heap of the best 10 rows instead of sorting everything — O(n log 10) time and O(10) memory rather than O(n log n) and O(n). It is one of the few cases where asking for less genuinely costs less.

</details>

---

[← 3 Working with NULL](03-working-with-null.md) · [Contents](../README.md) · [5 CASE and Conditional Expressions →](05-case-and-conditional-expressions.md)
