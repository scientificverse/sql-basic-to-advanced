# 25 Creating Tables and Constraints

<sub>Level 6 · Building, Changing and Tuning · [Contents](../README.md)</sub>

A table definition is a contract. Every constraint you write is a bug that can never happen, enforced by the database on every insert, forever, for free.

**In this chapter you will learn**

- `CREATE TABLE`: columns, types, defaults
- The six constraints: `PRIMARY KEY`, `FOREIGN KEY`, `NOT NULL`, `UNIQUE`, `CHECK`, `DEFAULT`
- Changing a table that already holds data: `ALTER TABLE`
- `DROP`, `TRUNCATE` and `DELETE` — and which one you can undo

## 1. A table that defends itself

**Every rule written down, in one place**

```sql
CREATE TABLE subscriptions (
    subscription_id  INTEGER PRIMARY KEY,
    customer_id      INTEGER NOT NULL REFERENCES customers(customer_id),
    plan             TEXT    NOT NULL CHECK (plan IN ('basic', 'pro', 'team')),
    seats            INTEGER NOT NULL DEFAULT 1 CHECK (seats >= 1),
    monthly_price    NUMERIC NOT NULL CHECK (monthly_price >= 0),
    started_on       DATE    NOT NULL,
    ended_on         DATE,
    CHECK (ended_on IS NULL OR ended_on >= started_on),
    UNIQUE (customer_id, plan, started_on)
);
INSERT INTO subscriptions (customer_id, plan, monthly_price, started_on)
VALUES (1, 'pro', 999, '2024-03-01');
SELECT * FROM subscriptions;
```

<sub><b>Result</b></sub>

```text
-- 1 row affected

┌─────────────────┬─────────────┬──────┬───────┬───────────────┬────────────┬──────────┐
│ subscription_id │ customer_id │ plan │ seats │ monthly_price │ started_on │ ended_on │
├─────────────────┼─────────────┼──────┼───────┼───────────────┼────────────┼──────────┤
│               1 │           1 │ pro  │     1 │           999 │ 2024-03-01 │ NULL     │
└─────────────────┴─────────────┴──────┴───────┴───────────────┴────────────┴──────────┘
(1 row)
```

| Code | What the database does |
|---|---|
| `subscription_id INTEGER PRIMARY KEY` | unique, never NULL. In SQLite an `INTEGER PRIMARY KEY` also auto-numbers itself if you leave it out. |
| `REFERENCES customers(customer_id)` | a foreign key: the customer must exist. |
| `CHECK (plan IN (...))` | only these three values are legal. A typo like `'Pro'` is refused. |
| `DEFAULT 1` | used when an `INSERT` does not mention the column — notice `seats` came out 1. |
| `CHECK (ended_on IS NULL OR ...)` | a **table** constraint: it can compare two columns of the same row. |
| `UNIQUE (customer_id, plan, started_on)` | a composite rule: the same subscription cannot be inserted twice. |

### Now try to break it

**An unknown plan**

```sql
INSERT INTO subscriptions (customer_id, plan, monthly_price, started_on)
VALUES (1, 'enterprise', 999, '2024-03-01');
```

<sub><b>Result</b></sub>

```text
Error: CHECK constraint failed: plan IN ('basic', 'pro', 'team')
```

**Ending before it started**

```sql
INSERT INTO subscriptions (customer_id, plan, monthly_price, started_on, ended_on)
VALUES (2, 'basic', 199, '2024-03-01', '2024-02-01');
```

<sub><b>Result</b></sub>

```text
Error: CHECK constraint failed: ended_on IS NULL OR ended_on >= started_on
```

**A customer who does not exist**

```sql
INSERT INTO subscriptions (customer_id, plan, monthly_price, started_on)
VALUES (999, 'basic', 199, '2024-03-01');
```

<sub><b>Result</b></sub>

```text
Error: FOREIGN KEY constraint failed
```

