# 14 UNION, INTERSECT and EXCEPT

<sub>Level 3 · Joining Tables · [Contents](../README.md)</sub>

Joins put tables side by side. Set operations stack them **on top of each other**. Different tool, different shape of answer.

**In this chapter you will learn**

- `UNION` versus `UNION ALL`, and why the difference matters for speed
- `INTERSECT` and `EXCEPT` for comparing two result sets
- The rules: same number of columns, compatible types, one `ORDER BY` at the end
- When a set operation is clearer than a join

## 1. Stacking results

**Two different tables, one list of people in Chennai**

```sql
SELECT 'customer' AS kind, name, city FROM customers WHERE city = 'Chennai'
UNION ALL
SELECT 'employee',         name, city FROM employees WHERE city = 'Chennai'
ORDER  BY kind, name;
```

<sub><b>Result</b></sub>

```text
+----------+--------------+---------+
| kind     | name         | city    |
+----------+--------------+---------+
| customer | Anushka Rao  | Chennai |
| customer | Gopal Iyer   | Chennai |
| customer | Priya Nair   | Chennai |
| employee | Anika Roy    | Chennai |
| employee | Vikram Desai | Chennai |
+----------+--------------+---------+
5 rows in set
```

| Operator | Keeps | Removes duplicates? | Cost |
|---|---|---|---|
| `UNION ALL` | every row from both | **no** | cheap — just concatenation |
| `UNION` | every row from both | yes | needs a sort or hash over everything |
| `INTERSECT` | rows present in both | yes | sort/hash |
| `EXCEPT` | rows in the first but not the second | yes | sort/hash |

> [!IMPORTANT]
> **Default to `UNION ALL`.** `UNION` silently removes duplicates, which is extra work *and* may hide real rows you wanted to see. Use plain `UNION` only when de-duplication is the point.

```sql
SELECT COUNT(*) AS with_union_all FROM (
  SELECT city FROM customers WHERE city IS NOT NULL
  UNION ALL
  SELECT city FROM employees
) AS t;
```

<sub><b>Result</b></sub>

```text
+----------------+
| with_union_all |
+----------------+
|             32 |
+----------------+
1 row in set
```

**UNION collapsed the repeats — including repeats *within* one table**

```sql
SELECT COUNT(*) AS with_union FROM (
  SELECT city FROM customers WHERE city IS NOT NULL
  UNION
  SELECT city FROM employees
) AS t;
```

<sub><b>Result</b></sub>

```text
+------------+
| with_union |
+------------+
|         20 |
+------------+
1 row in set
```

## 2. INTERSECT and EXCEPT

<p align="center"><img src="../images/14-union-intersect-and-except-1.png" alt="INTERSECT is the middle. EXCEPT is the left crescent. UNION is all three parts." width="723"></p>

<sub>`INTERSECT` is the middle. `EXCEPT` is the left crescent. `UNION` is all three parts.</sub>

**Cities where we have both a customer and an employee**

```sql
SELECT city FROM customers WHERE city IS NOT NULL
INTERSECT
SELECT city FROM employees
ORDER BY city;
```

<sub><b>Result</b></sub>

```text
+-----------+
| city      |
+-----------+
| Berlin    |
| Chennai   |
| Kochi     |
| London    |
| Mumbai    |
| Nairobi   |
| Singapore |
| Tokyo     |
+-----------+
8 rows in set
```

**Customer cities with no employee — a market-coverage question**

```sql
SELECT city FROM customers WHERE city IS NOT NULL
EXCEPT
SELECT city FROM employees
ORDER BY city;
```

<sub><b>Result</b></sub>

```text
+-----------+
| city      |
+-----------+
| Cairo     |
| Delhi     |
| Dubai     |
| Jaipur    |
| Lisbon    |
| Milan     |
| Oslo      |
| Paris     |
| Sao Paulo |
+-----------+
9 rows in set
```

`EXCEPT` is **not** symmetric: `A EXCEPT B` and `B EXCEPT A` are different questions. MySQL added `INTERSECT` and `EXCEPT` in version 8.0.31 (2022); on older MySQL you write them as `EXISTS` / `NOT EXISTS` subqueries (chapter 16). Oracle calls `EXCEPT` by the name `MINUS`.

### Set operations as a data reconciliation tool

**Comparing two key sets both ways**

```sql
-- Rows in payments whose order_id is not in orders (should be empty), and vice versa.
SELECT 'payment without order' AS problem, order_id FROM payments
EXCEPT
SELECT 'payment without order', order_id FROM orders
UNION ALL
SELECT 'order with no payment', order_id FROM orders
EXCEPT
SELECT 'order with no payment', order_id FROM payments;
```

