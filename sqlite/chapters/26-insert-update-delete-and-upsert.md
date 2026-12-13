# 26 INSERT, UPDATE, DELETE and UPSERT

<sub>Level 6 · Building, Changing and Tuning · [Contents](../README.md)</sub>

Changing data is where SQL stops being harmless. These statements are short, powerful and irreversible once committed — so this chapter is as much about habits as about syntax.

**In this chapter you will learn**

- `INSERT` one row, many rows, and the result of a query
- `UPDATE` and `DELETE` with a `WHERE`, a subquery or a join
- UPSERT: insert, or update if it already exists
- `RETURNING`, and the preview-first habit

## 1. INSERT

**One row, then two rows in one statement**

```sql
INSERT INTO customers (customer_id, name, email, city, country, segment, signup_date)
VALUES (21, 'Uma Krishnan', 'uma@example.com', 'Madurai', 'India', 'consumer', '2024-06-30');

INSERT INTO customers (customer_id, name, country, signup_date) VALUES
    (22, 'Victor Hugo',  'France', '2024-07-01'),
    (23, 'Wen Li',       'China',  '2024-07-02');

SELECT customer_id, name, email, city, country, segment
FROM   customers WHERE customer_id > 20;
```

<sub><b>Result</b></sub>

```text
-- 1 row affected

-- 2 rows affected

┌─────────────┬──────────────┬─────────────────┬─────────┬─────────┬──────────┐
│ customer_id │ name         │ email           │ city    │ country │ segment  │
├─────────────┼──────────────┼─────────────────┼─────────┼─────────┼──────────┤
│          21 │ Uma Krishnan │ uma@example.com │ Madurai │ India   │ consumer │
│          22 │ Victor Hugo  │ NULL            │ NULL    │ France  │ NULL     │
│          23 │ Wen Li       │ NULL            │ NULL    │ China   │ NULL     │
└─────────────┴──────────────┴─────────────────┴─────────┴─────────┴──────────┘
(3 rows)
```

> [!IMPORTANT]
> **Always name the columns** in an `INSERT`. `INSERT INTO customers VALUES (...)` depends on the column order, which silently breaks when someone adds a column. Columns you leave out get their `DEFAULT`, or NULL.

### INSERT ... SELECT — copying the result of a query

**Fill a table from a query**

```sql
CREATE TABLE vip_customers (customer_id INTEGER PRIMARY KEY, revenue REAL, tagged_on DATE);

INSERT INTO vip_customers (customer_id, revenue, tagged_on)
SELECT   o.customer_id,
         ROUND(SUM(i.quantity * i.unit_price * (1 - i.discount)), 2),
         '2024-07-01'
FROM     orders AS o
JOIN     order_items AS i ON i.order_id = o.order_id
WHERE    o.status = 'completed'
GROUP BY o.customer_id
HAVING   SUM(i.quantity * i.unit_price * (1 - i.discount)) > 25000;

SELECT * FROM vip_customers ORDER BY revenue DESC;
```

<sub><b>Result</b></sub>

```text
-- 4 rows affected

┌─────────────┬──────────┬────────────┐
│ customer_id │ revenue  │ tagged_on  │
├─────────────┼──────────┼────────────┤
│           7 │  42361.7 │ 2024-07-01 │
│          17 │ 26355.35 │ 2024-07-01 │
│           4 │  25660.5 │ 2024-07-01 │
│           1 │  25533.6 │ 2024-07-01 │
└─────────────┴──────────┴────────────┘
(4 rows)
```

`INSERT ... SELECT` is how pipelines move data between layers, how you snapshot a report, and how you backfill a new table. Anything a `SELECT` can compute, an `INSERT` can store.

## 2. UPDATE

**Preview, change, check**

```sql
SELECT product_id, name, price FROM products WHERE category = 'toys';   -- preview first

UPDATE products
SET    price = ROUND(price * 1.10, 2)
WHERE  category = 'toys';

SELECT product_id, name, price FROM products WHERE category = 'toys';
```

