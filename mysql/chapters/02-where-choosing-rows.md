# 2 WHERE: Choosing Rows

<sub>Level 1 · Reading One Table · [Contents](../README.md)</sub>

`WHERE` is where a query gets its meaning and where most of its speed comes from. Every row is tested; only the rows where the condition is **TRUE** survive.

**In this chapter you will learn**

- Comparison operators, and combining them with AND / OR / NOT
- Operator precedence — why one missing bracket changes the answer
- `BETWEEN`, `IN`, `LIKE` and when each is the right tool
- Why a function around a column makes a filter slow

## 1. One row at a time

Think of `WHERE` as a question asked of each row separately. The row knows nothing about other rows — no totals, no ranks, no "the row before this one". Those need Level 2 and Level 5.

<p align="center"><img src="../images/02-where-choosing-rows-1.png" alt="WHERE category = 'electronics' asked each row one question. Orange rows answered TRUE and continue; red rows answered FA" width="723"></p>

<sub>`WHERE category = 'electronics'` asked each row one question. Orange rows answered TRUE and continue; red rows answered FALSE and are gone.</sub>

```sql
SELECT product_id, name, price
FROM   products
WHERE  category = 'electronics';
```

<sub><b>Result</b></sub>

```text
+------------+-----------------------------+---------+
| product_id | name                        | price   |
+------------+-----------------------------+---------+
|          4 | Noise Cancelling Headphones | 7999.00 |
|          5 | Mechanical Keyboard         | 4599.00 |
|          6 | USB-C Hub                   | 1899.00 |
+------------+-----------------------------+---------+
3 rows in set
```

### The comparison operators

| Operator | Means | Example |
|---|---|---|
| `=` | equal to | `status = 'completed'` |
| `<>` or `!=` | not equal (prefer `<>`, it is the standard) | `status <> 'cancelled'` |
| `<`  `<=`  `>`  `>=` | less / greater | `price >= 1000` |
| `BETWEEN a AND b` | `>= a AND <= b` — **both ends included** | `price BETWEEN 500 AND 1500` |
| `IN (...)` | equal to any item in the list | `category IN ('books','toys')` |
| `LIKE` | text pattern match | `name LIKE '%Keyboard%'` |
| `IS NULL` / `IS NOT NULL` | the only NULL tests | `city IS NULL` |

## 2. Combining conditions: AND, OR, NOT

**AND: both must be true**

```sql
SELECT name, category, price
FROM   products
WHERE  category = 'electronics'
  AND  price < 5000;
```

<sub><b>Result</b></sub>

```text
+---------------------+-------------+---------+
| name                | category    | price   |
+---------------------+-------------+---------+
| Mechanical Keyboard | electronics | 4599.00 |
| USB-C Hub           | electronics | 1899.00 |
+---------------------+-------------+---------+
2 rows in set
```

**OR: either is enough**

```sql
SELECT name, category, price
FROM   products
WHERE  category = 'books'
   OR  category = 'toys'
ORDER  BY category, price;
```

<sub><b>Result</b></sub>

```text
+-----------------+----------+---------+
| name            | category | price   |
+-----------------+----------+---------+
| SQL Puzzles     | books    |  399.00 |
| Clean Code      | books    |  450.00 |
| Deep Learning   | books    | 1250.00 |
| Wooden Puzzle   | toys     |  699.00 |
| Building Blocks | toys     | 1499.00 |
+-----------------+----------+---------+
5 rows in set
```

> [!IMPORTANT]
> **`AND` binds tighter than `OR`.** `A OR B AND C` means `A OR (B AND C)`, exactly like `2 + 3 * 4` means `2 + (3 * 4)`. When a query mixes them, put in the brackets even where they are not strictly needed — the next reader should not have to remember the rule.

**The bracket bug — two cheap books slipped in**

```sql
-- WRONG: reads as  category='books' OR (category='toys' AND price > 1000)
SELECT name, category, price
FROM   products
WHERE  category = 'books' OR category = 'toys' AND price > 1000
ORDER  BY category;
```

<sub><b>Result</b></sub>

```text
+-----------------+----------+---------+
| name            | category | price   |
+-----------------+----------+---------+
| Clean Code      | books    |  450.00 |
| SQL Puzzles     | books    |  399.00 |
| Deep Learning   | books    | 1250.00 |
| Building Blocks | toys     | 1499.00 |
+-----------------+----------+---------+
4 rows in set
```

**With brackets**

```sql
-- RIGHT: both categories must satisfy the price rule
SELECT name, category, price
FROM   products
WHERE  (category = 'books' OR category = 'toys') AND price > 1000
ORDER  BY category;
```

<sub><b>Result</b></sub>