**The same subscription twice**

```sql
INSERT INTO subscriptions (customer_id, plan, monthly_price, started_on)
VALUES (1, 'pro', 999, '2024-03-01');
```

<sub><b>Result</b></sub>

```text
Error: UNIQUE constraint failed: subscriptions.customer_id, subscriptions.plan, subscriptions.started_on
```

> [!IMPORTANT]
> Four bad rows, four refusals, zero lines of application code. Validation in the application protects one code path; a constraint protects **every** path — the app, the admin script, the bulk import, the intern with a SQL console.

| Constraint | Guarantees | Costs |
|---|---|---|
| `PRIMARY KEY` | every row identifiable | an index (which you want anyway) |
| `NOT NULL` | the value is always present | nothing |
| `UNIQUE` | no duplicates in that column / combination | an index |
| `CHECK` | a row-level rule holds | a tiny check per write |
| `FOREIGN KEY` | the referenced row exists | a lookup per write (index the FK column!) |
| `DEFAULT` | a sensible value when none is given | nothing |

> [!NOTE]
> SQLite only enforces foreign keys after `PRAGMA foreign_keys = ON` (this book's database has it on). PostgreSQL and MySQL/InnoDB always enforce them. And SQLite's `STRICT` tables (3.37+) give you PostgreSQL-style type checking: `CREATE TABLE t (...) STRICT;`.

## 2. Choosing types and defaults

**STRICT tables only allow a few type names**

```sql
CREATE TABLE audit_log (
    log_id      INTEGER PRIMARY KEY,
    actor       TEXT    NOT NULL,
    action      TEXT    NOT NULL,
    created_at  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    amount      NUMERIC NOT NULL DEFAULT 0,
    amount_paise INTEGER GENERATED ALWAYS AS (CAST(ROUND(amount * 100) AS INTEGER)) STORED
) STRICT;
```

<sub><b>Result</b></sub>

```text
Error: unknown datatype for audit_log.created_at: "TIMESTAMP"
```

**Defaults, a computed (generated) column, and strict types**

```sql
CREATE TABLE audit_log (
    log_id       INTEGER PRIMARY KEY,
    actor        TEXT    NOT NULL,
    action       TEXT    NOT NULL,
    created_at   TEXT    NOT NULL DEFAULT CURRENT_TIMESTAMP,
    amount       REAL    NOT NULL DEFAULT 0,
    amount_paise INTEGER GENERATED ALWAYS AS (CAST(ROUND(amount * 100) AS INTEGER)) STORED
) STRICT;
INSERT INTO audit_log (actor, action, amount) VALUES ('anushka', 'refund', 12.5);
SELECT log_id, actor, action, LENGTH(created_at) AS ts_len, amount, amount_paise
FROM   audit_log;
```

<sub><b>Result</b></sub>

```text
-- 1 row affected

┌────────┬─────────┬────────┬────────┬────────┬──────────────┐
│ log_id │ actor   │ action │ ts_len │ amount │ amount_paise │
├────────┼─────────┼────────┼────────┼────────┼──────────────┤
│      1 │ anushka │ refund │     19 │   12.5 │         1250 │
└────────┴─────────┴────────┴────────┴────────┴──────────────┘
(1 row)
```

A `STRICT` table accepts only `INTEGER`, `REAL`, `TEXT`, `BLOB` and `ANY` — which is why the first attempt (with `TIMESTAMP` and `NUMERIC`) was rejected. That is the honest SQLite type system showing through. The **generated column** `amount_paise` is computed by the database from `amount` and can never disagree with it.

> [!TIP]
> `created_at ... DEFAULT CURRENT_TIMESTAMP` on every table is one of the cheapest good habits in database design. The first time someone asks "when did this row appear?" you will have the answer instead of a shrug.

## 3. Changing a table that already has data

**Add a column, rename a column, rename the table**

```sql
CREATE TABLE leads (lead_id INTEGER PRIMARY KEY, name TEXT NOT NULL);
INSERT INTO leads (name) VALUES ('Asha'), ('Ravi');

ALTER TABLE leads ADD COLUMN source TEXT NOT NULL DEFAULT 'web';
ALTER TABLE leads RENAME COLUMN name TO full_name;
ALTER TABLE leads RENAME TO prospects;

SELECT * FROM prospects;
```

<sub><b>Result</b></sub>

```text
-- 2 rows affected

┌─────────┬───────────┬────────┐
│ lead_id │ full_name │ source │
├─────────┼───────────┼────────┤
│       1 │ Asha      │ web    │
│       2 │ Ravi      │ web    │
└─────────┴───────────┴────────┘
(2 rows)
```

Adding a `NOT NULL` column to a table with rows **needs a `DEFAULT`** — otherwise the existing rows would immediately break the rule. Production databases add a column in three safe steps: add it nullable, backfill it in batches, then add the `NOT NULL` constraint.

| Task | SQLite | PostgreSQL | MySQL |
|---|---|---|---|
| Add column | `ALTER TABLE t ADD COLUMN c` | `same` | `same` |
| Drop column | `ALTER TABLE t DROP COLUMN c` (3.35+) | `same` | `same` |
| Change type | `rebuild the table` | `ALTER COLUMN c TYPE bigint` | `MODIFY COLUMN c BIGINT` |
| Add a constraint | `rebuild the table` | `ADD CONSTRAINT ...` | `ADD CONSTRAINT ...` |

> [!WARNING]
> On a large production table some `ALTER`s rewrite every row and lock the table while they do it. Adding a nullable column is usually instant; changing a type or adding a default to an old engine version may not be. Check before you run it at noon.

## 4. DROP, TRUNCATE, DELETE

| Statement | Removes | Undo with ROLLBACK? | Fires triggers? | Speed |
|---|---|---|---|---|
| `DELETE FROM t WHERE ...` | chosen rows | **yes** | yes | row by row |
| `DELETE FROM t` | every row, table stays | yes | yes | row by row |
| `TRUNCATE TABLE t` | every row, table stays | Postgres: yes · MySQL: no | no | instant |
| `DROP TABLE t` | the table itself | Postgres: yes · MySQL: no | no | instant |

SQLite has no `TRUNCATE`; `DELETE FROM t` with no `WHERE` is optimised to do the same job.

> [!WARNING]
> **Write the `WHERE` first.** Type `DELETE FROM orders WHERE ...` and fill in the condition *before* adding the `FROM` clause's table, or run the same condition as a `SELECT COUNT(*)` first. Every DBA has a story about the delete that ran before the `WHERE` was typed.

#### ✗ Validating only in the application

**Wrong**

```sql
-- app code: if plan not in [...]: error
```

**Right**

```sql
plan TEXT NOT NULL
  CHECK (plan IN ('basic','pro','team'))
```

The bulk import, the admin script and next year's microservice all skip your app code. The database sees every write.

#### ✗ No index on a foreign key

**Wrong**

```sql
customer_id INTEGER
  REFERENCES customers(customer_id)
```

**Right**

```sql
customer_id INTEGER
  REFERENCES customers(customer_id);
CREATE INDEX ix_sub_customer
  ON subscriptions(customer_id);
```

Every join and every parent delete has to find the children. Without an index that is a full scan of the child table each time. (Postgres does *not* create FK indexes automatically.)

#### ✗ Adding NOT NULL with no default

**Wrong**

```sql
ALTER TABLE leads
  ADD COLUMN source TEXT NOT NULL;
```

**Right**

```sql
ALTER TABLE leads
  ADD COLUMN source TEXT NOT NULL
  DEFAULT 'unknown';
```

The existing rows have no value for the new column, so the statement fails.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `EASY` Which constraint stops `seats = 0`, and which stops `seats = NULL`?

**Q2.** `TRICKY` Why does a CHECK constraint let NULL through?

**Q3.** `CODE` Write a `CREATE TABLE` for product price history: product, price, valid from, valid to (open-ended allowed), with sensible constraints.

**Q4.** `MEDIUM` DELETE versus TRUNCATE versus DROP?

### Interview Corner: What interviewers ask

**Q: What constraints do you know and why use them?**

**A:** Primary key, foreign key, unique, not null, check and default. They push data rules into the one place every write passes through, so invalid data cannot exist rather than having to be cleaned later.

**Q: How would you add a NOT NULL column to a billion-row table without downtime?**

**A:** Add it as nullable (a metadata-only change on modern engines), backfill in batches with a default, then add the NOT NULL constraint — in PostgreSQL, via a `CHECK ... NOT VALID` that is validated separately to avoid a long lock.

**Q: Surrogate key or natural key?**

**A:** Surrogate (`id`) as the primary key for stability and join speed, plus a `UNIQUE` constraint on the natural key so the real-world rule is still enforced.

### Cheat Sheet: Revise this in 60 seconds

- **Create** — `CREATE TABLE t (col TYPE constraints, ..., table_constraints)`
- **Constraints** — PK, FK (`REFERENCES`), NOT NULL, UNIQUE, CHECK, DEFAULT
- **CHECK and NULL** — NULL passes a CHECK — add NOT NULL too
- **Generated column** — `GENERATED ALWAYS AS (expr) STORED`
- **SQLite strict typing** — `... ) STRICT;`
- **Alter** — `ADD COLUMN`, `RENAME COLUMN`, `RENAME TO`, `DROP COLUMN`
- **NOT NULL on old rows** — needs a DEFAULT
- **Index FKs** — every foreign key column
- **DELETE / TRUNCATE / DROP** — rows, filterable / all rows, fast / the table

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

`CHECK (seats >= 1)` stops 0. `NOT NULL` stops NULL — a `CHECK` alone would *not*, because `NULL >= 1` is UNKNOWN and a CHECK only rejects FALSE.

</details>

<details><summary><b>Q2</b> answer</summary>

A CHECK fails only when its condition is FALSE. For NULL input it is UNKNOWN, which passes. If the value must be present, add `NOT NULL` as well. (A WHERE clause is the opposite: it keeps only TRUE.)

</details>

<details><summary><b>Q3</b> answer</summary>

One row per price period. The composite primary key stops two prices starting on the same day; the CHECKs keep the periods sane.

```sql
CREATE TABLE price_history (
    product_id  INTEGER NOT NULL REFERENCES products(product_id),
    price       REAL    NOT NULL CHECK (price > 0),
    valid_from  DATE    NOT NULL,
    valid_to    DATE,
    PRIMARY KEY (product_id, valid_from),
    CHECK (valid_to IS NULL OR valid_to > valid_from)
);
INSERT INTO price_history VALUES (1, 450, '2024-01-01', NULL);
SELECT * FROM price_history;
```

<sub><b>Result</b></sub>

```text
-- 1 row affected

┌────────────┬───────┬────────────┬──────────┐
│ product_id │ price │ valid_from │ valid_to │
├────────────┼───────┼────────────┼──────────┤
│          1 │   450 │ 2024-01-01 │ NULL     │
└────────────┴───────┴────────────┴──────────┘
(1 row)
```

</details>

<details><summary><b>Q4</b> answer</summary>

DELETE removes rows (optionally filtered), row by row, is logged, fires triggers and can be rolled back. TRUNCATE empties the whole table at once, fast, no row triggers, and in MySQL/Oracle cannot be rolled back. DROP removes the table definition too.

</details>

---

[← 24 Window Patterns Interviewers Ask For](24-window-patterns-interviewers-ask-for.md) · [Contents](../README.md) · [26 INSERT, UPDATE, DELETE and UPSERT →](26-insert-update-delete-and-upsert.md)
