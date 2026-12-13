# 26 INSERT, UPDATE, DELETE and UPSERT

<sub>Level 6 · Building, Changing and Tuning · [Contents](../README.md)</sub>

Changing data is where SQL stops being harmless. These statements are short, powerful and irreversible once committed — so this chapter is as much about habits as about syntax.

**In this chapter you will learn**

- `INSERT` one row, many rows, and the result of a query
- `UPDATE` and `DELETE` with a `WHERE`, a subquery or a join
- UPSERT in MySQL: `ON DUPLICATE KEY UPDATE`, `INSERT IGNORE` and `REPLACE`
- Seeing what changed without `RETURNING`, and the preview-first habit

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
Query OK, 1 row affected

Query OK, 2 rows affected

+-------------+--------------+-----------------+---------+---------+----------+
| customer_id | name         | email           | city    | country | segment  |
+-------------+--------------+-----------------+---------+---------+----------+
|          21 | Uma Krishnan | uma@example.com | Madurai | India   | consumer |
|          22 | Victor Hugo  | NULL            | NULL    | France  | NULL     |
|          23 | Wen Li       | NULL            | NULL    | China   | NULL     |
+-------------+--------------+-----------------+---------+---------+----------+
3 rows in set
```

> [!IMPORTANT]
> **Always name the columns** in an `INSERT`. `INSERT INTO customers VALUES (...)` depends on the column order, which silently breaks when someone adds a column. Columns you leave out get their `DEFAULT`, or NULL.

### INSERT ... SELECT — copying the result of a query

**Fill a table from a query**

```sql
CREATE TABLE vip_customers (customer_id INT PRIMARY KEY, revenue DECIMAL(12,2), tagged_on DATE);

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
Query OK, 4 rows affected

+-------------+----------+------------+
| customer_id | revenue  | tagged_on  |
+-------------+----------+------------+
|           7 | 42361.70 | 2024-07-01 |
|          17 | 26355.35 | 2024-07-01 |
|           4 | 25660.50 | 2024-07-01 |
|           1 | 25533.60 | 2024-07-01 |
+-------------+----------+------------+
4 rows in set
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
+------------+-----------------+---------+
| product_id | name            | price   |
+------------+-----------------+---------+
|         10 | Wooden Puzzle   |  699.00 |
|         11 | Building Blocks | 1499.00 |
+------------+-----------------+---------+
2 rows in set

+------------+-----------------+---------+
| product_id | name            | price   |
+------------+-----------------+---------+
|         10 | Wooden Puzzle   |  768.90 |
|         11 | Building Blocks | 1648.90 |
+------------+-----------------+---------+
2 rows in set
```

1. **Preview**: run the `WHERE` as a `SELECT` and look at the rows and the count.
2. **Change**: run the `UPDATE` with exactly the same `WHERE`.
3. **Check**: `Query OK, N rows affected` must equal the preview count. If not, roll back.

### Updating from another table

**UPDATE ... JOIN — MySQL's way to update from another table**

```sql
ALTER TABLE customers ADD COLUMN lifetime_orders INT NOT NULL DEFAULT 0;

UPDATE customers AS c
JOIN  (SELECT customer_id, COUNT(*) AS n FROM orders GROUP BY customer_id) AS t
      ON t.customer_id = c.customer_id
SET    c.lifetime_orders = t.n;

SELECT customer_id, name, lifetime_orders
FROM   customers ORDER BY lifetime_orders DESC, customer_id LIMIT 5;
```

<sub><b>Result</b></sub>

```text
Query OK, 16 rows affected

+-------------+---------------+-----------------+
| customer_id | name          | lifetime_orders |
+-------------+---------------+-----------------+
|           7 | Gopal Iyer    |               8 |
|           5 | Elena Rossi   |               6 |
|          17 | Quentin Blake |               6 |
|           9 | Ivan Petrov   |               5 |
|           6 | Farah Khan    |               4 |
+-------------+---------------+-----------------+
5 rows in set
```

MySQL writes this as an `UPDATE` with a `JOIN`. PostgreSQL and SQLite use `UPDATE ... FROM`, SQL Server allows both, and a correlated subquery in `SET` works everywhere — slowly. Note that the affected count is 16, not 20: customers with no orders matched nothing in the join, so their 0 default stayed.

> [!WARNING]
> `UPDATE` with no `WHERE` changes **every row**. Turn on safe-updates mode in your client (`SET SQL_SAFE_UPDATES = 1;`) and MySQL refuses an `UPDATE` or `DELETE` that does not filter on a key.

## 3. DELETE

**Preview the count, delete, confirm**

```sql
SELECT COUNT(*) AS will_delete FROM reviews WHERE rating IS NULL;

DELETE FROM reviews WHERE rating IS NULL;

SELECT COUNT(*) AS remaining_unrated FROM reviews WHERE rating IS NULL;
```

<sub><b>Result</b></sub>

```text
+-------------+
| will_delete |
+-------------+
|           2 |
+-------------+
1 row in set

