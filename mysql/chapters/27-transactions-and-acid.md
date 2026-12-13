# 27 Transactions and ACID

<sub>Level 6 · Building, Changing and Tuning · [Contents](../README.md)</sub>

A transaction makes several changes behave like one: all of them happen, or none do. It is what stops a bank transfer from removing money from one account without adding it to the other.

**In this chapter you will learn**

- `START TRANSACTION`, `COMMIT`, `ROLLBACK` and savepoints
- What each letter of ACID promises
- Isolation levels, InnoDB's REPEATABLE READ snapshot, and the anomalies
- The MySQL trap: DDL commits your transaction for you

## 1. All or nothing

**The shape of every transaction**

```sql
START TRANSACTION;
  UPDATE accounts SET balance = balance - 500 WHERE account_id = 1;
  UPDATE accounts SET balance = balance + 500 WHERE account_id = 2;
COMMIT;          -- both changes become permanent together
-- or:  ROLLBACK;  -- neither change ever happened
```

Between `START TRANSACTION` (or `BEGIN`) and `COMMIT`, nobody else sees your changes, and if anything fails — a constraint, a crash, a power cut — the database undoes the partial work. Here is that happening for real, from Python, with a `CHECK` that makes the second step fail:

**Atomicity, demonstrated on the book's MySQL server**

```python
import pymysql

con = pymysql.connect(host="127.0.0.1", user="root", password="", autocommit=True)
cur = con.cursor()
cur.execute("DROP DATABASE IF EXISTS txdemo")
cur.execute("CREATE DATABASE txdemo")
cur.execute("USE txdemo")
cur.execute("CREATE TABLE accounts (id INT PRIMARY KEY, balance INT NOT NULL CHECK (balance >= 0))")
cur.execute("INSERT INTO accounts VALUES (1, 300), (2, 100)")

def transfer(amount):
    try:
        cur.execute("START TRANSACTION")
        cur.execute("UPDATE accounts SET balance = balance + %s WHERE id = 2", (amount,))
        cur.execute("UPDATE accounts SET balance = balance - %s WHERE id = 1", (amount,))
        cur.execute("COMMIT")
        print(f"transfer {amount}: committed")
    except pymysql.err.MySQLError as e:
        cur.execute("ROLLBACK")
        print(f"transfer {amount}: rolled back ({e.args[1]})")
    cur.execute("SELECT id, balance FROM accounts")
    print("   balances:", cur.fetchall())

transfer(200)      # fine
transfer(500)      # account 1 would go negative -> the whole transfer is undone
cur.execute("DROP DATABASE txdemo")
```

<sub><b>Output</b></sub>

```text
transfer 200: committed
   balances: ((1, 100), (2, 300))
transfer 500: rolled back (Check constraint 'accounts_chk_1' is violated.)
   balances: ((1, 100), (2, 300))
```

In the second transfer, account 2 *had already been credited* when the debit failed. The `ROLLBACK` removed that credit too. Without the transaction, 500 rupees would have appeared from nowhere.

### Savepoints: a partial undo

**Roll back to a named point, keep the rest of the transaction**

```sql
START TRANSACTION;
SAVEPOINT before_price_change;
UPDATE products SET price = price * 2 WHERE category = 'books';
SELECT name, price FROM products WHERE category = 'books';
ROLLBACK TO SAVEPOINT before_price_change;          -- undo just this part
SELECT name, price FROM products WHERE category = 'books';
COMMIT;
```

<sub><b>Result</b></sub>

```text
Query OK, 3 rows affected

+---------------+---------+
| name          | price   |
+---------------+---------+
| Clean Code    |  900.00 |
| SQL Puzzles   |  798.00 |
| Deep Learning | 2500.00 |
+---------------+---------+
3 rows in set

+---------------+---------+
| name          | price   |
+---------------+---------+
| Clean Code    |  450.00 |
| SQL Puzzles   |  399.00 |
| Deep Learning | 1250.00 |
+---------------+---------+
3 rows in set
```

## 2. The MySQL trap: DDL commits for you

In MySQL, every DDL statement — `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME` — performs an **implicit commit**: it silently commits whatever your transaction had done so far, then runs. A `ROLLBACK` after it has nothing left to undo.

**The delete survives the ROLLBACK**

```sql
START TRANSACTION;
DELETE FROM reviews WHERE rating IS NULL;          -- meant to be provisional...
CREATE TABLE review_audit (n INT);                 -- ...but this COMMITS the delete
ROLLBACK;                                          -- rolls back nothing
SELECT COUNT(*) AS unrated_reviews_left FROM reviews WHERE rating IS NULL;
```

