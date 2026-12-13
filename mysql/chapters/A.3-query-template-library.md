# A.3 Query Template Library

<sub>Appendix · Reference · [Contents](../README.md)</sub>

Copy, rename, adapt. Each template runs against the `shop` database exactly as printed, on MySQL 8.4, so you can check you understand it before using it on your own data.

### Duplicate finder

```sql
SELECT order_id, COUNT(*) AS n FROM payments
GROUP BY order_id HAVING COUNT(*) > 1;
```

<sub><b>Result</b></sub>

```text
+----------+---+
| order_id | n |
+----------+---+
|     1029 | 2 |
+----------+---+
1 row in set
```

### NULL profile of a table

```sql
SELECT COUNT(*) AS n, COUNT(*) - COUNT(email) AS null_email,
       COUNT(*) - COUNT(city) AS null_city, COUNT(*) - COUNT(segment) AS null_segment
FROM   customers;
```

<sub><b>Result</b></sub>

```text
+----+------------+-----------+--------------+
| n  | null_email | null_city | null_segment |
+----+------------+-----------+--------------+
| 20 |          2 |         1 |            2 |
+----+------------+-----------+--------------+
1 row in set
```

### Anti-join (rows with no match)

```sql
SELECT c.customer_id, c.name FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE  o.order_id IS NULL;
```

<sub><b>Result</b></sub>

```text
+-------------+--------------+
| customer_id | name         |
+-------------+--------------+
|          10 | Julia Mendes |
|          11 | Karan Shah   |
|          19 | Sam Olsen    |
|          20 | Tara Devi    |
+-------------+--------------+
4 rows in set
```

### Pivot with conditional aggregation

```sql
SELECT channel,
       SUM(status = 'completed')                    AS completed,
       SUM(status = 'pending')                      AS pending,
       SUM(status NOT IN ('completed', 'pending'))  AS other
FROM   orders GROUP BY channel ORDER BY channel;
```

<sub><b>Result</b></sub>

```text
+---------+-----------+---------+-------+
| channel | completed | pending | other |
+---------+-----------+---------+-------+
| mobile  |        21 |       1 |     4 |
| store   |         0 |       1 |     0 |
| web     |        23 |       6 |     4 |
+---------+-----------+---------+-------+
3 rows in set
```

### Subtotals with WITH ROLLUP

```sql
SELECT IF(GROUPING(category), 'ALL', category) AS category, COUNT(*) AS products
FROM   products GROUP BY category WITH ROLLUP;
```

<sub><b>Result</b></sub>

```text
+-------------+----------+
| category    | products |
+-------------+----------+
| books       |        3 |
| electronics |        3 |
| home        |        3 |
| sports      |        3 |
| toys        |        2 |
| ALL         |       14 |
+-------------+----------+
6 rows in set
Warning (Code 1052): Column 'category' in group statement is ambiguous
```

### Top N per group

```sql
WITH r AS (SELECT category, name, price,
                  ROW_NUMBER() OVER (PARTITION BY category ORDER BY price DESC, product_id) AS rn
           FROM products)
SELECT category, name, price FROM r WHERE rn = 1 ORDER BY category;
```

<sub><b>Result</b></sub>

```text
+-------------+-----------------------------+---------+
| category    | name                        | price   |
+-------------+-----------------------------+---------+
| books       | Deep Learning               | 1250.00 |
| electronics | Noise Cancelling Headphones | 7999.00 |
| home        | Cotton Bedsheet             | 1799.00 |
| sports      | Yoga Mat                    | 1199.00 |
| toys        | Building Blocks             | 1499.00 |
+-------------+-----------------------------+---------+
5 rows in set
```

### Deduplicate keeping one row per key

```sql
WITH r AS (SELECT p.*, ROW_NUMBER() OVER (PARTITION BY order_id ORDER BY paid_at, payment_id) AS rn
           FROM payments p)
SELECT COUNT(*) AS rows_kept FROM r WHERE rn = 1;
```

<sub><b>Result</b></sub>

```text
+-----------+
| rows_kept |
+-----------+
|        46 |
+-----------+
1 row in set
```

### Running total

```sql
SELECT order_date, COUNT(*) AS orders,
       SUM(COUNT(*)) OVER (ORDER BY order_date
                           ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running
FROM   orders WHERE order_date < '2024-01-15' GROUP BY order_date ORDER BY order_date;
```

<sub><b>Result</b></sub>

```text
+------------+--------+---------+
| order_date | orders | running |
+------------+--------+---------+
| 2024-01-04 |      1 |       1 |
| 2024-01-06 |      1 |       2 |
| 2024-01-08 |      1 |       3 |
| 2024-01-11 |      1 |       4 |
| 2024-01-12 |      1 |       5 |
+------------+--------+---------+
5 rows in set
```

### Period-over-period growth

