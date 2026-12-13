# 28 Indexes and the Query Planner

<sub>Level 6 · Building, Changing and Tuning · [Contents](../README.md)</sub>

An index is the reason a database can find one row among a billion in a millisecond. This chapter shows what an index is, how to read MySQL's query plans, and which queries an index can and cannot help.

**In this chapter you will learn**

- What a B-tree index is, and how InnoDB stores a table
- Reading `EXPLAIN FORMAT=TREE` and `EXPLAIN ANALYZE`
- Composite indexes, the leftmost-prefix rule, and MySQL's skip scan
- Covering indexes, functional indexes, and what indexes cost

## 1. What an index is

> **Imagine This**  
> The index at the back of a textbook. To find "recursion" you do not read all 400 pages — you look it up in a sorted list that tells you *page 212*. A database index is exactly that: a sorted copy of one or more columns, each entry pointing at the row it came from.

<p align="center"><img src="../images/28-indexes-and-the-query-planner-1.png" alt="A B-tree index on order_id (simplified). To find 1027 the engine reads three nodes, not sixty rows (purple = the path wa" width="723"></p>

<sub>A B-tree index on `order_id` (simplified). To find 1027 the engine reads three nodes, not sixty rows (purple = the path walked, orange = found). With a billion rows it reads only a handful of levels — that is the whole magic: O(log n) instead of O(n).</sub>

| Without an index | With an index |
|---|---|
| **Table scan**: read every row and test it | **Index lookup**: walk the tree to the matches |
| cost grows with the table: O(n) | cost grows with the tree height: O(log n) |
| fine for 10,000 rows, painful for 100 million | fast at any size, for selective filters |

> [!NOTE]
> InnoDB stores every table **as** a B-tree on its primary key (a *clustered index*): the rows live in the leaves, in primary-key order. Every other (*secondary*) index stores its columns plus the primary key, and finds the full row by a second lookup in the clustered tree. That is why a short primary key keeps every index small.

## 2. Reading a query plan

`EXPLAIN FORMAT=TREE` shows the plan MySQL chose without running the query. Read it from the most indented line outwards: the innermost lines run first and feed the lines above them.

**Before: a table scan, then a filter**

```sql
EXPLAIN FORMAT=TREE
SELECT * FROM orders WHERE order_date = '2024-03-05';
```

<sub><b>Result</b></sub>

```text
-> Filter: (orders.order_date = DATE'2024-03-05')  (cost=6.25 rows=6)
    -> Table scan on orders  (cost=6.25 rows=60)
```

**After: an index lookup — and the estimated rows fall from 60 to 1**

```sql
CREATE INDEX ix_orders_date ON orders (order_date);

EXPLAIN FORMAT=TREE
SELECT * FROM orders WHERE order_date = '2024-03-05';
```

<sub><b>Result</b></sub>

```text
-> Index lookup on orders using ix_orders_date (order_date=DATE'2024-03-05')  (cost=0.35 rows=1)
```

**A column we never indexed — already using an index**

```sql
EXPLAIN FORMAT=TREE
SELECT * FROM orders WHERE customer_id = 7;
```

<sub><b>Result</b></sub>

```text
-> Index lookup on orders using fk_orders_customer (customer_id=7)  (cost=1.55 rows=8)
```

`fk_orders_customer` is an index we never created: **InnoDB automatically indexes every foreign-key column**, because it needs one to check the constraint cheaply. (PostgreSQL does not — there you must create it yourself.)

| Plan line | Means | Good or bad? |
|---|---|---|
| `Table scan on t` | reads every row | fine on small tables; the warning sign on big ones |
| `Index lookup on t using ix (col=…)` | seeks to equal values | what you want |
| `Index range scan on t using ix over (…)` | reads one sorted slice of the index | good |
| `Covering index …` | answered from the index alone, never touches the table | best |
| `Sort: …` | had to sort; no index in that order | costly when big |
| `Filter: (…)` | a condition checked row by row after reading | fine after a good access path |

### EXPLAIN ANALYZE: what actually happened

**Runs the query and reports real rows and times**

```sql
EXPLAIN ANALYZE
SELECT * FROM orders WHERE order_date >= '2024-06-01';
```