<sub><b>Result</b></sub>

```text
┌────────────┬─────────────────┬───────┐
│ product_id │ name            │ price │
├────────────┼─────────────────┼───────┤
│         10 │ Wooden Puzzle   │   699 │
│         11 │ Building Blocks │  1499 │
└────────────┴─────────────────┴───────┘
(2 rows)

-- 2 rows affected

┌────────────┬─────────────────┬────────┐
│ product_id │ name            │ price  │
├────────────┼─────────────────┼────────┤
│         10 │ Wooden Puzzle   │  768.9 │
│         11 │ Building Blocks │ 1648.9 │
└────────────┴─────────────────┴────────┘
(2 rows)
```

1. **Preview**: run the `WHERE` as a `SELECT` and look at the rows and the count.
2. **Change**: run the `UPDATE` with exactly the same `WHERE`.
3. **Check**: the affected-row count must equal the preview count. If it does not, roll back.

### Updating from another table

**A correlated subquery in SET — portable everywhere**

```sql
ALTER TABLE customers ADD COLUMN lifetime_orders INTEGER NOT NULL DEFAULT 0;

UPDATE customers
SET    lifetime_orders = (SELECT COUNT(*) FROM orders o
                          WHERE  o.customer_id = customers.customer_id);

SELECT customer_id, name, lifetime_orders
FROM   customers ORDER BY lifetime_orders DESC LIMIT 5;
```

<sub><b>Result</b></sub>

```text
-- 20 rows affected

┌─────────────┬───────────────┬─────────────────┐
│ customer_id │ name          │ lifetime_orders │
├─────────────┼───────────────┼─────────────────┤
│           7 │ Gopal Iyer    │               8 │
│           5 │ Elena Rossi   │               6 │
│          17 │ Quentin Blake │               6 │
│           9 │ Ivan Petrov   │               5 │
│           6 │ Farah Khan    │               4 │
└─────────────┴───────────────┴─────────────────┘
(5 rows)
```

**UPDATE ... FROM — PostgreSQL and SQLite 3.33+; faster on big tables**

```sql
UPDATE customers
SET    lifetime_orders = t.n
FROM  (SELECT customer_id, COUNT(*) AS n FROM orders GROUP BY customer_id) AS t
WHERE  t.customer_id = customers.customer_id;

SELECT COUNT(*) AS customers_with_orders FROM customers WHERE lifetime_orders > 0;
```

<sub><b>Result</b></sub>

```text
-- 16 rows affected

┌───────────────────────┐
│ customers_with_orders │
├───────────────────────┤
│                    16 │
└───────────────────────┘
(1 row)
```