```text
+-----------------+----------+---------+
| name            | category | price   |
+-----------------+----------+---------+
| Deep Learning   | books    | 1250.00 |
| Building Blocks | toys     | 1499.00 |
+-----------------+----------+---------+
2 rows in set
```

Same data, same operators, different answer. This is the most expensive two-character bug in SQL, and no error message will ever warn you about it.

## 3. BETWEEN, IN and LIKE

### `BETWEEN` includes both ends

```sql
SELECT name, price
FROM   products
WHERE  price BETWEEN 699 AND 1299
ORDER  BY price;
```

<sub><b>Result</b></sub>

```text
+------------------+---------+
| name             | price   |
+------------------+---------+
| Wooden Puzzle    |  699.00 |
| Water Bottle     |  699.00 |
| Resistance Bands |  899.00 |
| Yoga Mat         | 1199.00 |
| Deep Learning    | 1250.00 |
| Desk Lamp        | 1299.00 |
+------------------+---------+
6 rows in set
```

> [!WARNING]
> `BETWEEN` on **dates** is a classic trap. `order_date BETWEEN '2024-01-01' AND '2024-01-31'` is fine for a `DATE` column, but if the column is a *timestamp*, `'2024-01-31'` means midnight, so everything that happened during the 31st is lost. The safe pattern is a half-open range: `>= '2024-01-01' AND < '2024-02-01'`.

```sql
SELECT COUNT(*) AS jan_inclusive_between
FROM   orders
WHERE  order_date BETWEEN '2024-01-01' AND '2024-01-31';
```

<sub><b>Result</b></sub>

```text
+-----------------------+
| jan_inclusive_between |
+-----------------------+
|                    10 |
+-----------------------+
1 row in set
```

```sql
SELECT COUNT(*) AS jan_half_open
FROM   orders
WHERE  order_date >= '2024-01-01'
  AND  order_date <  '2024-02-01';
```

<sub><b>Result</b></sub>

```text
+---------------+
| jan_half_open |
+---------------+
|            10 |
+---------------+
1 row in set
```

Here the two agree, because `order_date` holds dates with no time. On the `events` table, which has timestamps, they would not — and the half-open version is the one that is always right.

### `IN` is a tidy pile of ORs

```sql
SELECT name, category
FROM   products
WHERE  category IN ('books', 'toys', 'sports')
ORDER  BY category, name;
```

<sub><b>Result</b></sub>

```text
+------------------+----------+
| name             | category |
+------------------+----------+
| Clean Code       | books    |
| Deep Learning    | books    |
| SQL Puzzles      | books    |
| Resistance Bands | sports   |
| Water Bottle     | sports   |
| Yoga Mat         | sports   |
| Building Blocks  | toys     |
| Wooden Puzzle    | toys     |
+------------------+----------+
8 rows in set
```

`IN` is not faster than the equivalent `OR` chain — the planner turns one into the other — but it is far easier to read, and it becomes genuinely powerful in chapter 16, where the list is replaced by a whole subquery.

> [!WARNING]
> `NOT IN` with a list that can contain NULL returns **no rows at all**. `x NOT IN (1, NULL)` means `x <> 1 AND x <> NULL`, and `x <> NULL` is UNKNOWN, so the whole thing is never TRUE. Use `NOT EXISTS` whenever the list comes from a query (chapter 16).

### `LIKE` matches text patterns

| Pattern | Matches | Example match |
|---|---|---|
| `'Clean%'` | starts with Clean | Clean Code |
| `'%Mat'` | ends with Mat | Yoga Mat |
| `'%board%'` | contains board | Mechanical Keyboard |
| `'_oga Mat'` | `_` is exactly one character | Yoga Mat |
| `'%'` | anything that is not NULL | everything |

```sql
SELECT name, category
FROM   products
WHERE  name LIKE '%o%'
  AND  name NOT LIKE 'C%'
ORDER  BY name;
```

<sub><b>Result</b></sub>

```text
+-----------------------------+-------------+
| name                        | category    |
+-----------------------------+-------------+
| Building Blocks             | toys        |
| Mechanical Keyboard         | electronics |
| Noise Cancelling Headphones | electronics |
| Water Bottle                | sports      |
| Wooden Puzzle               | toys        |
| Yoga Mat                    | sports      |
+-----------------------------+-------------+
6 rows in set
```

> [!IMPORTANT]
> **MySQL compares text case-insensitively — and accent-insensitively — by default.** The default collation, `utf8mb4_0900_ai_ci`, means *accent-insensitive, case-insensitive*: `'Chennai' = 'CHENNAI'` and even `'café' = 'cafe'` are true, for `=` and for `LIKE` alike. PostgreSQL compares case-sensitively (and SQLite does for `=`), so the same filter can return different rows there.

