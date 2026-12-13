# 25 Creating Tables and Constraints

<sub>Level 6 · Building, Changing and Tuning · [Contents](../README.md)</sub>

A table definition is a contract. Every constraint you write is a bug that can never happen, enforced by the database on every insert, forever, for free.

**In this chapter you will learn**

- `CREATE TABLE`: columns, types, defaults, `AUTO_INCREMENT`
- The six constraints — and the MySQL trap that silently drops a foreign key
- Changing a table that already holds data: `ALTER TABLE`
- `DROP`, `TRUNCATE` and `DELETE` — and which one you can undo

## 1. A table that defends itself

**Every rule written down, in one place**

```sql
CREATE TABLE subscriptions (
    subscription_id  INT           NOT NULL AUTO_INCREMENT,
    customer_id      INT           NOT NULL,
    plan             VARCHAR(10)   NOT NULL,
    seats            INT           NOT NULL DEFAULT 1,
    monthly_price    DECIMAL(8,2)  NOT NULL,
    started_on       DATE          NOT NULL,
    ended_on         DATE,
    PRIMARY KEY (subscription_id),
    CONSTRAINT fk_sub_customer FOREIGN KEY (customer_id) REFERENCES customers (customer_id),
    CONSTRAINT ck_sub_plan     CHECK (plan IN ('basic', 'pro', 'team')),
    CONSTRAINT ck_sub_seats    CHECK (seats >= 1),
    CONSTRAINT ck_sub_price    CHECK (monthly_price >= 0),
    CONSTRAINT ck_sub_dates    CHECK (ended_on IS NULL OR ended_on >= started_on),
    CONSTRAINT uq_sub          UNIQUE (customer_id, plan, started_on)
);
INSERT INTO subscriptions (customer_id, plan, monthly_price, started_on)
VALUES (1, 'pro', 999, '2024-03-01');
SELECT * FROM subscriptions;
```

<sub><b>Result</b></sub>

```text
Query OK, 1 row affected

+-----------------+-------------+------+-------+---------------+------------+----------+
| subscription_id | customer_id | plan | seats | monthly_price | started_on | ended_on |
+-----------------+-------------+------+-------+---------------+------------+----------+
|               1 |           1 | pro  |     1 |        999.00 | 2024-03-01 | NULL     |
+-----------------+-------------+------+-------+---------------+------------+----------+
1 row in set
```

| Code | What MySQL does |
|---|---|
| `subscription_id INT ... AUTO_INCREMENT` | MySQL numbers new rows for you when you leave the column out; `LAST_INSERT_ID()` tells you the number. |
| `PRIMARY KEY (subscription_id)` | unique and never NULL. |
| `CONSTRAINT fk_... FOREIGN KEY ... REFERENCES` | the customer must exist. Written as a separate line — see the warning below. |
| `CONSTRAINT ck_sub_plan CHECK (...)` | only these three values are legal. Naming each constraint makes the error message say *which* rule broke. |
| `DEFAULT 1` | used when an `INSERT` does not mention the column — `seats` came out 1. |
| `CHECK (ended_on IS NULL OR ...)` | a **table** constraint: it compares two columns of the same row. |
| `UNIQUE (customer_id, plan, started_on)` | a composite rule: the same subscription cannot be inserted twice. |

### Now try to break it

**An unknown plan**

```sql
INSERT INTO subscriptions (customer_id, plan, monthly_price, started_on)
VALUES (1, 'enterprise', 999, '2024-03-01');
```

<sub><b>Result</b></sub>

```text
ERROR 3819: Check constraint 'ck_sub_plan' is violated.
```

**Ending before it started**

```sql
INSERT INTO subscriptions (customer_id, plan, monthly_price, started_on, ended_on)
VALUES (2, 'basic', 199, '2024-03-01', '2024-02-01');
```

<sub><b>Result</b></sub>

```text
ERROR 3819: Check constraint 'ck_sub_dates' is violated.
```

**A customer who does not exist**

```sql
INSERT INTO subscriptions (customer_id, plan, monthly_price, started_on)
VALUES (999, 'basic', 199, '2024-03-01');
```

<sub><b>Result</b></sub>

```text
ERROR 1452: Cannot add or update a child row: a foreign key constraint fails (`shop`.`subscriptions`, CONSTRAINT `fk_sub_customer` FOREIGN KEY (`customer_id`) REFERENCES `customers` (`customer_id`))
```

**The same subscription twice**

```sql
INSERT INTO subscriptions (customer_id, plan, monthly_price, started_on)
VALUES (1, 'pro', 999, '2024-03-01');
```

<sub><b>Result</b></sub>

```text
ERROR 1062: Duplicate entry '1-pro-2024-03-01' for key 'subscriptions.uq_sub'
```

