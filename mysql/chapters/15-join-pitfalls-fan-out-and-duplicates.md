# 15 Join Pitfalls: Fan-Out and Duplicates

<sub>Level 3 · Joining Tables · [Contents](../README.md)</sub>

This chapter exists because a join can double your revenue figure without any error message. Learning to predict a query's row count is the single most valuable habit in this book.

**In this chapter you will learn**

- What fan-out is, and how one duplicate row inflates a total
- Predicting the row count of any join before you run it
- Three correct fixes — and why `DISTINCT` is not one of them
- Joining several one-to-many tables: the multiplication trap

## 1. One duplicate row, one wrong number

Chapter 10 found it: exactly one order in the `shop` database has two payment rows. Here is what that single extra row does to a revenue report.

**The culprit**

```sql
SELECT   o.order_id, o.status, COUNT(*) AS payment_rows, SUM(p.amount) AS summed
FROM     orders AS o
JOIN     payments AS p ON p.order_id = o.order_id
GROUP BY o.order_id, o.status
HAVING   COUNT(*) > 1;
```

<sub><b>Result</b></sub>

```text
+----------+-----------+--------------+---------+
| order_id | status    | payment_rows | summed  |
+----------+-----------+--------------+---------+
|     1029 | completed |            2 | 8298.00 |
+----------+-----------+--------------+---------+
1 row in set
```

**Revenue, counted once per payment row**

```sql
SELECT ROUND(SUM(p.amount), 2) AS revenue_from_payments
FROM   payments AS p;
```

<sub><b>Result</b></sub>

```text
+-----------------------+
| revenue_from_payments |
+-----------------------+
|             269406.20 |
+-----------------------+
1 row in set
```

**The same number through a join — identical, because orders is the *one* side**

```sql
SELECT ROUND(SUM(p.amount), 2) AS revenue_via_join
FROM   orders AS o
JOIN   payments AS p ON p.order_id = o.order_id;
```

<sub><b>Result</b></sub>

```text
+------------------+
| revenue_via_join |
+------------------+
|        269406.20 |
+------------------+
1 row in set
```

So far so good. The damage appears when the **left** table is also joined to something else, or when you sum a column that belongs to the one-side:

**The real value of all order lines**

```sql
SELECT ROUND(SUM(i.quantity * i.unit_price * (1 - i.discount)), 2) AS true_order_value
FROM   order_items AS i;
```

<sub><b>Result</b></sub>

```text
+------------------+
| true_order_value |
+------------------+
|        382162.90 |
+------------------+
1 row in set
```

**The same sum, joined to payments — now too big**

```sql
SELECT ROUND(SUM(i.quantity * i.unit_price * (1 - i.discount)), 2) AS inflated,
       COUNT(*) AS rows_now
FROM   order_items AS i
LEFT JOIN payments AS p ON p.order_id = i.order_id;
```

<sub><b>Result</b></sub>

```text
+-----------+----------+
| inflated  | rows_now |
+-----------+----------+
| 386311.90 |      140 |
+-----------+----------+
1 row in set
```

138 line rows became 140, and the total grew by exactly the value of one order. The join is a `LEFT JOIN` here on purpose: an inner join would *also* have dropped the lines of unpaid orders, so the total would have come out too small and hidden the duplication. A join can lose rows and duplicate rows at the same time, and the two errors can even cancel out into a number that looks plausible.

> [!IMPORTANT]
> Joining `order_items` to `payments` pairs **every line of that order with every payment of that order**. The duplicated payment makes each of its order's lines appear twice, so each of those line values is counted twice. No error, no warning — just a number that is wrong by whatever that order was worth.

<p align="center"><img src="../images/15-join-pitfalls-fan-out-and-duplicates-1.png" alt="Two lines × two payments = four rows. The red rows are the fan-out. SUM(line value) now returns double the truth." width="723"></p>

<sub>Two lines × two payments = four rows. The red rows are the fan-out. `SUM(line value)` now returns double the truth.</sub>

## 2. Predicting the row count

Before running any join, say out loud what one row of the result represents. That sentence is the query's **grain**, and the row count follows from it.