Query OK, 2 rows affected

+-------------------+
| remaining_unrated |
+-------------------+
|                 0 |
+-------------------+
1 row in set
```

**Deleting a parent that still has children**

```sql
DELETE FROM orders WHERE order_id = 1001;
```

<sub><b>Result</b></sub>

```text
ERROR 1451: Cannot delete or update a parent row: a foreign key constraint fails (`shop`.`order_items`, CONSTRAINT `fk_items_order` FOREIGN KEY (`order_id`) REFERENCES `orders` (`order_id`))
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
Query OK, 1 row affected

Query OK, 1 row affected

Query OK, 1 row affected

+-------------+
| still_there |
+-------------+
|           0 |
+-------------+
1 row in set
```

> [!TIP]
> In real systems, important rows are rarely deleted. They are **soft-deleted**: a `deleted_at DATETIME` column is set, and every query filters `WHERE deleted_at IS NULL` (or reads a view that does). History survives, audits work, and "undo" is an `UPDATE`.

## 4. UPSERT: insert, or update if it already exists

"Insert this row; if it already exists, update it instead" is so common it has a name. Without it you need two statements and a race condition between them. MySQL offers three variants:

**ON DUPLICATE KEY UPDATE — MySQL's upsert**

```sql
CREATE TABLE daily_stats (day DATE PRIMARY KEY, orders INT NOT NULL);
INSERT INTO daily_stats VALUES ('2024-06-01', 3);

INSERT INTO daily_stats (day, orders) VALUES ('2024-06-01', 1) AS new
ON DUPLICATE KEY UPDATE orders = daily_stats.orders + new.orders;   -- existing day: add

INSERT INTO daily_stats (day, orders) VALUES ('2024-06-02', 5) AS new
ON DUPLICATE KEY UPDATE orders = daily_stats.orders + new.orders;   -- new day: insert

SELECT * FROM daily_stats ORDER BY day;
```

<sub><b>Result</b></sub>

```text
Query OK, 1 row affected

Query OK, 2 rows affected

+------------+--------+
| day        | orders |
+------------+--------+
| 2024-06-01 |      4 |
| 2024-06-02 |      5 |
+------------+--------+
2 rows in set
```

| Code | What MySQL does |
|---|---|
| `VALUES (...) AS new` | gives the row you are *trying* to insert a name (MySQL 8.0.19+). Older code writes `VALUES(orders)` instead — now deprecated. |
| `ON DUPLICATE KEY UPDATE` | if the insert would violate the primary key *or any unique key*, update the existing row instead. |
| `daily_stats.orders + new.orders` | the existing value plus the incoming one. |
| `2 rows affected` | MySQL's convention: 1 = inserted, **2 = updated**, 0 = unchanged. The count tells you which branch happened. |

**INSERT IGNORE and REPLACE**

```sql
INSERT IGNORE INTO daily_stats VALUES ('2024-06-01', 99);     -- duplicate: skipped, warned
REPLACE INTO daily_stats VALUES ('2024-06-02', 7);            -- duplicate: delete + insert
SELECT * FROM daily_stats ORDER BY day;
```

<sub><b>Result</b></sub>

```text
Query OK, 0 rows affected
Warning (Code 1062): Duplicate entry '2024-06-01' for key 'daily_stats.PRIMARY'

+------------+--------+
| day        | orders |
+------------+--------+
| 2024-06-01 |      4 |
| 2024-06-02 |      7 |
+------------+--------+
2 rows in set
```

> [!WARNING]
> `INSERT IGNORE` ignores **every** error it can, not just duplicates — a wrong type or a too-long string becomes a silently-mangled row and a warning. `REPLACE` *deletes* the old row and inserts a new one: it fires delete triggers, cascades foreign keys, and changes `AUTO_INCREMENT` ids. Prefer `ON DUPLICATE KEY UPDATE`, which only does what it says.

### Seeing what changed

MySQL has no `RETURNING` clause (PostgreSQL, SQLite and MariaDB do). Instead you ask afterwards, on the same connection:

**LAST_INSERT_ID() and ROW_COUNT()**

```sql
CREATE TABLE tickets (ticket_id INT AUTO_INCREMENT PRIMARY KEY, subject VARCHAR(40));
INSERT INTO tickets (subject) VALUES ('refund please'), ('wrong size');
SELECT LAST_INSERT_ID() AS first_new_id, ROW_COUNT() AS rows_inserted;
```

<sub><b>Result</b></sub>

```text
Query OK, 2 rows affected

