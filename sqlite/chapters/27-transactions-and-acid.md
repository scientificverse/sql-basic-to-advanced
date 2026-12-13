# 27 Transactions and ACID

<sub>Level 6 · Building, Changing and Tuning · [Contents](../README.md)</sub>

A transaction makes several changes behave like one: all of them happen, or none do. It is what stops a bank transfer from removing money from one account without adding it to the other.

**In this chapter you will learn**

- `BEGIN`, `COMMIT`, `ROLLBACK` and savepoints
- What each letter of ACID promises
- Isolation levels and the anomalies they prevent
- Locks, deadlocks, and keeping transactions short

## 1. All or nothing

**The shape of every transaction**

```sql
BEGIN;
  UPDATE accounts SET balance = balance - 500 WHERE account_id = 1;
  UPDATE accounts SET balance = balance + 500 WHERE account_id = 2;
COMMIT;          -- both changes become permanent together
-- or:  ROLLBACK;  -- neither change ever happened
```

Between `BEGIN` and `COMMIT`, nobody else can see your changes, and if anything fails — a constraint, a crash, a power cut — the database undoes the partial work. Here is that happening for real, in Python, with a constraint that makes the second step fail:

**Atomicity, demonstrated**

```python
import sqlite3

con = sqlite3.connect(":memory:", isolation_level=None)      # we control transactions ourselves
con.execute("CREATE TABLE accounts (id INTEGER PRIMARY KEY, balance INTEGER CHECK (balance >= 0))")
con.execute("INSERT INTO accounts VALUES (1, 300), (2, 100)")

def transfer(amount):
    try:
        con.execute("BEGIN")
        con.execute("UPDATE accounts SET balance = balance + ? WHERE id = 2", (amount,))
        con.execute("UPDATE accounts SET balance = balance - ? WHERE id = 1", (amount,))
        con.execute("COMMIT")
        print(f"transfer {amount}: committed")
    except sqlite3.IntegrityError as e:
        con.execute("ROLLBACK")
        print(f"transfer {amount}: rolled back ({e})")
    print("   balances:", con.execute("SELECT id, balance FROM accounts").fetchall())

transfer(200)      # fine
transfer(500)      # account 1 would go negative -> the whole transfer is undone
```

<sub><b>Output</b></sub>

```text
transfer 200: committed
   balances: [(1, 100), (2, 300)]
transfer 500: rolled back (CHECK constraint failed: balance >= 0)
   balances: [(1, 100), (2, 300)]
```

In the second transfer, account 2 *had already been credited* when the debit failed. The `ROLLBACK` removed that credit too. Without the transaction, 500 rupees would have appeared from nowhere.

### Savepoints: a partial undo

**Roll back to a named point, keep the rest of the transaction**

```sql
SAVEPOINT before_price_change;
UPDATE products SET price = price * 2 WHERE category = 'books';
SELECT name, price FROM products WHERE category = 'books';
ROLLBACK TO before_price_change;            -- undo just this part
SELECT name, price FROM products WHERE category = 'books';
```

<sub><b>Result</b></sub>

```text
-- 3 rows affected

┌───────────────┬───────┐
│ name          │ price │
├───────────────┼───────┤
│ Clean Code    │   900 │
│ SQL Puzzles   │   798 │
│ Deep Learning │  2500 │
└───────────────┴───────┘
(3 rows)

┌───────────────┬───────┐
│ name          │ price │
├───────────────┼───────┤
│ Clean Code    │   450 │
│ SQL Puzzles   │   399 │
│ Deep Learning │  1250 │
└───────────────┴───────┘
(3 rows)
```

> [!NOTE]
> Every query block in this book actually runs inside a savepoint that is rolled back afterwards — that is how a chapter can delete rows without breaking the next chapter.

## 2. ACID