<sub><b>Result</b></sub>

```text
Query OK, 2 rows affected

+----------------------+
| unrated_reviews_left |
+----------------------+
|                    0 |
+----------------------+
1 row in set
```

> [!WARNING]
> Never mix schema changes and data changes in one MySQL transaction expecting to roll back both. PostgreSQL can roll back DDL; MySQL cannot. Migrations that change a table *and* backfill data must be written so that each step is safe to have committed on its own.

## 3. ACID

| Letter | Promise | In plain words | Protects against |
|---|---|---|---|
| **A**tomicity | all or nothing | a transaction cannot half-happen | partial updates after a crash |
| **C**onsistency | rules always hold | constraints are true before and after | a commit that breaks a CHECK or FK |
| **I**solation | transactions don't see each other's mess | concurrent work behaves (almost) as if run one at a time | reading half-finished changes |
| **D**urability | committed means saved | a commit survives a crash or power loss | losing data the user was told was saved |

> [!NOTE]
> In MySQL all four depend on the **InnoDB** storage engine, which is the default. The old MyISAM engine has no transactions at all — a `ROLLBACK` on a MyISAM table does nothing. `SHOW CREATE TABLE` tells you which engine a table uses.

## 4. Isolation and its anomalies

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
| `REPEATABLE READ` | no | no | no* | **MySQL InnoDB** |
| `SERIALIZABLE` | no | no | no | — |

*InnoDB's REPEATABLE READ gives every transaction a **snapshot** taken at its first read, so plain `SELECT`s see neither other sessions' uncommitted changes nor their commits — until your own transaction ends. Here it is between two real connections:

**Two connections: no dirty read, and a stable snapshot**

```python
import pymysql

def connect():
    return pymysql.connect(host="127.0.0.1", user="root", password="", autocommit=True)

setup = connect().cursor()
setup.execute("DROP DATABASE IF EXISTS txdemo")
setup.execute("CREATE DATABASE txdemo")
setup.execute("CREATE TABLE txdemo.stock (sku VARCHAR(10) PRIMARY KEY, qty INT)")
setup.execute("INSERT INTO txdemo.stock VALUES ('mug', 10)")

writer, reader = connect().cursor(), connect().cursor()
def qty(cur):
    cur.execute("SELECT qty FROM txdemo.stock WHERE sku = 'mug'")
    return cur.fetchone()[0]

reader.execute("START TRANSACTION")
print("reader, first read          :", qty(reader))          # snapshot taken here

writer.execute("START TRANSACTION")
writer.execute("UPDATE txdemo.stock SET qty = 0 WHERE sku = 'mug'")
print("writer sees (uncommitted)   :", qty(writer))
print("reader sees                 :", qty(reader))          # no dirty read

writer.execute("COMMIT")
print("after COMMIT, reader sees   :", qty(reader))          # still its snapshot!
reader.execute("COMMIT")
print("reader's next transaction   :", qty(reader))
setup.execute("DROP DATABASE txdemo")
```

<sub><b>Output</b></sub>

```text
reader, first read          : 10
writer sees (uncommitted)   : 0
reader sees                 : 10
after COMMIT, reader sees   : 10
reader's next transaction   : 0
```

Line four is the InnoDB surprise: the writer has committed, yet the reader still sees 10, because its transaction reads from the snapshot it started with. That is what makes a long report consistent — and also why a transaction left open for hours keeps seeing hours-old data.

## 5. Locks, deadlocks and long transactions

Writes take row locks. A **deadlock** is two transactions each holding a lock the other needs; InnoDB detects it, kills one of them with error 1213 (*Deadlock found when trying to get lock; try restarting transaction*), and the application must retry.

> [!IMPORTANT]
> **Keep transactions short.** Never wait for a user, an API call or a file upload while a transaction is open. Every second it stays open, its locks block other work and its snapshot holds back InnoDB's cleanup of old row versions.

### The lost update, and two fixes

**Read-modify-write, done safely**

```sql
-- Lost update: both sessions read qty = 10, both write qty = 9. One sale disappears.
-- Fix 1: let the database do the arithmetic, atomically.
UPDATE stock SET qty = qty - 1 WHERE sku = 'mug' AND qty >= 1;

-- Fix 2: lock the row while you decide.
START TRANSACTION;
SELECT qty FROM stock WHERE sku = 'mug' FOR UPDATE;
UPDATE stock SET qty = 9 WHERE sku = 'mug';
COMMIT;
```

> [!TIP]
> A job queue in MySQL 8: `SELECT ... FOR UPDATE SKIP LOCKED LIMIT 1` lets many workers each grab a different pending row without waiting for one another.