| Join | Grain of the result | Row count |
|---|---|---|
| child `JOIN` parent (FK → PK) | one child row | = number of child rows |
| parent `JOIN` child (PK → FK) | one child row | = number of child rows (parents repeat) |
| parent `LEFT JOIN` child | one child row, or one lonely parent | ≥ number of parents |
| parent `JOIN` child A `JOIN` child B | one (A, B) **pair** per parent | **Σ (a × b)** — the multiplication trap |
| `CROSS JOIN` | every combination | m × n |

**Count first, join second**

```sql
SELECT (SELECT COUNT(*) FROM orders)                                     AS orders,
       (SELECT COUNT(*) FROM order_items)                                AS items,
       (SELECT COUNT(*) FROM payments)                                   AS payments,
       (SELECT COUNT(*) FROM orders o JOIN order_items i ON i.order_id = o.order_id) AS o_x_items,
       (SELECT COUNT(*) FROM orders o JOIN payments    p ON p.order_id = o.order_id) AS o_x_pay,
       (SELECT COUNT(*) FROM orders o
               JOIN order_items i ON i.order_id = o.order_id
               LEFT JOIN payments p ON p.order_id = o.order_id)          AS all_three;
```

<sub><b>Result</b></sub>

```text
+--------+-------+----------+-----------+---------+-----------+
| orders | items | payments | o_x_items | o_x_pay | all_three |
+--------+-------+----------+-----------+---------+-----------+
|     60 |   138 |       47 |       138 |      47 |       140 |
+--------+-------+----------+-----------+---------+-----------+
1 row in set
```

`all_three` is 140, not 138 — two **independent** one-to-many children joined to the same parent multiply each other, and the order with two payments contributed each of its two lines twice. Those extra rows are pure fiction, and any `SUM` over that result is wrong. With a plain inner join instead the count drops to 106, because the lines of the fourteen unpaid orders disappear as well — wrong in the other direction.

## 3. Three correct fixes

### 1. Aggregate before joining

Collapse each child to one row *per parent* first, then join. This is the right answer in almost every case.

**Each side aggregated to one row per order first — the totals are right again**

```sql
WITH item_totals AS (
  SELECT   order_id,
           SUM(quantity * unit_price * (1 - discount)) AS order_value,
           COUNT(*) AS n_lines
  FROM     order_items
  GROUP BY order_id
),
pay_totals AS (
  SELECT   order_id, SUM(amount) AS paid, COUNT(*) AS payment_rows
  FROM     payments
  GROUP BY order_id
)
SELECT   ROUND(SUM(t.order_value), 2) AS true_value,
         ROUND(SUM(COALESCE(p.paid, 0)), 2) AS paid,
         SUM(t.n_lines) AS n_lines
FROM     item_totals AS t
LEFT JOIN pay_totals AS p ON p.order_id = t.order_id;
```

<sub><b>Result</b></sub>

```text
+------------+-----------+---------+
| true_value | paid      | n_lines |
+------------+-----------+---------+
|  382162.90 | 269406.20 |     138 |
+------------+-----------+---------+
1 row in set
```

### 2. Use a scalar subquery or EXISTS when you only need a test

**EXISTS asks "is there at least one?" — it cannot fan out**

```sql
SELECT COUNT(*) AS orders_with_a_payment
FROM   orders AS o
WHERE  EXISTS (SELECT 1 FROM payments p WHERE p.order_id = o.order_id);
```

<sub><b>Result</b></sub>

```text
+-----------------------+
| orders_with_a_payment |
+-----------------------+
|                    46 |
+-----------------------+
1 row in set
```

### 3. Deduplicate the child deliberately

**Pick exactly one payment per order — but *decide* which one, explicitly**

```sql
SELECT ROUND(SUM(p.amount), 2) AS revenue_one_payment_per_order
FROM   orders AS o
JOIN  (SELECT order_id, MIN(payment_id) AS payment_id, MIN(amount) AS amount
       FROM   payments GROUP BY order_id) AS p ON p.order_id = o.order_id;
```

