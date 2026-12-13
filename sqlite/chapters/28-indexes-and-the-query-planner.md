# 28 Indexes and the Query Planner

<sub>Level 6 · Building, Changing and Tuning · [Contents](../README.md)</sub>

An index is the reason a database can find one row among a billion in a millisecond. This chapter shows what an index is, how to read a query plan, and which queries an index can and cannot help.

**In this chapter you will learn**

- What a B-tree index is, drawn
- Reading `EXPLAIN QUERY PLAN`: SCAN versus SEARCH
- Composite indexes and the leftmost-prefix rule
- Covering indexes, what indexes cost, and when not to add one

## 1. What an index is

> **Imagine This**  
> The index at the back of a textbook. To find "recursion" you do not read all 400 pages — you look it up in a sorted list that tells you *page 212*. A database index is exactly that: a sorted copy of one or more columns, each entry pointing at the row it came from.

<p align="center"><img src="../images/28-indexes-and-the-query-planner-1.png" alt="A B-tree index on order_id (simplified). To find 1027 the engine reads three nodes, not sixty rows (purple = the path wa" width="723"></p>

<sub>A B-tree index on `order_id` (simplified). To find 1027 the engine reads three nodes, not sixty rows (purple = the path walked, orange = found). With a billion rows it reads only a handful of levels — that is the whole magic: O(log n) instead of O(n).</sub>

| Without an index | With an index |
|---|---|
| **Scan**: read every row and test it | **Search**: walk the tree straight to the matches |
| cost grows with the table: O(n) | cost grows with the tree height: O(log n) |
| fine for 10,000 rows, painful for 100 million | fast at any size, for selective filters |

## 2. Reading a query plan

**Before: SCAN means read the whole table**

```sql
EXPLAIN QUERY PLAN
SELECT * FROM orders WHERE customer_id = 7;
```

<sub><b>Result</b></sub>

```text
QUERY PLAN
`--SCAN orders
```

**After: SEARCH ... USING INDEX**

```sql
CREATE INDEX ix_orders_customer ON orders(customer_id);

EXPLAIN QUERY PLAN
SELECT * FROM orders WHERE customer_id = 7;
```

<sub><b>Result</b></sub>

```text
QUERY PLAN
`--SEARCH orders USING INDEX ix_orders_customer (customer_id=?)
```

| Plan says | Means | Good or bad? |
|---|---|---|
| `SCAN orders` | reads every row | fine on small tables; the warning sign on big ones |
| `SEARCH t USING INDEX ix (col=?)` | seeks into the index | what you want |
| `USING COVERING INDEX` | answered from the index alone, never touches the table | best |
| `USE TEMP B-TREE FOR ORDER BY` | had to sort, no index in that order | costly when big |
| `USE TEMP B-TREE FOR GROUP BY` | had to sort to group | costly when big |

Every engine has its version: PostgreSQL's `EXPLAIN ANALYZE` actually runs the query and reports real timings and row counts per step, which is the single most useful performance tool there is. Look for **Seq Scan** on a big table, estimated rows wildly different from actual rows, and a **Sort** or **Hash** that spills to disk.

## 3. Composite indexes and the leftmost-prefix rule

**Both columns used: equality on the first, a range on the second**

```sql
CREATE INDEX ix_orders_status_date ON orders(status, order_date);

EXPLAIN QUERY PLAN
SELECT order_id FROM orders WHERE status = 'completed' AND order_date >= '2024-05-01';
```

<sub><b>Result</b></sub>

```text
QUERY PLAN
`--SEARCH orders USING COVERING INDEX ix_orders_status_date (status=? AND order_date>?)
```

**Only the second column: the index cannot be used for seeking**

```sql
EXPLAIN QUERY PLAN
SELECT order_id FROM orders WHERE order_date >= '2024-05-01';
```

<sub><b>Result</b></sub>

```text
QUERY PLAN
`--SCAN orders USING COVERING INDEX ix_orders_status_date
```