#### ✗ Autocommit for a multi-step change

**Wrong**

```sql
UPDATE accounts ... -1000;
-- app crashes here
UPDATE accounts ... +1000;
```

**Right**

```sql
START TRANSACTION;
UPDATE accounts ... -1000;
UPDATE accounts ... +1000;
COMMIT;
```

MySQL autocommits each statement by default, so a crash between the two leaves money missing.

#### ✗ DDL inside a transaction you might roll back

**Wrong**

```sql
START TRANSACTION;
UPDATE ...;
ALTER TABLE ...;
ROLLBACK;
```

**Right**

```sql
-- schema change first, on its own;
-- then the data change in a transaction
```

The `ALTER` commits the `UPDATE` before it runs; the `ROLLBACK` undoes nothing.

#### ✗ A transaction open across user think-time

**Wrong**

```sql
START TRANSACTION;
SELECT ...;
-- wait for the user to click
UPDATE ...;
COMMIT;
```

**Right**

```sql
-- read, show the user, then:
UPDATE ... WHERE version = :seen;
```

Locks held for minutes block everyone else. Use **optimistic locking**: a `version` column checked in the `UPDATE`'s `WHERE`.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `EASY` A transfer debits account A, then the credit to B fails a CHECK. With a transaction, what is A's balance afterwards?

**Q2.** `MEDIUM` You run `START TRANSACTION; UPDATE ...; TRUNCATE TABLE log; ROLLBACK;`. Is the UPDATE undone?

**Q3.** `TRICKY` A report transaction in MySQL counts today's orders twice and gets 40 both times, although a new order was committed in between. Bug or feature?

**Q4.** `MEDIUM` Why is inserting a million rows one commit at a time so slow?

### Interview Corner: What interviewers ask

**Q: Explain ACID.**

**A:** Atomicity — all or nothing. Consistency — constraints hold before and after. Isolation — concurrent transactions do not see each other's intermediate state (to the degree the isolation level promises). Durability — once committed, it survives a crash.

**Q: What is MySQL's default isolation level, and what does it guarantee?**

**A:** REPEATABLE READ (InnoDB). Plain reads use a consistent snapshot from the transaction's first read, so they never see dirty data, non-repeatable reads or phantoms; locking reads (`FOR UPDATE`) use next-key locks to block phantoms. PostgreSQL, Oracle and SQL Server default to READ COMMITTED.

**Q: How do you prevent lost updates?**

**A:** Do the arithmetic in the `UPDATE` itself (`SET qty = qty - 1`), lock the row with `SELECT ... FOR UPDATE`, or use optimistic locking with a version column — and retry on deadlock (error 1213).

**Q: Can you roll back a CREATE TABLE in MySQL?**

**A:** No. DDL causes an implicit commit — of itself and of any earlier work in the transaction. PostgreSQL supports transactional DDL; MySQL does not.

### Cheat Sheet: Revise this in 60 seconds

- **Transaction** — `START TRANSACTION; ... COMMIT;` or `ROLLBACK;`
- **Autocommit** — on by default — each statement commits alone
- **Savepoint** — `SAVEPOINT s; ... ROLLBACK TO SAVEPOINT s;`
- **DDL** — implicitly commits — cannot be rolled back in MySQL
- **ACID** — atomic, consistent, isolated, durable — InnoDB, not MyISAM
- **Default isolation** — REPEATABLE READ with a snapshot per transaction
- **Lost update fix** — `SET qty = qty - 1`, `FOR UPDATE`, or a version column
- **Deadlock** — error 1213 — consistent lock order + short transactions + retry
- **Queues** — `FOR UPDATE SKIP LOCKED`

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

Unchanged. The `ROLLBACK` undoes the debit as well — atomicity.

</details>

<details><summary><b>Q2</b> answer</summary>

No. `TRUNCATE` is DDL, and DDL in MySQL implicitly commits the open transaction before it runs. By the time `ROLLBACK` executes there is nothing to roll back.

</details>

<details><summary><b>Q3</b> answer</summary>

Feature: InnoDB's default REPEATABLE READ reads from the snapshot taken at the transaction's first read, so both counts agree — exactly what a consistent report needs. Commit and start a new transaction to see the new order.

</details>

<details><summary><b>Q4</b> answer</summary>

Each commit must be durably flushed to disk (InnoDB's redo log, fsync). One transaction around the batch pays that cost once — often a 100× speed-up.

</details>

---

[← 26 INSERT, UPDATE, DELETE and UPSERT](26-insert-update-delete-and-upsert.md) · [Contents](../README.md) · [28 Indexes and the Query Planner →](28-indexes-and-the-query-planner.md)