**A date that does not exist**

```sql
INSERT INTO subscriptions (customer_id, plan, monthly_price, started_on)
VALUES (3, 'basic', 199, '2024-02-30');
```

<sub><b>Result</b></sub>

```text
ERROR 1292: Incorrect date value: '2024-02-30' for column 'started_on' at row 1
```

> [!IMPORTANT]
> Five bad rows, five refusals, zero lines of application code. Validation in the application protects one code path; a constraint protects **every** path — the app, the admin script, the bulk import, the intern with a SQL console. And because the constraints have names, each error says exactly which rule was broken.

| Constraint | Guarantees | Costs |
|---|---|---|
| `PRIMARY KEY` | every row identifiable | an index (InnoDB stores the table in this order) |
| `NOT NULL` | the value is always present | nothing |
| `UNIQUE` | no duplicates in that column / combination | an index |
| `CHECK` | a row-level rule holds (enforced since MySQL 8.0.16) | a tiny check per write |
| `FOREIGN KEY` | the referenced row exists | a lookup per write; InnoDB indexes the column for you |
| `DEFAULT` | a sensible value when none is given | nothing |

### The MySQL trap: a foreign key that silently isn't

In standard SQL — and in PostgreSQL and SQLite — you can write `REFERENCES` right next to a column. MySQL 8.4 **accepts that syntax and ignores it**: no foreign key is created, no warning is given, and orphans walk straight in.

**An orphan row, accepted without complaint**

```sql
CREATE TABLE notes (
    note_id      INT PRIMARY KEY,
    customer_id  INT NOT NULL REFERENCES customers (customer_id),   -- looks like a FK...
    body         VARCHAR(100)
);
INSERT INTO notes VALUES (1, 999, 'customer 999 does not exist');
SELECT * FROM notes;
```

<sub><b>Result</b></sub>

```text
Query OK, 1 row affected

+---------+-------------+-----------------------------+
| note_id | customer_id | body                        |
+---------+-------------+-----------------------------+
|       1 |         999 | customer 999 does not exist |
+---------+-------------+-----------------------------+
1 row in set
```

**Proof: MySQL created no foreign key at all**

```sql
SELECT COUNT(*) AS foreign_keys_on_notes
FROM   information_schema.referential_constraints
WHERE  constraint_schema = 'shop' AND table_name = 'notes';
```

<sub><b>Result</b></sub>

```text
+-----------------------+
| foreign_keys_on_notes |
+-----------------------+
|                     0 |
+-----------------------+
1 row in set
```

> [!WARNING]
> **In MySQL, always declare foreign keys as a separate line** — `FOREIGN KEY (customer_id) REFERENCES customers (customer_id)` — as the `shop` schema does. Then check with `SHOW CREATE TABLE`. (The MySQL 9 releases finally enforce the column-level form; 8.4 LTS, the version most servers run, does not.)

## 2. Choosing types and defaults

**AUTO_INCREMENT, defaults and a generated column**

```sql
CREATE TABLE audit_log (
    log_id       INT           NOT NULL AUTO_INCREMENT PRIMARY KEY,
    actor        VARCHAR(40)   NOT NULL,
    action       VARCHAR(20)   NOT NULL,
    amount       DECIMAL(10,2) NOT NULL DEFAULT 0,
    created_at   DATETIME      NOT NULL DEFAULT CURRENT_TIMESTAMP,
    amount_paise INT GENERATED ALWAYS AS (ROUND(amount * 100)) STORED
);
INSERT INTO audit_log (actor, action, amount) VALUES ('anushka', 'refund', 12.5);
SELECT log_id, actor, action, amount, amount_paise,
       created_at IS NOT NULL AS has_timestamp
FROM   audit_log;
```

<sub><b>Result</b></sub>

```text
Query OK, 1 row affected

+--------+---------+--------+--------+--------------+---------------+
| log_id | actor   | action | amount | amount_paise | has_timestamp |
+--------+---------+--------+--------+--------------+---------------+
|      1 | anushka | refund |  12.50 |         1250 |             1 |
+--------+---------+--------+--------+--------------+---------------+
1 row in set
```

`log_id` was numbered automatically, `created_at` was filled with the current time, and `amount_paise` is a **generated column**: MySQL computes it from `amount` and it can never disagree with it. (The timestamp itself is not printed, because it would change every time this book is built.)

> [!TIP]
> `created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP` on every table is one of the cheapest good habits in database design. MySQL can also maintain an *updated* time for you: `updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP`.

## 3. Changing a table that already has data

**Add a column, rename it, widen it, rename the table**