Read that plan carefully: `SCAN ... USING COVERING INDEX` means the engine reads the **whole** index from start to end — cheaper than reading the table, because the index is smaller, but still a full scan. Compare it with the `SEARCH` above, which jumped straight to the completed orders from May onwards.

> [!IMPORTANT]
> A composite index on `(a, b, c)` is sorted by `a`, then `b` within `a`, then `c`. It can serve filters on `a`, on `a + b`, or on `a + b + c` — a **leftmost prefix** — but not on `b` alone, just as a phone book sorted by surname then first name cannot find everyone called *Priya*. Put **equality** columns first and the **range** column last.

## 4. Covering indexes

**Every column the query needs is in the index**

```sql
CREATE INDEX ix_items_product_qty ON order_items(product_id, quantity);

EXPLAIN QUERY PLAN
SELECT product_id, SUM(quantity) FROM order_items GROUP BY product_id;
```

<sub><b>Result</b></sub>

```text
QUERY PLAN
`--SCAN order_items USING COVERING INDEX ix_items_product_qty
```

The query needs only `product_id` and `quantity`, both in the index, so the engine never touches the table at all — and because the index is already sorted by `product_id`, it can group without sorting. This is why `SELECT *` hurts: it makes a covering index impossible.

## 5. Indexes that cannot help

**A function on the column: SCAN again**

```sql
EXPLAIN QUERY PLAN
SELECT * FROM orders WHERE strftime('%Y-%m', order_date) = '2024-05';
```

<sub><b>Result</b></sub>

```text
QUERY PLAN
`--SCAN orders
```

**The same question, written sargably (with an index on order_date)**

```sql
EXPLAIN QUERY PLAN
SELECT * FROM orders WHERE order_date >= '2024-05-01' AND order_date < '2024-06-01';
```

<sub><b>Result</b></sub>

```text
QUERY PLAN
`--SEARCH orders USING INDEX ix_orders_date (order_date>? AND order_date<?)
```

| Pattern | Can an index help? | Why |
|---|---|---|
| `WHERE col = ?` | yes | a seek |
| `WHERE col BETWEEN ? AND ?` | yes | a range scan of a sorted slice |
| `WHERE col LIKE 'abc%'` | yes | the prefix is a range |
| `WHERE col LIKE '%abc'` | no | matches are scattered through the order |
| `WHERE f(col) = ?` | no — unless you index `f(col)` | the index stores `col`, not `f(col)` |
| `WHERE a = ? OR b = ?` | only with an index on each, or a union | two different orders |
| `WHERE col <> ?` | rarely | matches almost everything |
| a filter matching 40% of rows | usually not | scanning is cheaper than 40% random lookups |

## 6. What indexes cost

Indexes are not free. Every `INSERT`, `UPDATE` of an indexed column and `DELETE` must also update every index, and each index takes disk and memory.

| Operation | Time | Space | Why |
|---|---|---|---|
| Read with a good index | O(log n) | — | a few page reads |
| Read without one | O(n) | — | every page |
| Insert, per index | O(log n) extra | index size | each index must be updated |
| Too many indexes | slower writes | more storage | and the planner has more to consider |

<sub>Index for the queries you actually run. A table with 15 indexes on a write-heavy workload is usually 10 indexes too many.</sub>

> [!TIP]
> In a columnar **warehouse** (BigQuery, Snowflake, Redshift) there are usually no indexes at all. Speed comes from reading only the needed columns, **partitioning** by date, and **clustering** by common filter columns. The advice "select only the columns you need and filter on the partition column" replaces nearly everything in this chapter.

#### ✗ Wrong column order in a composite index

**Wrong**

```sql
CREATE INDEX ix ON orders(order_date, status);
-- queries filter status = ? AND date range
```

**Right**

```sql
CREATE INDEX ix ON orders(status, order_date);
```

With the range column first, the equality column cannot narrow the scan. Equality first, range last.

#### ✗ Indexing a low-selectivity column alone

**Wrong**

```sql
CREATE INDEX ix ON orders(status);
```

**Right**

```sql
CREATE INDEX ix ON orders(status, order_date);
-- or a partial index:
CREATE INDEX ix_pending ON orders(order_date)
  WHERE status = 'pending';