<sub><b>Result</b></sub>

```text
-> Index range scan on orders using ix_orders_date over ('2024-06-01' <= order_date), with index condition: (orders.order_date >= DATE'2024-06-01')  (cost=4.76 rows=10) (actual time=0.0431..0.0533 rows=10 loops=1)
```

`EXPLAIN ANALYZE` (MySQL 8.0.18+) **executes** the query and adds `actual time=…` and `rows=…` to every step. The times change from run to run; what matters is comparing the estimated `rows=` with the actual ones. A big mismatch means MySQL's statistics are stale and it may be choosing a bad plan — `ANALYZE TABLE orders;` refreshes them.

## 3. Composite indexes and the leftmost-prefix rule

**Both columns used: equality on the first, a range on the second**

```sql
CREATE INDEX ix_orders_status_date ON orders (status, order_date);

EXPLAIN FORMAT=TREE
SELECT order_id FROM orders WHERE status = 'completed' AND order_date >= '2024-05-01';
```

<sub><b>Result</b></sub>

```text
-> Filter: ((orders.`status` = 'completed') and (orders.order_date >= DATE'2024-05-01'))  (cost=3.69 rows=17)
    -> Covering index range scan on orders using ix_orders_status_date over (status = 'completed' AND '2024-05-01' <= order_date)  (cost=3.69 rows=17)
```

> [!IMPORTANT]
> A composite index on `(a, b, c)` is sorted by `a`, then `b` within `a`, then `c`. It serves filters on `a`, on `a + b`, or on `a + b + c` — a **leftmost prefix** — just as a phone book sorted by surname then first name finds *Rao, Anushka* instantly but not everyone called *Anushka*. Put **equality** columns first and the **range** column last.

**Only the second column — MySQL 8's skip scan**

```sql
DROP INDEX ix_orders_date ON orders;

EXPLAIN FORMAT=TREE
SELECT order_id FROM orders WHERE order_date >= '2024-05-01';
```

<sub><b>Result</b></sub>

```text
-> Filter: (orders.order_date >= DATE'2024-05-01')  (cost=0.423..8.03 rows=19)
    -> Covering index skip scan on orders using ix_orders_status_date over '2024-05-01' <= order_date  (cost=0.423..8.03 rows=19)
```

With `status` missing from the filter, the leftmost-prefix rule says the index cannot be used to seek. MySQL 8 has a trick: a **skip scan**. Because `status` has only four values, it does four small range scans — one per status — and stitches them together. It is a real optimisation for low-cardinality leading columns, not a licence to ignore column order: with a million different values in the first column, skipping would be hopeless.

## 4. Covering indexes

**Every column the query needs is in the index**

```sql
CREATE INDEX ix_items_product_qty ON order_items (product_id, quantity);

EXPLAIN FORMAT=TREE
SELECT product_id, SUM(quantity) FROM order_items GROUP BY product_id;
```

<sub><b>Result</b></sub>

```text
-> Group aggregate: sum(order_items.quantity)  (cost=27.9 rows=13)
    -> Covering index scan on order_items using ix_items_product_qty  (cost=14.1 rows=138)
```

The query needs only `product_id` and `quantity`, both in the index, so MySQL never touches the table — a *covering* index scan — and because the index is already sorted by `product_id`, it groups without sorting. This is why `SELECT *` hurts: it makes a covering index impossible.

## 5. Indexes that cannot help — and functional indexes

**A function on the column: back to a table scan, even with an index on order_date**

```sql
EXPLAIN FORMAT=TREE
SELECT * FROM orders WHERE YEAR(order_date) = 2024 AND MONTH(order_date) = 5;
```

<sub><b>Result</b></sub>

```text
-> Filter: ((year(orders.order_date) = 2024) and (month(orders.order_date) = 5))  (cost=6.25 rows=60)
    -> Table scan on orders  (cost=6.25 rows=60)
```

**The same question, written sargably: an index range scan**

```sql
EXPLAIN FORMAT=TREE
SELECT * FROM orders WHERE order_date >= '2024-05-01' AND order_date < '2024-06-01';
```

<sub><b>Result</b></sub>