<sub><b>Result</b></sub>

```text
+-------------------------------+
| revenue_one_payment_per_order |
+-------------------------------+
|                     265257.20 |
+-------------------------------+
1 row in set
```

> [!WARNING]
> **`SELECT DISTINCT` is not a fix.** It removes duplicate *output rows*, but two legitimate order lines that happen to have the same value are not duplicates — `DISTINCT` would delete one of them and make the total too *small*. It turns one wrong answer into a different wrong answer, and hides the real problem.

**Here DISTINCT happens to work — only because the primary key is in the SELECT list**

```sql
SELECT   ROUND(SUM(v), 2) AS distinct_makes_it_worse
FROM    (SELECT DISTINCT i.order_item_id, i.quantity * i.unit_price * (1 - i.discount) AS v
         FROM   order_items AS i
         LEFT JOIN payments AS p ON p.order_id = i.order_id) AS t;
```

<sub><b>Result</b></sub>

```text
+-------------------------+
| distinct_makes_it_worse |
+-------------------------+
|               382162.90 |
+-------------------------+
1 row in set
```

That query is correct *because* `order_item_id` is included, which makes every real line distinct. Remove that column and it breaks. Relying on that is a trap: aggregate first instead.

## 4. A checklist for every join you write

1. **Say the grain.** "One row per order line" — out loud, before you run it.
2. **Count the base tables** (`SELECT COUNT(*) FROM each`).
3. **Count the join result.** Does it match your prediction?
4. **If it grew**, find which join multiplied it and decide whether that is what you wanted.
5. **Before any `SUM`**, ask: is the column I am summing at the same grain as the rows?
6. **Check the duplicate finder** from chapter 10 on every join key you did not create yourself.

**Which join keys are not unique? (Here: order_items.order_id, as expected)**

```sql
SELECT   'order_items' AS table_name, order_id AS key_value, COUNT(*) AS rows_per_key
FROM     order_items GROUP BY order_id HAVING COUNT(*) > 1
ORDER BY rows_per_key DESC
LIMIT    3;
```

<sub><b>Result</b></sub>

```text
+-------------+-----------+--------------+
| table_name  | key_value | rows_per_key |
+-------------+-----------+--------------+
| order_items |      1004 |            4 |
| order_items |      1006 |            4 |
| order_items |      1039 |            4 |
+-------------+-----------+--------------+
3 rows in set
```

> [!NOTE]
> A key with more than one row per value is not a bug — `order_items` is *meant* to have many rows per order. The bug is joining on it and then summing something that belongs to the order, not to the line.

### Problem 1: Revenue and payment status per customer, correctly `HARD` <sub>fan-out · correlated subquery · aggregation</sub>

For every customer who has ordered, show their number of orders, the true value of those orders, how much has actually been paid, and the difference. The `shop` database contains a double payment and several unpaid orders, so a naive join gives the wrong answer.

> **Approach**  
> Collapse each one-to-many child to one row per order **before** joining anything. Then every join is one-to-one and nothing can multiply.

```sql
WITH per_order AS (
  SELECT   o.order_id, o.customer_id,
           (SELECT SUM(quantity * unit_price * (1 - discount))
            FROM   order_items i WHERE i.order_id = o.order_id)        AS order_value,
           (SELECT COALESCE(SUM(amount), 0)
            FROM   payments p WHERE p.order_id = o.order_id)           AS paid
  FROM     orders o
  WHERE    o.status IN ('completed', 'pending')
)
SELECT   c.name,
         COUNT(*)                                  AS orders,
         ROUND(SUM(po.order_value), 2)             AS value,
         ROUND(SUM(po.paid), 2)                    AS paid,
         ROUND(SUM(po.order_value) - SUM(po.paid), 2) AS outstanding
FROM     per_order AS po
JOIN     customers AS c ON c.customer_id = po.customer_id
GROUP BY c.customer_id, c.name
HAVING   ROUND(SUM(po.order_value) - SUM(po.paid), 2) <> 0
ORDER BY outstanding DESC
LIMIT    8;
```