<sub><b>Result</b></sub>

```text
+-----------------------+----------+
| problem               | order_id |
+-----------------------+----------+
| order with no payment |     1009 |
| order with no payment |     1057 |
| order with no payment |     1016 |
| order with no payment |     1043 |
| order with no payment |     1017 |
| order with no payment |     1002 |
| order with no payment |     1024 |
| order with no payment |     1025 |
| order with no payment |     1048 |
| order with no payment |     1059 |
| order with no payment |     1054 |
| order with no payment |     1000 |
| order with no payment |     1042 |
| order with no payment |     1008 |
+-----------------------+----------+
14 rows in set
```

> [!NOTE]
> The first half returns nothing — the foreign key guarantees it. The second half finds the unpaid orders from chapter 12. When you are handed two extracts and asked "do these agree?", this pair of `EXCEPT`s is the fastest possible answer.

## 3. The rules

- **Same number of columns** in every branch, in the same order.
- **Compatible types**, column by column. Text under text, number under number.
- Column **names come from the first branch**; the others are ignored.
- **One `ORDER BY`**, at the very end, applying to the whole result.
- `ORDER BY` after a set operation can only name output columns or positions — not expressions (wrap the whole thing in a subquery if you need one).
- NULLs are treated as equal for duplicate removal — unlike `=`.

**Different column counts**

```sql
SELECT name, price FROM products WHERE category = 'books'
UNION ALL
SELECT name FROM products WHERE category = 'toys';
```

<sub><b>Result</b></sub>

```text
ERROR 1222: The used SELECT statements have a different number of columns
```

**Names come from the first branch — the second branch's names are discarded**

```sql
SELECT name AS label, price AS value FROM products WHERE price > 5000
UNION ALL
SELECT city,          0              FROM customers WHERE city = 'Oslo'
ORDER  BY label;
```

<sub><b>Result</b></sub>

```text
+-----------------------------+---------+
| label                       | value   |
+-----------------------------+---------+
| Noise Cancelling Headphones | 7999.00 |
| Oslo                        |    0.00 |
+-----------------------------+---------+
2 rows in set
```

### Faking a FULL OUTER JOIN

Chapter 12 built a `FULL OUTER JOIN` by hand. Here is the general recipe once more, on the customers and their experiment groups:

**LEFT JOIN, plus the right-only rows, stacked**

```sql
SELECT c.customer_id AS customer_id, c.name AS name, a.variant AS variant
FROM   customers AS c
LEFT JOIN ab_assignments AS a ON a.customer_id = c.customer_id
UNION ALL
SELECT a.customer_id, NULL, a.variant
FROM   ab_assignments AS a
LEFT JOIN customers AS c ON c.customer_id = a.customer_id
WHERE  c.customer_id IS NULL
ORDER  BY customer_id
LIMIT  5;
```

<sub><b>Result</b></sub>

```text
+-------------+-------------+---------+
| customer_id | name        | variant |
+-------------+-------------+---------+
|           1 | Anushka Rao | A       |
|           2 | Ben Carter  | B       |
|           3 | Chen Wei    | A       |
|           4 | Divya Menon | B       |
|           5 | Elena Rossi | A       |
+-------------+-------------+---------+
5 rows in set
```

#### ✗ `UNION` where `UNION ALL` was meant

**Wrong**

```sql
SELECT amount FROM payments
UNION
SELECT amount FROM refunds;
```

**Right**

```sql
SELECT amount FROM payments
UNION ALL
SELECT amount FROM refunds;
```

Two genuinely different payments of ₹450 collapse into one row, and your total is wrong. Only de-duplicate when de-duplication is the question.

#### ✗ `ORDER BY` in the middle

**Wrong**

```sql
SELECT a FROM t1 ORDER BY a
UNION ALL
SELECT b FROM t2;
```

**Right**

```sql
SELECT a FROM t1
UNION ALL
SELECT b FROM t2
ORDER BY a;
```

A set operation has one sort, at the end, over the combined result.

#### ✗ Columns in a different order

**Wrong**

```sql
SELECT name, city FROM customers
UNION ALL
SELECT city, name FROM employees;
```

**Right**

```sql
SELECT name, city FROM customers
UNION ALL
SELECT name, city FROM employees;
```

No error if both are text — just names appearing in the city column. Line the branches up visually so a mismatch is obvious.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `EASY` What is the difference?