```text
-> Index range scan on orders using ix_orders_date over ('2024-05-01' <= order_date < '2024-06-01'), with index condition: ((orders.order_date >= DATE'2024-05-01') and (orders.order_date < DATE'2024-06-01'))  (cost=4.76 rows=10)
```

When you genuinely must filter on an expression, MySQL 8 can index the expression itself — a **functional index**. Note the double brackets:

**A functional index (MySQL 8.0.13+)**

```sql
CREATE INDEX ix_orders_month ON orders ((DATE_FORMAT(order_date, '%Y-%m')));

EXPLAIN FORMAT=TREE
SELECT * FROM orders WHERE DATE_FORMAT(order_date, '%Y-%m') = '2024-05';
```

<sub><b>Result</b></sub>

```text
-> Index lookup on orders using ix_orders_month (date_format(order_date,_utf8mb4'%Y-%m')='2024-05')  (cost=1.75 rows=10)
```

| Pattern | Can an index help? | Why |
|---|---|---|
| `WHERE col = ?` | yes | a lookup |
| `WHERE col BETWEEN ? AND ?` | yes | a range scan of a sorted slice |
| `WHERE col LIKE 'abc%'` | yes | the prefix is a range |
| `WHERE col LIKE '%abc'` | no | matches are scattered through the order |
| `WHERE f(col) = ?` | no — unless you index `(f(col))` | the index stores `col`, not `f(col)` |
| `WHERE a = ? OR b = ?` | sometimes (index merge) | two different orders |
| a filter matching 40% of rows | usually not | scanning is cheaper than 40% random lookups |

## 6. What indexes cost

Indexes are not free. Every `INSERT`, every `UPDATE` of an indexed column and every `DELETE` must also update every index, and each index takes disk and buffer-pool memory.

| Operation | Time | Space | Why |
|---|---|---|---|
| Read with a good index | O(log n) | — | a few page reads |
| Read without one | O(n) | — | every page |
| Insert, per index | O(log n) extra | index size | each index must be updated |
| Too many indexes | slower writes | more storage | and the optimiser has more to consider |

<sub>Index for the queries you actually run. A table with 15 indexes on a write-heavy workload is usually 10 indexes too many.</sub>

> [!TIP]
> Before dropping an index you suspect is unused, make it **invisible**: `ALTER TABLE orders ALTER INDEX ix_orders_date INVISIBLE;`. The optimiser stops using it but MySQL keeps maintaining it, so if something gets slow you can make it `VISIBLE` again instantly instead of rebuilding it.

> [!NOTE]
> In a columnar **warehouse** (BigQuery, Snowflake, Redshift) there are usually no indexes at all. Speed comes from reading only the needed columns, **partitioning** by date and **clustering** by common filter columns. "Select only the columns you need and filter on the partition column" replaces nearly everything in this chapter.

#### ✗ Wrong column order in a composite index

**Wrong**

```sql
CREATE INDEX ix ON orders (order_date, status);
-- queries: status = ? AND date range
```

**Right**

```sql
CREATE INDEX ix ON orders (status, order_date);
```

With the range column first, the equality column cannot narrow the scan. Equality first, range last.

#### ✗ Indexing a low-selectivity column alone

**Wrong**

```sql
CREATE INDEX ix ON orders (status);
```

**Right**

```sql
CREATE INDEX ix ON orders (status, order_date);
```

With four values, each covers a quarter of the table; a scan is often cheaper. Combine it with the column you filter or sort on next. (MySQL has no partial indexes.)

#### ✗ Hiding the column inside a function

**Wrong**

```sql
WHERE YEAR(order_date) = 2024
```

**Right**

```sql
WHERE order_date >= '2024-01-01'
  AND order_date <  '2025-01-01'
```

The function stops any index on `order_date` being used. Rewrite the range, or index the expression.

#### ✗ Indexing every foreign key by hand

**Wrong**

```sql
CREATE INDEX ix ON orders (customer_id);
```

**Right**

```sql
-- InnoDB already created one
SHOW INDEX FROM orders;
```

InnoDB adds an index for each foreign key automatically; a second one only costs writes.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `MEDIUM` An index exists on `(customer_id, order_date)`. Which of these can seek into it?