| Letter | Promise | In plain words | Protects against |
|---|---|---|---|
| **A**tomicity | all or nothing | a transaction cannot half-happen | partial updates after a crash |
| **C**onsistency | rules always hold | constraints are true before and after | a commit that breaks a CHECK or FK |
| **I**solation | transactions don't see each other's mess | concurrent work behaves (almost) as if run one at a time | reading half-finished changes |
| **D**urability | committed means saved | a commit survives a crash or power loss | losing data the user was told was saved |

## 3. Isolation and its anomalies

Perfect isolation (every transaction behaving as though it ran alone) is expensive, so databases offer weaker **isolation levels** that allow certain anomalies in exchange for speed.

| Anomaly | What happens |
|---|---|
| **Dirty read** | You read another transaction's change before it commits — and it then rolls back. |
| **Non-repeatable read** | You read a row twice in one transaction and get two different values. |
| **Phantom read** | You run the same `WHERE` twice and new rows have appeared. |
| **Lost update** | Two transactions read, both modify, both write — one change vanishes. |
| **Write skew** | Two transactions each check a rule, each write, and together they break it. |

| Level | Dirty | Non-repeatable | Phantom | Default in |
|---|---|---|---|---|
| `READ UNCOMMITTED` | possible | possible | possible | — |
| `READ COMMITTED` | no | possible | possible | PostgreSQL, Oracle, SQL Server |
| `REPEATABLE READ` | no | no | possible* | MySQL InnoDB |
| `SERIALIZABLE` | no | no | no | SQLite (single writer) |

*PostgreSQL's REPEATABLE READ also prevents phantoms. Here is isolation working between two real connections to the same database file:

**No dirty reads: the other connection sees the old value until COMMIT**

```python
import os, sqlite3, tempfile

path = os.path.join(tempfile.mkdtemp(), "shop_demo.db")
writer = sqlite3.connect(path, isolation_level=None)
writer.execute("PRAGMA journal_mode=WAL")
writer.execute("CREATE TABLE stock (sku TEXT PRIMARY KEY, qty INTEGER)")
writer.execute("INSERT INTO stock VALUES ('mug', 10)")

reader = sqlite3.connect(path, isolation_level=None)

writer.execute("BEGIN")
writer.execute("UPDATE stock SET qty = 0 WHERE sku = 'mug'")
print("writer sees (uncommitted):", writer.execute("SELECT qty FROM stock").fetchone()[0])
print("reader sees              :", reader.execute("SELECT qty FROM stock").fetchone()[0])

writer.execute("COMMIT")
print("after COMMIT, reader sees:", reader.execute("SELECT qty FROM stock").fetchone()[0])
```

<sub><b>Output</b></sub>

```text
writer sees (uncommitted): 0
reader sees              : 10
after COMMIT, reader sees: 0
```

## 4. Locks, deadlocks and long transactions

To provide isolation, databases lock rows (or, in SQLite, the whole database for writing). A **deadlock** is two transactions each holding a lock the other needs; the database detects it and kills one of them, which must then retry.

> [!IMPORTANT]
> **Keep transactions short.** Never wait for a user, an API call or a file upload while a transaction is open. Every second it stays open, its locks block other work and its snapshot holds back cleanup.

### The lost update, and two fixes

**Read-modify-write, done safely**

```sql
-- Lost update: both sessions read qty = 10, both write qty = 9. One sale disappears.
-- Fix 1: let the database do the arithmetic, atomically.
UPDATE stock SET qty = qty - 1 WHERE sku = 'mug' AND qty >= 1;

-- Fix 2: lock the row while you decide (PostgreSQL / MySQL).
BEGIN;
SELECT qty FROM stock WHERE sku = 'mug' FOR UPDATE;
UPDATE stock SET qty = 9 WHERE sku = 'mug';
COMMIT;
```

#### ✗ Autocommit for a multi-step change

**Wrong**

```sql
UPDATE accounts ... -1000;
-- app crashes here
UPDATE accounts ... +1000;
```

**Right**

```sql
BEGIN;
UPDATE accounts ... -1000;
UPDATE accounts ... +1000;
COMMIT;
```