<sub><b>Result</b></sub>

```text
+---------------+--------+----------+----------+-------------+
| name          | orders | value    | paid     | outstanding |
+---------------+--------+----------+----------+-------------+
| Gopal Iyer    |      8 | 69941.75 | 48859.70 |    21082.05 |
| Chen Wei      |      2 | 21631.80 |  4536.30 |    17095.50 |
| Quentin Blake |      6 | 27443.75 | 11445.75 |    15998.00 |
| Ivan Petrov   |      3 | 19432.10 |  3565.60 |    15866.50 |
| Priya Nair    |      4 | 27703.00 | 18232.70 |     9470.30 |
| Lena Fischer  |      4 | 23498.80 | 17753.80 |     5745.00 |
| Ben Carter    |      2 |  6294.20 |  1798.20 |     4496.00 |
| Elena Rossi   |      5 | 22817.15 | 20493.15 |     2324.00 |
+---------------+--------+----------+----------+-------------+
8 rows in set
```

Every number here is at the right grain: each order contributes its value once and its payments once, however many lines or payment rows it has. The customers listed genuinely owe money. Totalled naively through joins, the same report would have been wrong in both directions at once.

The same framing also exposes the double payment — ask for orders where the money received is more than the order was worth:

**Overpaid orders — the duplicate, found as a business problem**

```sql
SELECT   o.order_id,
         c.name,
         ROUND((SELECT SUM(quantity * unit_price * (1 - discount))
                FROM   order_items i WHERE i.order_id = o.order_id), 2) AS order_value,
         ROUND((SELECT SUM(amount)
                FROM   payments p WHERE p.order_id = o.order_id), 2)    AS paid
FROM     orders AS o
JOIN     customers AS c ON c.customer_id = o.customer_id
WHERE   (SELECT SUM(amount) FROM payments p WHERE p.order_id = o.order_id)
      > (SELECT SUM(quantity * unit_price * (1 - discount))
         FROM   order_items i WHERE i.order_id = o.order_id);
```

<sub><b>Result</b></sub>

```text
+----------+------------+-------------+---------+
| order_id | name       | order_value | paid    |
+----------+------------+-------------+---------+
|     1029 | Farah Khan |     4149.00 | 8298.00 |
+----------+------------+-------------+---------+
1 row in set
```

One row, charged exactly twice. At customer level it was invisible, because the same customer has other unpaid orders that cancelled it out — a good reminder that the grain you report at decides what you can see.

#### ✗ Summing across two one-to-many joins

**Wrong**

```sql
SELECT SUM(i.quantity)
FROM orders o
JOIN order_items i ON ...
JOIN payments p ON ...;
```

**Right**

```sql
SELECT SUM(i.quantity)
FROM orders o
JOIN order_items i ON ...
WHERE EXISTS (
  SELECT 1 FROM payments p
  WHERE p.order_id = o.order_id);
```

The left version multiplies lines by payments. If you only need "orders that have a payment", `EXISTS` expresses it without ever creating the extra rows.

#### ✗ `DISTINCT` to fix a row count

**Wrong**

```sql
SELECT DISTINCT c.name, o.order_id
FROM ... (fan-out)
```

**Right**

```sql
-- aggregate the child first, then join
```

`DISTINCT` hides the symptom and can delete genuinely different rows that happen to look alike. Fix the grain, not the output.

#### ✗ Summing a parent column after joining to a child

**Wrong**

```sql
SELECT SUM(o.shipping_fee)
FROM orders o
JOIN order_items i ON ...;
```

**Right**

```sql
SELECT SUM(shipping_fee)
FROM orders;
```

The fee belongs to the order; after the join there is one row per *line*, so a 3-line order contributes its fee three times. Sum parent columns at the parent grain.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `EASY` A query joining `orders` (60) to `order_items` (138) returns 138 rows. Is that right?

**Q2.** `TRICKY` Adding `LEFT JOIN payments` to that query takes it to 140 rows; adding a plain `JOIN` takes it to 106. Explain both numbers.

**Q3.** `CODE` Write a query giving each customer's number of orders and number of reviews, correctly.