> [!WARNING]
> `UPDATE` with no `WHERE` changes **every row**. Some tools (MySQL Workbench's *safe updates* mode) refuse an `UPDATE` or `DELETE` without a key in the `WHERE`. Turn that on.

## 3. DELETE

**Preview the count, delete, confirm**

```sql
SELECT COUNT(*) AS will_delete FROM reviews WHERE rating IS NULL;

DELETE FROM reviews WHERE rating IS NULL;

SELECT COUNT(*) AS remaining_unrated FROM reviews WHERE rating IS NULL;
```

<sub><b>Result</b></sub>

```text
┌─────────────┐
│ will_delete │
├─────────────┤
│           2 │
└─────────────┘
(1 row)

-- 2 rows affected

┌───────────────────┐
│ remaining_unrated │
├───────────────────┤
│                 0 │
└───────────────────┘
(1 row)
```

**Deleting a parent that still has children**

```sql
DELETE FROM orders      WHERE order_id = 1001;
```

<sub><b>Result</b></sub>

```text
Error: FOREIGN KEY constraint failed
```

**Every child table first (payments, lines), then the parent**

```sql
DELETE FROM payments    WHERE order_id = 1001;
DELETE FROM order_items WHERE order_id = 1001;
DELETE FROM orders      WHERE order_id = 1001;
SELECT COUNT(*) AS still_there FROM orders WHERE order_id = 1001;
```

<sub><b>Result</b></sub>

```text
-- 1 row affected

-- 1 row affected

-- 1 row affected

┌─────────────┐
│ still_there │
├─────────────┤
│           0 │
└─────────────┘
(1 row)
```

> [!TIP]
> In real systems, important rows are rarely deleted. They are **soft-deleted**: a `deleted_at TIMESTAMP` column is set, and every query filters `WHERE deleted_at IS NULL` (or reads a view that does). History survives, audits work, and "undo" is an `UPDATE`.

## 4. UPSERT and RETURNING

"Insert this row; if it already exists, update it instead" is so common it has a name. Without it you need two statements and a race condition between them.

**ON CONFLICT ... DO UPDATE — the upsert**

```sql
CREATE TABLE daily_stats (day DATE PRIMARY KEY, orders INTEGER NOT NULL);
INSERT INTO daily_stats VALUES ('2024-06-01', 3);

INSERT INTO daily_stats (day, orders) VALUES ('2024-06-01', 1)
ON CONFLICT (day) DO UPDATE SET orders = orders + excluded.orders;   -- existing day: add

INSERT INTO daily_stats (day, orders) VALUES ('2024-06-02', 5)
ON CONFLICT (day) DO UPDATE SET orders = orders + excluded.orders;   -- new day: insert

SELECT * FROM daily_stats ORDER BY day;
```

<sub><b>Result</b></sub>

```text
-- 1 row affected

-- 1 row affected

-- 1 row affected

┌────────────┬────────┐
│ day        │ orders │
├────────────┼────────┤
│ 2024-06-01 │      4 │
│ 2024-06-02 │      5 │
└────────────┴────────┘
(2 rows)
```

**RETURNING hands back the rows you just changed**

```sql
INSERT INTO daily_stats (day, orders) VALUES ('2024-06-03', 2)
RETURNING day, orders;

UPDATE daily_stats SET orders = orders * 10 WHERE day = '2024-06-03'
RETURNING day, orders AS new_orders;
```

<sub><b>Result</b></sub>

```text
┌────────────┬────────┐
│ day        │ orders │
├────────────┼────────┤
│ 2024-06-03 │      2 │
└────────────┴────────┘
(1 row)

┌────────────┬────────────┐
│ day        │ new_orders │
├────────────┼────────────┤
│ 2024-06-03 │         20 │
└────────────┴────────────┘
(1 row)
```

| Code | What the database does |
|---|---|
| `ON CONFLICT (day)` | if inserting would violate the unique key on `day`... |
| `DO UPDATE SET orders = ...` | ...update the existing row instead. |
| `excluded.orders` | `excluded` is the row you *tried* to insert. `orders` alone is the row already there. |
| `RETURNING day, orders` | send back the final values — no second `SELECT` needed, and no race between the write and the read. |

| Task | SQLite | PostgreSQL | MySQL |
|---|---|---|---|
| Upsert | `ON CONFLICT (k) DO UPDATE` | `ON CONFLICT (k) DO UPDATE` | `ON DUPLICATE KEY UPDATE` |
| Insert or ignore | `ON CONFLICT DO NOTHING` | `ON CONFLICT DO NOTHING` | `INSERT IGNORE` |
| Get changed rows | `RETURNING` (3.35+) | `RETURNING` | `not supported` |
| Warehouses | `—` | `MERGE` (15+) | `—` |

> [!NOTE]
> BigQuery, Snowflake, SQL Server and PostgreSQL 15+ use the standard `MERGE` statement, which handles matched-update, not-matched-insert and even matched-delete in one statement. It is the workhorse of incremental data pipelines.

#### ✗ UPDATE without WHERE

**Wrong**

```sql
UPDATE products SET price = 0;
```

**Right**

```sql
UPDATE products SET price = 0
WHERE  product_id = 14;
```

Every product is now free. Preview with `SELECT` first, and run writes inside a transaction you can roll back.

#### ✗ INSERT without column names

**Wrong**

```sql
INSERT INTO customers
VALUES (24, 'X', ...);
```

**Right**

```sql
INSERT INTO customers
  (customer_id, name, country, signup_date)
VALUES (24, 'X', 'India', '2024-07-01');
```

Breaks — or worse, puts values in the wrong columns — the moment the table changes.

#### ✗ Read-then-write instead of upsert

**Wrong**

```sql
-- SELECT ... WHERE day = ?
-- if none: INSERT
-- else:    UPDATE
```

**Right**

```sql
INSERT ... ON CONFLICT (day)
DO UPDATE SET ...;
```

Two clients can both see "no row" and both insert — a duplicate-key error or double counting. The upsert is atomic.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `EASY` What does `excluded` refer to in an upsert?

**Q2.** `CODE` Write an UPDATE that sets every cancelled order's `ship_city` to NULL, returning the order ids it changed.

**Q3.** `MEDIUM` Why delete `order_items` before `orders`?

**Q4.** `TRICKY` An `UPDATE` reports 1,204 rows affected; your preview `SELECT COUNT(*)` said 12. What now?

### Interview Corner: What interviewers ask

**Q: What is an upsert and how do you write one?**

**A:** Insert-or-update in one atomic statement: `INSERT ... ON CONFLICT (key) DO UPDATE SET ...` in PostgreSQL and SQLite, `ON DUPLICATE KEY UPDATE` in MySQL, `MERGE` in SQL Server and warehouses. It avoids the race in read-then-write.

**Q: How do you update one table from another?**

**A:** `UPDATE t SET col = s.val FROM s WHERE s.key = t.key` (Postgres, SQLite), `UPDATE t JOIN s ON ... SET ...` (MySQL), a correlated subquery in `SET` (portable), or `MERGE`.

**Q: How do you safely run a large DELETE in production?**

**A:** Preview the count; run it in batches (`WHERE id IN (SELECT id ... LIMIT 10000)`) to keep locks and the transaction log small; do it inside a transaction; and prefer soft deletes for business data.

### Cheat Sheet: Revise this in 60 seconds

- **Insert** — `INSERT INTO t (cols) VALUES (...), (...)` — always name columns
- **Copy a query** — `INSERT INTO t (cols) SELECT ...`
- **Update** — `UPDATE t SET c = v WHERE ...` — preview with SELECT first
- **Update from** — `UPDATE t SET c = s.v FROM s WHERE s.k = t.k`
- **Delete** — `DELETE FROM t WHERE ...` — children before parents
- **Upsert** — `ON CONFLICT (k) DO UPDATE SET c = excluded.c`
- **Ignore duplicates** — `ON CONFLICT DO NOTHING`
- **See what changed** — `RETURNING cols`
- **Soft delete** — `deleted_at` column + filter, instead of DELETE

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

The row that the `INSERT` tried to add and that conflicted. The unqualified column names refer to the row already in the table.

</details>

<details><summary><b>Q2</b> answer</summary>

```sql
UPDATE orders
SET    ship_city = NULL
WHERE  status = 'cancelled' AND ship_city IS NOT NULL
RETURNING order_id, status;
```

<sub><b>Result</b></sub>

```text
┌──────────┬───────────┐
│ order_id │ status    │
├──────────┼───────────┤
│     1009 │ cancelled │
└──────────┴───────────┘
(1 row)
```

</details>

<details><summary><b>Q3</b> answer</summary>

`order_items.order_id` is a foreign key to `orders`. Deleting the parent first would leave orphan lines, so the database refuses. Either delete children first or declare `ON DELETE CASCADE` so the database does it for you.

</details>

<details><summary><b>Q4</b> answer</summary>

Do **not** commit. Roll back, then compare the two `WHERE` clauses — usually a missing bracket around an `OR`, or a join in the update that matched more rows than expected.

</details>

---

[← 25 Creating Tables and Constraints](25-creating-tables-and-constraints.md) · [Contents](../README.md) · [27 Transactions and ACID →](27-transactions-and-acid.md)