```

With four values, each covers a quarter of the table; scanning is often cheaper. A partial index on the rare value you actually query is far more useful.

#### ✗ Hiding the column inside a function

**Wrong**

```sql
WHERE LOWER(email) = ?
```

**Right**

```sql
CREATE INDEX ix ON customers(LOWER(email));
-- or store emails lowercased
```

An index on `email` cannot serve `LOWER(email)`. Index the expression or normalise the data.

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

**Q3.** `CODE` Write the index that makes this query use a covering index: `SELECT order_date, COUNT(*) FROM orders WHERE channel = 'mobile' GROUP BY order_date`.

**Q4.** `EASY` What does `SCAN` in a plan tell you, and when is it fine?

### Interview Corner: What interviewers ask

**Q: How does an index speed up a query?**

**A:** It keeps a sorted structure (usually a B-tree) of the indexed columns with pointers to the rows, so the engine can seek to matching values in O(log n) instead of scanning all n rows. It also provides rows already sorted, which can remove a sort or speed up a group.

**Q: What is a composite index and does column order matter?**

**A:** An index on several columns, sorted lexicographically. Order matters: it serves any leftmost prefix. Put equality-filtered columns first and the range or sort column last.

**Q: What is a covering index?**

**A:** An index containing every column a query needs, so the query is answered from the index without reading the table. PostgreSQL's `INCLUDE (...)` adds non-key columns for exactly this purpose.

**Q: A query is slow. What do you do?**

**A:** Read the plan (`EXPLAIN ANALYZE`); look for full scans of big tables, bad row estimates, sorts and spills. Then: make filters sargable, add or reorder an index, select fewer columns, pre-aggregate before joining, update statistics. Measure after each change.

### Cheat Sheet: Revise this in 60 seconds

- **Index** — sorted copy of columns + row pointers; O(log n) lookups
- **Plan** — `EXPLAIN QUERY PLAN` (SQLite), `EXPLAIN ANALYZE` (Postgres)
- **SCAN vs SEARCH** — whole table vs index seek
- **Composite `(a, b)`** — serves `a` or `a + b`, not `b` alone
- **Column order** — equality first, range/sort last
- **Covering** — all needed columns in the index — no table access
- **Kills index use** — `f(col)`, leading `%`, `<>`, low selectivity
- **Cost** — every write updates every index
- **Warehouses** — no indexes: partition + cluster + select fewer columns

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

A and C fully. B not at all (not a leftmost prefix). D uses only the `customer_id` part — after a range on the first column, the second column is no longer sorted within it.

</details>

<details><summary><b>Q2</b> answer</summary>

Writes always get slower (one more structure to maintain). Reads can too if the planner chooses the index for a filter that matches a large share of rows — thousands of random lookups instead of one sequential scan — usually because its statistics are stale. Run `ANALYZE`.

</details>

<details><summary><b>Q3</b> answer</summary>

Equality column first, then the grouped column — so the index both filters and is already in grouping order.

```sql
CREATE INDEX ix_orders_channel_date ON orders(channel, order_date);
EXPLAIN QUERY PLAN
SELECT order_date, COUNT(*) FROM orders
WHERE  channel = 'mobile' GROUP BY order_date;
```

<sub><b>Result</b></sub>

```text
QUERY PLAN
`--SEARCH orders USING COVERING INDEX ix_orders_channel_date (channel=?)
```

</details>

<details><summary><b>Q4</b> answer</summary>

The engine reads every row of that table. It is fine for small tables, for queries that need most of the rows anyway, and in analytics warehouses where scans are the design. It is the red flag on a large table queried for a handful of rows.

</details>

---

[← 27 Transactions and ACID](27-transactions-and-acid.md) · [Contents](../README.md) · [29 Data Modelling: Normal Forms and Star Schemas →](29-data-modelling-normal-forms-and-star-schemas.md)