Without a transaction, each statement commits on its own and a crash leaves money missing.

#### ✗ A transaction open across user think-time

**Wrong**

```sql
BEGIN;
SELECT ...;
-- wait for the user to click
UPDATE ...;
COMMIT;
```

**Right**

```sql
-- read, show the user, then:
BEGIN;
UPDATE ... WHERE version = :seen;
COMMIT;
```

Locks held for minutes block everyone else. Use **optimistic locking**: a `version` column checked in the `UPDATE`'s `WHERE`.

#### ✗ Read in app, write the computed value

**Wrong**

```sql
qty = SELECT qty ...;
UPDATE stock SET qty = :qty - 1;
```

**Right**

```sql
UPDATE stock
SET    qty = qty - 1
WHERE  qty >= 1;
```

Two sessions reading the same value write the same result — a lost update. Let the database compute it in one statement.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `EASY` A transfer debits account A, then the credit to B fails a CHECK. With a transaction, what is A's balance afterwards?

**Q2.** `MEDIUM` Which isolation anomaly is this? *You count today's orders twice in one report transaction and get 40, then 41.*

**Q3.** `MEDIUM` Why do deadlocks happen and how do you reduce them?

**Q4.** `TRICKY` What does durability actually require from the database?

### Interview Corner: What interviewers ask

**Q: Explain ACID.**

**A:** Atomicity — all or nothing. Consistency — constraints hold before and after. Isolation — concurrent transactions do not see each other's intermediate state (to the degree the isolation level promises). Durability — once committed, it survives a crash.

**Q: What are the isolation levels?**

**A:** Read uncommitted, read committed, repeatable read, serializable — each preventing more of dirty reads, non-repeatable reads and phantoms, at a cost in concurrency. Most OLTP systems default to read committed.

**Q: How do you prevent lost updates?**

**A:** Do the arithmetic in the `UPDATE` itself (`SET qty = qty - 1`), lock the row with `SELECT ... FOR UPDATE`, use optimistic locking with a version column, or run at serializable and retry on conflict.

**Q: Why is inserting a million rows one commit at a time slow?**

**A:** Each commit must be durably flushed to disk. One transaction around the whole batch pays that cost once — often a 100× speed-up.

### Cheat Sheet: Revise this in 60 seconds

- **Transaction** — `BEGIN; ... COMMIT;` or `ROLLBACK;`
- **Savepoint** — `SAVEPOINT s; ... ROLLBACK TO s;`
- **ACID** — atomic, consistent, isolated, durable
- **Anomalies** — dirty read, non-repeatable read, phantom, lost update, write skew
- **Default isolation** — READ COMMITTED (Postgres, SQL Server, Oracle)
- **Lost update fix** — `SET qty = qty - 1`, `FOR UPDATE`, or a version column
- **Deadlock** — consistent lock order + short transactions + retry
- **Batch writes** — one transaction around many inserts

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

Unchanged. The `ROLLBACK` undoes the debit as well — atomicity.

</details>

<details><summary><b>Q2</b> answer</summary>

A phantom read — a new row matching your `WHERE` was committed between the two reads. `REPEATABLE READ` in PostgreSQL or `SERIALIZABLE` anywhere prevents it; for a report, running both counts from one snapshot does too.

</details>

<details><summary><b>Q3</b> answer</summary>

Two transactions lock resources in opposite orders and each waits for the other. Reduce them by locking in a consistent order, keeping transactions short, and touching fewer rows per transaction. Applications must also be ready to retry the victim.

</details>

<details><summary><b>Q4</b> answer</summary>

That a commit is not acknowledged until the change is in non-volatile storage — usually the write-ahead log flushed with fsync. That is why commits cost real time, and why batching many inserts into one transaction is dramatically faster than one commit per row.

</details>

---

[← 26 INSERT, UPDATE, DELETE and UPSERT](26-insert-update-delete-and-upsert.md) · [Contents](../README.md) · [28 Indexes and the Query Planner →](28-indexes-and-the-query-planner.md)