```sql
WITH m AS (SELECT DATE_FORMAT(order_date, '%Y-%m') AS month, COUNT(*) AS n
           FROM orders WHERE status = 'completed' GROUP BY month)
SELECT month, n, ROUND(100.0 * (n - LAG(n) OVER (ORDER BY month))
                      / NULLIF(LAG(n) OVER (ORDER BY month), 0), 1) AS growth_pct
FROM   m ORDER BY month;
```

<sub><b>Result</b></sub>

```text
+---------+----+------------+
| month   | n  | growth_pct |
+---------+----+------------+
| 2024-01 |  5 |       NULL |
| 2024-02 |  7 |       40.0 |
| 2024-03 |  8 |       14.3 |
| 2024-04 |  7 |      -12.5 |
| 2024-05 | 10 |       42.9 |
| 2024-06 |  7 |      -30.0 |
+---------+----+------------+
6 rows in set
```

### Date spine

```sql
WITH RECURSIVE d(day) AS (SELECT DATE('2024-01-01') UNION ALL
                          SELECT day + INTERVAL 1 DAY FROM d WHERE day < '2024-01-07')
SELECT d.day, COUNT(o.order_id) AS orders
FROM   d LEFT JOIN orders o ON o.order_date = d.day GROUP BY d.day ORDER BY d.day;
```

<sub><b>Result</b></sub>

```text
+------------+--------+
| day        | orders |
+------------+--------+
| 2024-01-01 |      0 |
| 2024-01-02 |      0 |
| 2024-01-03 |      0 |
| 2024-01-04 |      1 |
| 2024-01-05 |      0 |
| 2024-01-06 |      1 |
| 2024-01-07 |      0 |
+------------+--------+
7 rows in set
```

### Gaps and islands

```sql
WITH x AS (SELECT DISTINCT order_date FROM orders WHERE order_date < '2024-02-01'),
     g AS (SELECT order_date,
                  order_date - INTERVAL ROW_NUMBER() OVER (ORDER BY order_date) DAY AS k
           FROM   x)
SELECT MIN(order_date) AS run_start, MAX(order_date) AS run_end, COUNT(*) AS days
FROM   g GROUP BY k HAVING COUNT(*) > 1 ORDER BY run_start;
```

<sub><b>Result</b></sub>

```text
+------------+------------+------+
| run_start  | run_end    | days |
+------------+------------+------+
| 2024-01-11 | 2024-01-12 |    2 |
| 2024-01-22 | 2024-01-25 |    4 |
+------------+------------+------+
2 rows in set
```

### Sessionise (30-minute gap)

```sql
WITH g AS (SELECT customer_id, event_time,
                  CASE WHEN TIMESTAMPDIFF(MINUTE, LAG(event_time) OVER w, event_time) <= 30
                       THEN 0 ELSE 1 END AS new_session
           FROM events WINDOW w AS (PARTITION BY customer_id ORDER BY event_time))
SELECT COUNT(*) AS events, SUM(new_session) AS sessions FROM g;
```

<sub><b>Result</b></sub>

```text
+--------+----------+
| events | sessions |
+--------+----------+
|    621 |      248 |
+--------+----------+
1 row in set
```

### Median

```sql
WITH o AS (SELECT price, ROW_NUMBER() OVER (ORDER BY price) AS a,
                  ROW_NUMBER() OVER (ORDER BY price DESC) AS d FROM products)
SELECT AVG(price) AS median FROM o WHERE a IN (d - 1, d, d + 1);
```

<sub><b>Result</b></sub>

```text
+-------------+
| median      |
+-------------+
| 1224.500000 |
+-------------+
1 row in set
```

### Upsert

```sql
CREATE TABLE t (k VARCHAR(5) PRIMARY KEY, v INT);
INSERT INTO t VALUES ('a', 1);
INSERT INTO t VALUES ('a', 5) AS new ON DUPLICATE KEY UPDATE v = t.v + new.v;
SELECT * FROM t;
```

<sub><b>Result</b></sub>

```text
Query OK, 1 row affected

Query OK, 2 rows affected

+---+---+
| k | v |
+---+---+
| a | 6 |
+---+---+
1 row in set
```

### Org chart (recursive)

```sql
WITH RECURSIVE r(id, name, depth) AS (
    SELECT employee_id, name, 0 FROM employees WHERE manager_id IS NULL
    UNION ALL
    SELECT e.employee_id, e.name, r.depth + 1 FROM employees e JOIN r ON e.manager_id = r.id)
SELECT depth, COUNT(*) AS people FROM r GROUP BY depth;
```

<sub><b>Result</b></sub>

```text
+-------+--------+
| depth | people |
+-------+--------+
|     0 |      1 |
|     1 |      2 |
|     2 |      3 |
|     3 |      7 |
+-------+--------+
4 rows in set
```

---

[← A.2 Dialect Translation Table](A.2-dialect-translation-table.md) · [Contents](../README.md) · [A.4 Practice Roadmap (150 problems) →](A.4-practice-roadmap-150-problems.md)