**Collation decides what 'equal' means**

```sql
SELECT 'Chennai' = 'CHENNAI'          AS same_ignoring_case,
       'café'    = 'cafe'             AS same_ignoring_accent,
       'Chennai' LIKE 'chen%'         AS like_too,
       BINARY 'Chennai' = 'CHENNAI'   AS byte_exact;
```

<sub><b>Result</b></sub>

```text
+--------------------+----------------------+----------+------------+
| same_ignoring_case | same_ignoring_accent | like_too | byte_exact |
+--------------------+----------------------+----------+------------+
|                  1 |                    1 |        1 |          0 |
+--------------------+----------------------+----------+------------+
1 row in set
Warning (Code 1287): 'BINARY expr' is deprecated and will be removed in a future release. Please use CAST instead
```

`BINARY` (or `COLLATE utf8mb4_bin`) forces an exact, byte-for-byte comparison when case really matters — a password hash, a case-sensitive code. For everything else the default is usually what people want; just know it is there.

## 4. Why a function around a column makes a filter slow

`WHERE price > 1000` can use an index on `price`: the engine jumps straight to the right part of the index. `WHERE ROUND(price) > 1000` cannot — the index stores `price`, not `ROUND(price)`, so every single row must be read and the function called on it. A filter like that is called **non-sargable** (not *search-argument-able*).

| Slow (function on the column) | Fast (function on the value) |
|---|---|
| `WHERE YEAR(order_date) = 2024` | `WHERE order_date >= '2024-01-01' AND order_date < '2025-01-01'` |
| `WHERE LOWER(email) = 'ben@example.com'` | store emails lowercased, or build an index on `LOWER(email)` |
| `WHERE price * 1.18 > 5000` | `WHERE price > 5000 / 1.18` |
| `WHERE SUBSTR(name, 1, 5) = 'Clean'` | `WHERE name LIKE 'Clean%'` |

Note the last one: `LIKE 'Clean%'` **can** use an index (the pattern is anchored at the start), while `LIKE '%Clean'` cannot. Chapter 28 shows how to see which one the planner chose.

**A first look at a query plan — chapter 28 explains it in full**

```sql
EXPLAIN FORMAT=TREE
SELECT * FROM orders WHERE order_date >= '2024-06-01';
```

<sub><b>Result</b></sub>

```text
-> Filter: (orders.order_date >= DATE'2024-06-01')  (cost=6.25 rows=20)
    -> Table scan on orders  (cost=6.25 rows=60)
```

Read it from the innermost line outwards: a **table scan** of all 60 orders, then a **filter** that keeps an estimated 20. There is no index on `order_date` yet, so a scan is all MySQL can do. Chapter 28 adds the index and shows the plan change.

#### ✗ Mixing AND and OR without brackets

**Wrong**

```sql
WHERE country = 'India'
   OR country = 'UK'
  AND segment = 'business'
```

**Right**

```sql
WHERE (country = 'India'
    OR country = 'UK')
  AND segment = 'business'
```

Without brackets, every Indian customer matches regardless of segment. Silent, plausible, wrong.

#### ✗ `BETWEEN` on a timestamp column

**Wrong**

```sql
WHERE event_time
  BETWEEN '2024-03-01'
      AND '2024-03-31'
```

**Right**

```sql
WHERE event_time >= '2024-03-01'
  AND event_time <  '2024-04-01'
```

The first loses everything after midnight on the 31st — a whole day missing from the report.

#### ✗ Wrapping the column in a function

**Wrong**

```sql
WHERE DATE_FORMAT(order_date, '%Y-%m')
      = '2024-03'
```

**Right**

```sql
WHERE order_date >= '2024-03-01'
  AND order_date <  '2024-04-01'
```

Both give the same answer; only the second can use an index on `order_date`. On a large table that is the difference between 3 milliseconds and 3 minutes.

#### ✗ `NOT IN` against a nullable subquery

**Wrong**

```sql
WHERE customer_id NOT IN
  (SELECT customer_id FROM reviews)
```

**Right**

```sql
WHERE NOT EXISTS (
  SELECT 1 FROM reviews r
  WHERE r.customer_id = c.customer_id)
```

If `reviews.customer_id` can be NULL, the `NOT IN` version returns zero rows and you will spend an hour wondering why.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `EASY` Predict the row count.

```sql
SELECT COUNT(*) AS n FROM products
WHERE price > 1000 OR category = 'books' AND price < 500;
```

**Q2.** `MEDIUM` Are these two the same?

```sql
SELECT COUNT(*) FROM products WHERE price BETWEEN 400 AND 700;
SELECT COUNT(*) FROM products WHERE price > 400 AND price < 700;
```