```sql
CREATE TABLE leads (lead_id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(40) NOT NULL);
INSERT INTO leads (name) VALUES ('Asha'), ('Ravi');

ALTER TABLE leads ADD COLUMN source VARCHAR(10) NOT NULL DEFAULT 'web';
ALTER TABLE leads RENAME COLUMN name TO full_name;
ALTER TABLE leads MODIFY COLUMN full_name VARCHAR(80) NOT NULL;
RENAME TABLE leads TO prospects;

SELECT * FROM prospects;
```

<sub><b>Result</b></sub>

```text
Query OK, 2 rows affected

+---------+-----------+--------+
| lead_id | full_name | source |
+---------+-----------+--------+
|       1 | Asha      | web    |
|       2 | Ravi      | web    |
+---------+-----------+--------+
2 rows in set
```

Adding a `NOT NULL` column to a table with rows **needs a `DEFAULT`** — otherwise the existing rows would immediately break the rule. Production databases add a column in three safe steps: add it nullable, backfill it in batches, then make it `NOT NULL`.

| Task | MySQL | PostgreSQL | SQLite |
|---|---|---|---|
| Add column | `same` | `same` | `ALTER TABLE t ADD COLUMN c` |
| Drop column | `same` | `same` | `ALTER TABLE t DROP COLUMN c` |
| Change type | `MODIFY COLUMN c BIGINT` | `ALTER COLUMN c TYPE bigint` | `rebuild the table` |
| Rename table | `RENAME TABLE t TO u` (or ALTER) | `same` | `ALTER TABLE t RENAME TO u` |
| See the definition | `SHOW CREATE TABLE t` | `\d t` | `.schema t` |

> [!WARNING]
> On a large table some `ALTER`s copy every row and block writes while they do it. MySQL 8 can add a column `INSTANT`ly and do many changes `INPLACE`; ask for it explicitly — `ALTER TABLE t ADD COLUMN c INT, ALGORITHM=INSTANT;` — and MySQL errors instead of quietly falling back to a slow copy. Check before you run it at noon.

## 4. DROP, TRUNCATE, DELETE

| Statement | Removes | Undo with ROLLBACK? | Fires triggers? | Speed |
|---|---|---|---|---|
| `DELETE FROM t WHERE ...` | chosen rows | **yes** | yes | row by row |
| `DELETE FROM t` | every row, table stays | yes | yes | row by row |
| `TRUNCATE TABLE t` | every row; resets `AUTO_INCREMENT` | **no** — it commits | no | instant |
| `DROP TABLE t` | the table itself | **no** — it commits | no | instant |

In MySQL, `TRUNCATE` and `DROP` are DDL, and **every DDL statement commits the transaction** you are in — including the changes you made before it. Chapter 27 shows that happening. `TRUNCATE` is also refused on a table that other tables point at with foreign keys:

**TRUNCATE on a referenced table**

```sql
TRUNCATE TABLE customers;
```

<sub><b>Result</b></sub>

```text
ERROR 1701: Cannot truncate a table referenced in a foreign key constraint (`shop`.`orders`, CONSTRAINT `fk_orders_customer`)
```