**Q4.** `MEDIUM` Why does a `LEFT JOIN` sometimes return **fewer** rows than you expect after you add a second `LEFT JOIN`?

### Interview Corner: What interviewers ask

**Q: What is fan-out in SQL?**

**A:** When joining a one-to-many relationship multiplies the rows of the one side, so any aggregate over columns of the one side counts them several times. The classic symptom is revenue that is too high after adding a join.

**Q: How do you avoid double counting in a join?**

**A:** Pre-aggregate each one-to-many child to one row per parent key, then join the summaries; or use `EXISTS` / scalar subqueries when you only need a test or a single value. Never patch it with `DISTINCT`.

**Q: How do you decide if a join is correct?**

**A:** State the grain — what one output row represents — and predict the row count from the relationship. Then check `COUNT(*)` against the prediction. A mismatch means the grain is not what you thought.

**Q: What happens if you join two one-to-many tables to the same parent?**

**A:** You get the Cartesian product of the two children per parent: a parent with 3 lines and 2 payments produces 6 rows. Every sum over either child is then inflated by the other's count.

### Cheat Sheet: Revise this in 60 seconds

- **Grain** — say what one output row represents, before running
- **child JOIN parent** — row count unchanged
- **parent JOIN child** — row count = child rows
- **Two children at once** — Σ (a × b) — the multiplication trap
- **Symptom** — a total that grew when you added a join
- **Fix 1** — aggregate each child to one row per key, then join
- **Fix 2** — `EXISTS` / scalar subquery when you only need a test or one value
- **Fix 3** — deduplicate explicitly, and say which row you keep
- **Not a fix** — `SELECT DISTINCT`
- **Check keys** — `GROUP BY key HAVING COUNT(*) > 1`

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

Yes. Every line belongs to exactly one order, so joining child→parent returns one row per child. Any other number would mean a bad key.

</details>

<details><summary><b>Q2</b> answer</summary>

`LEFT JOIN`: nothing is lost, but the one order with two payment rows has each of its two lines duplicated — 138 + 2 = 140. Plain `JOIN`: the duplication still happens, but the lines of every unpaid order are dropped as well, which costs far more than the duplication added. The net change can be positive or negative, which is exactly why you predict the count rather than eyeball it.

</details>

<details><summary><b>Q3</b> answer</summary>

Two independent one-to-many children, so they must be aggregated separately before being joined — never joined to the parent at the same time.

```sql
SELECT   c.customer_id, c.name,
         COALESCE(o.n, 0) AS orders,
         COALESCE(r.n, 0) AS reviews
FROM     customers AS c
LEFT JOIN (SELECT customer_id, COUNT(*) AS n FROM orders  GROUP BY customer_id) o
       ON o.customer_id = c.customer_id
LEFT JOIN (SELECT customer_id, COUNT(*) AS n FROM reviews GROUP BY customer_id) r
       ON r.customer_id = c.customer_id
ORDER BY orders DESC, reviews DESC
LIMIT    6;
```

<sub><b>Result</b></sub>

```text
+-------------+---------------+--------+---------+
| customer_id | name          | orders | reviews |
+-------------+---------------+--------+---------+
|           7 | Gopal Iyer    |      8 |       2 |
|          17 | Quentin Blake |      6 |       2 |
|           5 | Elena Rossi   |      6 |       2 |
|           9 | Ivan Petrov   |      5 |       0 |
|          14 | Nadia Haddad  |      4 |       4 |
|          12 | Lena Fischer  |      4 |       3 |
+-------------+---------------+--------+---------+
6 rows in set
```

</details>

<details><summary><b>Q4</b> answer</summary>

It never returns fewer than the left table's rows — but if the second join's `ON` condition references the first join's columns and they are NULL, nothing matches, and if a filter on those columns sits in `WHERE`, the rows vanish. Check your `WHERE` clause first.

</details>

---

[← 14 UNION, INTERSECT and EXCEPT](14-union-intersect-and-except.md) · [Contents](../README.md) · [16 Subqueries →](16-subqueries.md)