```sql
SELECT category FROM products UNION SELECT category FROM products;
SELECT category FROM products UNION ALL SELECT category FROM products;
```

**Q2.** `CODE` Write a query listing all cities that appear in `customers` **or** `employees`, each once, with a column saying which source(s) it came from.

**Q3.** `EASY` Is `A EXCEPT B` the same as `B EXCEPT A`?

**Q4.** `MEDIUM` Why is `UNION ALL` usually faster than `UNION`?

### Interview Corner: What interviewers ask

**Q: `UNION` vs `UNION ALL`?**

**A:** `UNION` removes duplicate rows, `UNION ALL` does not. `UNION ALL` is cheaper and should be the default; using `UNION` to hide unexpected duplicates masks a bug.

**Q: When would you use a set operation instead of a join?**

**A:** When the two results have the *same shape* and you want more rows, not more columns: combining this year's and last year's tables, stacking several grouped breakdowns, or comparing two key sets with `EXCEPT` for reconciliation.

**Q: What are the rules for UNION-compatible queries?**

**A:** Equal column counts, compatible types position by position, names taken from the first branch, and a single `ORDER BY` at the end.

**Q: How do you emulate FULL OUTER JOIN in MySQL?**

**A:** `LEFT JOIN` union all'd with the right-only rows from a `RIGHT JOIN` (or a second `LEFT JOIN` with the tables swapped) filtered to `WHERE left.pk IS NULL`.

### Cheat Sheet: Revise this in 60 seconds

- **`UNION ALL`** — stack rows, keep duplicates — the default
- **`UNION`** — stack rows, remove duplicates — costs a sort
- **`INTERSECT`** — rows in both
- **`EXCEPT`** — rows in the first only; MySQL 8.0.31+ (Oracle: `MINUS`); not symmetric
- **Rules** — same column count, compatible types, names from branch 1
- **`ORDER BY`** — once, at the end, naming output columns
- **Reconcile two sets** — `A EXCEPT B` and `B EXCEPT A`
- **Fake FULL OUTER** — `LEFT JOIN` ∪ right-only rows

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

The first gives 5 rows (the distinct categories). The second gives 28 — the 14 product rows twice over, duplicates and all.

<sub><b>Result</b></sub>

```text
+-------------+
| category    |
+-------------+
| books       |
| electronics |
| home        |
| toys        |
| sports      |
+-------------+
5 rows in set

+-------------+
| category    |
+-------------+
| books       |
| books       |
| books       |
| electronics |
| electronics |
| electronics |
| home        |
| home        |
| home        |
| toys        |
| toys        |
| sports      |
+-------------+
... 16 more rows
28 rows in set
```

</details>

<details><summary><b>Q2</b> answer</summary>

The `GROUP BY` after a `UNION ALL` is the readable way to label overlaps — set operations alone cannot tell you *which* side a row came from.

```sql
SELECT   city,
         CASE WHEN MAX(is_cust) = 1 AND MAX(is_emp) = 1 THEN 'both'
              WHEN MAX(is_cust) = 1                     THEN 'customers'
              ELSE                                           'employees' END AS source
FROM (
    SELECT city, 1 AS is_cust, 0 AS is_emp FROM customers WHERE city IS NOT NULL
    UNION ALL
    SELECT city, 0, 1 FROM employees
) AS t
GROUP BY city
ORDER BY source, city
LIMIT    8;
```

<sub><b>Result</b></sub>

```text
+-----------+--------+
| city      | source |
+-----------+--------+
| Berlin    | both   |
| Chennai   | both   |
| Kochi     | both   |
| London    | both   |
| Mumbai    | both   |
| Nairobi   | both   |
| Singapore | both   |
| Tokyo     | both   |
+-----------+--------+
8 rows in set
```

</details>

<details><summary><b>Q3</b> answer</summary>

No. `A EXCEPT B` is what is in A and not in B. Swapping them answers the opposite question. Only `INTERSECT` and `UNION` are symmetric.

</details>

<details><summary><b>Q4</b> answer</summary>

`UNION ALL` just streams one result after the other. `UNION` must compare every row with every other row to remove duplicates — a sort or a hash table over the whole combined result, which also means it cannot return the first row until it has read everything.

</details>

---

[← 13 Self Joins and CROSS JOIN](13-self-joins-and-cross-join.md) · [Contents](../README.md) · [15 Join Pitfalls: Fan-Out and Duplicates →](15-join-pitfalls-fan-out-and-duplicates.md)