> [!WARNING]
> **Write the `WHERE` first.** Run the condition as a `SELECT COUNT(*)` before turning it into a `DELETE`. Every DBA has a story about the delete that ran before the `WHERE` was typed. (MySQL Workbench's *safe updates* mode refuses an `UPDATE` or `DELETE` without a key in the `WHERE` — leave it on.)

#### ✗ Column-level REFERENCES in MySQL

**Wrong**

```sql
customer_id INT
  REFERENCES customers(customer_id)
```

**Right**

```sql
customer_id INT NOT NULL,
FOREIGN KEY (customer_id)
  REFERENCES customers(customer_id)
```

MySQL 8.4 parses the left form and silently creates **no** foreign key. Only the table-level form is enforced.

#### ✗ Validating only in the application

**Wrong**

```sql
-- app code: if plan not in [...]: error
```

**Right**

```sql
CONSTRAINT ck_plan
  CHECK (plan IN ('basic','pro','team'))
```

The bulk import, the admin script and next year's microservice all skip your app code. The database sees every write.

#### ✗ Adding NOT NULL with no default

**Wrong**

```sql
ALTER TABLE leads
  ADD COLUMN source VARCHAR(10) NOT NULL;
```

**Right**

```sql
ALTER TABLE leads
  ADD COLUMN source VARCHAR(10) NOT NULL
  DEFAULT 'unknown';
```

Without a default MySQL fills existing rows with `''` — an empty string pretending to be data.

#### ✗ Unnamed constraints

**Wrong**

```sql
CHECK (seats >= 1)
```

**Right**

```sql
CONSTRAINT ck_sub_seats
  CHECK (seats >= 1)
```

MySQL invents names like `subscriptions_chk_2`, and the error message says only that — useless to the person reading the log at 3 a.m.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `EASY` Which constraint stops `seats = 0`, and which stops `seats = NULL`?

**Q2.** `TRICKY` Why does a CHECK constraint let NULL through?

**Q3.** `CODE` Write a `CREATE TABLE` for product price history: product, price, valid from, valid to (open-ended allowed), with sensible, named constraints.

**Q4.** `MEDIUM` DELETE versus TRUNCATE versus DROP in MySQL?

### Interview Corner: What interviewers ask

**Q: What constraints do you know and why use them?**

**A:** Primary key, foreign key, unique, not null, check and default. They push data rules into the one place every write passes through, so invalid data cannot exist rather than having to be cleaned later. In MySQL, remember CHECK is enforced only from 8.0.16, and foreign keys only in their table-level form.

**Q: How would you add a NOT NULL column to a billion-row MySQL table without downtime?**

**A:** Add it as nullable with `ALGORITHM=INSTANT` (metadata only), backfill in batches, then make it NOT NULL — or use an online schema-change tool such as gh-ost or pt-online-schema-change, which copy the table in the background and swap it in.

**Q: Surrogate key or natural key?**

**A:** Surrogate (`id INT AUTO_INCREMENT`) as the primary key for stability and join speed — in InnoDB the primary key is also the physical order of the table, so a short, increasing key is ideal — plus a `UNIQUE` constraint on the natural key so the real-world rule is still enforced.

### Cheat Sheet: Revise this in 60 seconds

- **Create** — `CREATE TABLE t (col TYPE ..., PRIMARY KEY (...), CONSTRAINT ... )`
- **Auto id** — `id INT NOT NULL AUTO_INCREMENT`; `LAST_INSERT_ID()`
- **Foreign key** — table-level `FOREIGN KEY (c) REFERENCES t (c)` — never column-level in 8.4
- **CHECK and NULL** — NULL passes a CHECK — add NOT NULL too
- **Name constraints** — `CONSTRAINT ck_... CHECK (...)` — readable errors
- **Generated column** — `GENERATED ALWAYS AS (expr) STORED`
- **Alter** — `ADD COLUMN`, `RENAME COLUMN`, `MODIFY COLUMN`, `RENAME TABLE`
- **Inspect** — `SHOW CREATE TABLE t`, `DESCRIBE t`
- **DELETE / TRUNCATE / DROP** — rows, undoable / all rows, commits / the table, commits

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

`CHECK (seats >= 1)` stops 0. `NOT NULL` stops NULL — a `CHECK` alone would *not*, because `NULL >= 1` is UNKNOWN and a CHECK only rejects FALSE.

</details>

<details><summary><b>Q2</b> answer</summary>

A CHECK fails only when its condition is FALSE. For NULL input it is UNKNOWN, which passes. If the value must be present, add `NOT NULL` as well. (A WHERE clause is the opposite: it keeps only TRUE.)

</details>

<details><summary><b>Q3</b> answer</summary>

One row per price period. The composite primary key stops two prices starting on the same day; the CHECKs keep the periods sane; the foreign key is on its own line.

```sql
CREATE TABLE price_history (
    product_id  INT           NOT NULL,
    price       DECIMAL(10,2) NOT NULL,
    valid_from  DATE          NOT NULL,
    valid_to    DATE,
    PRIMARY KEY (product_id, valid_from),
    CONSTRAINT fk_ph_product FOREIGN KEY (product_id) REFERENCES products (product_id),
    CONSTRAINT ck_ph_price   CHECK (price > 0),
    CONSTRAINT ck_ph_dates   CHECK (valid_to IS NULL OR valid_to > valid_from)
);
INSERT INTO price_history VALUES (1, 450, '2024-01-01', NULL);
SELECT * FROM price_history;
```

<sub><b>Result</b></sub>

```text
Query OK, 1 row affected

+------------+--------+------------+----------+
| product_id | price  | valid_from | valid_to |
+------------+--------+------------+----------+
|          1 | 450.00 | 2024-01-01 | NULL     |
+------------+--------+------------+----------+
1 row in set
```

</details>

<details><summary><b>Q4</b> answer</summary>

DELETE removes rows (optionally filtered) one by one, fires triggers and can be rolled back. TRUNCATE empties the whole table instantly, resets `AUTO_INCREMENT`, fires no triggers, cannot be rolled back (it commits) and is refused if other tables reference it. DROP removes the table definition too.

</details>

---

[← 24 Window Patterns Interviewers Ask For](24-window-patterns-interviewers-ask-for.md) · [Contents](../README.md) · [26 INSERT, UPDATE, DELETE and UPSERT →](26-insert-update-delete-and-upsert.md)