+--------------+---------------+
| first_new_id | rows_inserted |
+--------------+---------------+
|            1 |             2 |
+--------------+---------------+
1 row in set
```

> [!NOTE]
> `LAST_INSERT_ID()` returns the **first** id of the most recent multi-row insert on *your* connection — never another user's — so it is safe under concurrency. For anything more, `SELECT` the rows back inside the same transaction.

| Task | MySQL | PostgreSQL | SQLite |
|---|---|---|---|
| Upsert | `ON DUPLICATE KEY UPDATE` | `ON CONFLICT (k) DO UPDATE` | `ON CONFLICT (k) DO UPDATE` |
| Insert or skip | `INSERT IGNORE` | `ON CONFLICT DO NOTHING` | `ON CONFLICT DO NOTHING` |
| Get changed rows | `LAST_INSERT_ID()` + `SELECT` | `RETURNING` | `RETURNING` (3.35+) |
| Update from a table | `UPDATE t JOIN s ... SET` | `UPDATE ... FROM` | `UPDATE ... FROM` |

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
INSERT ... AS new
ON DUPLICATE KEY UPDATE ...;
```

Two clients can both see "no row" and both insert — a duplicate-key error or double counting. The upsert is atomic.

#### ✗ REPLACE as an upsert

**Wrong**

```sql
REPLACE INTO daily_stats
VALUES (...);
```

**Right**

```sql
INSERT INTO daily_stats ... AS new
ON DUPLICATE KEY UPDATE ...;
```

`REPLACE` deletes the old row first: child rows with `ON DELETE CASCADE` vanish, and any column you did not supply is reset to its default.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `EASY` An upsert reports `Query OK, 2 rows affected`. What happened?

**Q2.** `CODE` Write an UPDATE that sets every cancelled order's `ship_city` to NULL, then show which orders it changed.

**Q3.** `MEDIUM` Why delete `order_items` and `payments` before `orders`?

**Q4.** `TRICKY` An `UPDATE` reports 1,204 rows affected; your preview `SELECT COUNT(*)` said 12. What now?

### Interview Corner: What interviewers ask

**Q: How do you write an upsert in MySQL?**

**A:** `INSERT INTO t (...) VALUES (...) AS new ON DUPLICATE KEY UPDATE col = new.col` — it fires on the primary key or any unique key. `INSERT IGNORE` skips duplicates (and every other error), and `REPLACE` deletes then inserts. PostgreSQL uses `ON CONFLICT`, SQL Server and warehouses use `MERGE`.

**Q: How do you update one table from another in MySQL?**

**A:** `UPDATE t JOIN s ON s.key = t.key SET t.col = s.val`, often joining to a derived table of aggregates. A correlated subquery in `SET` works on every engine but is slower.

**Q: How do you safely run a large DELETE in production?**

**A:** Preview the count; delete in batches (`DELETE ... WHERE ... LIMIT 10000` in a loop) to keep locks and the undo log small; do it inside transactions; and prefer soft deletes for business data.

### Cheat Sheet: Revise this in 60 seconds

- **Insert** — `INSERT INTO t (cols) VALUES (...), (...)` — always name columns
- **Copy a query** — `INSERT INTO t (cols) SELECT ...`
- **Update** — `UPDATE t SET c = v WHERE ...` — preview with SELECT first
- **Update from** — `UPDATE t JOIN s ON ... SET t.c = s.v`
- **Delete** — `DELETE FROM t WHERE ...` — children before parents
- **Upsert** — `... VALUES (...) AS new ON DUPLICATE KEY UPDATE c = new.c`
- **Skip duplicates** — `INSERT IGNORE` (ignores *all* errors — careful)
- **Avoid** — `REPLACE` as an upsert — it deletes first
- **What changed** — `ROW_COUNT()`, `LAST_INSERT_ID()` — no `RETURNING`
- **Soft delete** — `deleted_at` column + filter, instead of DELETE

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

The row already existed and was updated. MySQL reports 1 for an insert, 2 for an update and 0 when the update changed nothing.

</details>

<details><summary><b>Q2</b> answer</summary>

No `RETURNING` in MySQL: run the `UPDATE`, then `SELECT` with the same condition.

```sql
UPDATE orders
SET    ship_city = NULL
WHERE  status = 'cancelled' AND ship_city IS NOT NULL;
SELECT order_id, status, ship_city FROM orders WHERE status = 'cancelled';
```

<sub><b>Result</b></sub>

```text
Query OK, 1 row affected

+----------+-----------+-----------+
| order_id | status    | ship_city |
+----------+-----------+-----------+
|     1009 | cancelled | NULL      |
|     1024 | cancelled | NULL      |
|     1059 | cancelled | NULL      |
+----------+-----------+-----------+
3 rows in set
```

</details>

<details><summary><b>Q3</b> answer</summary>

Both have foreign keys to `orders`. Deleting the parent first would leave orphans, so InnoDB refuses (error 1451). Either delete children first or declare `ON DELETE CASCADE` so the database does it for you.

</details>

<details><summary><b>Q4</b> answer</summary>

Do **not** commit. Roll back, then compare the two `WHERE` clauses — usually a missing bracket around an `OR`, or a join in the update that matched more rows than expected.

</details>

---

[← 25 Creating Tables and Constraints](25-creating-tables-and-constraints.md) · [Contents](../README.md) · [27 Transactions and ACID →](27-transactions-and-acid.md)