**Q3.** `CODE` Write a query for every customer in India or the UK who signed up in 2023.

**Q4.** `EASY` Why does this return nothing, and how do you fix it?

```sql
SELECT COUNT(*) AS n FROM customers WHERE segment = NULL;
```

**Q5.** `TRICKY` Rewrite `WHERE UPPER(city) = 'CHENNAI'` so that an index on `city` could be used.

### Interview Corner: What interviewers ask

**Q: What does "sargable" mean?**

**A:** A predicate the engine can satisfy by seeking into an index rather than scanning and evaluating every row. Keep the column bare on one side of the comparison; move functions and arithmetic to the literal side.

**Q: `IN` versus `EXISTS` — which should you use?**

**A:** For a short literal list, `IN`. For a subquery, `EXISTS` is usually safer (it is immune to the NULL trap) and often faster because it can stop at the first match. Modern planners frequently rewrite one into the other anyway — chapter 16.

**Q: Why can `WHERE` not contain an aggregate?**

**A:** Because `WHERE` runs before `GROUP BY`, so no groups and therefore no aggregates exist yet. That condition belongs in `HAVING`.

**Q: How do you filter on a date range safely?**

**A:** Half-open: `>= start AND < next_start`. It is correct for both dates and timestamps, it needs no knowledge of whether the column has a time part, and it stays index-friendly.

### Cheat Sheet: Revise this in 60 seconds

- **WHERE keeps** — rows where the condition is **TRUE** (not UNKNOWN)
- **Operators** — `= <> < <= > >= BETWEEN IN LIKE IS NULL`
- **Precedence** — `NOT` → `AND` → `OR`. Bracket anything mixed.
- **BETWEEN** — inclusive both ends; dangerous on timestamps
- **Date ranges** — `>= start AND < next_start`
- **LIKE** — `%` = any run, `_` = one char; `'x%'` can use an index, `'%x'` cannot
- **NOT IN + NULL** — returns nothing — use `NOT EXISTS`
- **Sargable** — keep the column bare: `col > f(value)`, not `f(col) > value`

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

`AND` binds first, so this is `price > 1000 OR (category='books' AND price < 500)`. You get every product over 1000 plus the cheap books.

<sub><b>Result</b></sub>

```text
+----+
| n  |
+----+
| 10 |
+----+
1 row in set
```

</details>

<details><summary><b>Q2</b> answer</summary>

No. `BETWEEN` includes both endpoints, so a product priced exactly 400 or 700 counts in the first and not the second. `BETWEEN a AND b` = `>= a AND <= b`.

<sub><b>Result</b></sub>

```text
+----------+
| COUNT(*) |
+----------+
|        3 |
+----------+
1 row in set

+----------+
| COUNT(*) |
+----------+
|        3 |
+----------+
1 row in set
```

</details>

<details><summary><b>Q3</b> answer</summary>

```sql
SELECT customer_id, name, country, signup_date
FROM   customers
WHERE  country IN ('India', 'UK')
  AND  signup_date >= '2023-01-01'
  AND  signup_date <  '2024-01-01'
ORDER  BY signup_date;
```

<sub><b>Result</b></sub>

```text
+-------------+-------------+---------+-------------+
| customer_id | name        | country | signup_date |
+-------------+-------------+---------+-------------+
|           1 | Anushka Rao | India   | 2023-01-14  |
|           2 | Ben Carter  | UK      | 2023-02-03  |
|           4 | Divya Menon | India   | 2023-03-11  |
|           7 | Gopal Iyer  | India   | 2023-05-07  |
|          11 | Karan Shah  | India   | 2023-07-15  |
|          16 | Priya Nair  | India   | 2023-10-28  |
|          18 | Riya Kapoor | India   | 2023-12-02  |
+-------------+-------------+---------+-------------+
7 rows in set
```

</details>

<details><summary><b>Q4</b> answer</summary>

`= NULL` is never TRUE. Use `WHERE segment IS NULL`, which returns 2 — customers 15 and 20.

<sub><b>Result</b></sub>

```text
+---+
| n |
+---+
| 0 |
+---+
1 row in set
```

</details>

<details><summary><b>Q5</b> answer</summary>

In MySQL you usually do not need `UPPER` at all: the default collation is already case-insensitive, so `WHERE city = 'CHENNAI'` matches 'Chennai' **and** uses an index on `city`. If you really need the function, MySQL 8 can index an expression: `CREATE INDEX ix_city_upper ON customers ((UPPER(city)));` — note the double brackets.

</details>

---

[← 1 SELECT in Depth](01-select-in-depth.md) · [Contents](../README.md) · [3 Working with NULL →](03-working-with-null.md)