```sql
-- A: WHERE customer_id = 7
-- B: WHERE order_date = '2024-03-01'
-- C: WHERE customer_id = 7 AND order_date > '2024-03-01'
-- D: WHERE customer_id > 5 AND order_date = '2024-03-01'
```

**Q2.** `TRICKY` Why can a query get **slower** after adding an index?

**Q3.** `CODE` Write the index that lets this query use a covering index: `SELECT order_date, COUNT(*) FROM orders WHERE channel = 'mobile' GROUP BY order_date`.

**Q4.** `EASY` What does `Table scan` in a plan tell you, and when is it fine?

### Interview Corner: What interviewers ask

**Q: How does an index speed up a query?**

**A:** It keeps a sorted B-tree of the indexed columns with pointers to the rows, so the engine can seek to matching values in O(log n) instead of scanning all n rows. It also returns rows already sorted, which can remove a sort or speed up a `GROUP BY`.

**Q: What is a clustered index?**

**A:** In InnoDB, the primary key B-tree whose leaves *are* the table rows. Secondary indexes store the primary key as their row pointer, so a lookup through a secondary index usually needs a second lookup in the clustered index — unless the index covers the query.

**Q: What is a composite index and does column order matter?**

**A:** An index on several columns, sorted lexicographically. It serves any leftmost prefix; put equality-filtered columns first and the range or sort column last. MySQL 8's skip scan can sometimes use a later column when the leading one has very few values.

**Q: A query is slow. What do you do?**

**A:** Read the plan (`EXPLAIN FORMAT=TREE`, then `EXPLAIN ANALYZE`); look for table scans of big tables, bad row estimates, sorts and temporary tables. Then: make filters sargable, add or reorder an index, select fewer columns, pre-aggregate before joining, refresh statistics. Measure after each change.

### Cheat Sheet: Revise this in 60 seconds

- **Index** — sorted B-tree of columns + row pointers; O(log n) lookups
- **InnoDB** — table = clustered index on the PK; secondary indexes carry the PK
- **Plan** — `EXPLAIN FORMAT=TREE` (estimate), `EXPLAIN ANALYZE` (actual)
- **FK columns** — InnoDB indexes them automatically
- **Composite `(a, b)`** — serves `a` or `a + b`; `b` alone only via skip scan
- **Column order** — equality first, range/sort last
- **Covering** — all needed columns in the index — no table access
- **Functional index** — `CREATE INDEX ix ON t ((f(col)))`
- **Kills index use** — `f(col)`, leading `%`, low selectivity
- **Before dropping** — `ALTER INDEX ix INVISIBLE` first

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

A and C fully. B not by seeking (MySQL might skip-scan if `customer_id` had few values; with many it will not). D uses only the `customer_id` part — after a range on the first column, the second column is no longer sorted within it.

</details>

<details><summary><b>Q2</b> answer</summary>

Writes always get slower (one more structure to maintain). Reads can too if the optimiser chooses the index for a filter that matches a large share of rows — many random lookups instead of one sequential scan — usually because its statistics are stale. Run `ANALYZE TABLE`, and compare estimates with `EXPLAIN ANALYZE`.

</details>

<details><summary><b>Q3</b> answer</summary>

Equality column first, then the grouped column — so the index both filters and is already in grouping order.

```sql
CREATE INDEX ix_orders_channel_date ON orders (channel, order_date);
EXPLAIN FORMAT=TREE
SELECT order_date, COUNT(*) FROM orders
WHERE  channel = 'mobile' GROUP BY order_date;
```

<sub><b>Result</b></sub>

```text
-> Group aggregate: count(0)  (cost=5.49 rows=7.75)
    -> Covering index lookup on orders using ix_orders_channel_date (channel='mobile')  (cost=2.89 rows=26)
```

</details>

<details><summary><b>Q4</b> answer</summary>

MySQL reads every row of that table. It is fine for small tables, for queries that need most of the rows anyway, and in warehouses where scans are the design. It is the red flag on a large table queried for a handful of rows.

</details>

---

[← 27 Transactions and ACID](27-transactions-and-acid.md) · [Contents](../README.md) · [29 Data Modelling: Normal Forms and Star Schemas →](29-data-modelling-normal-forms-and-star-schemas.md)
