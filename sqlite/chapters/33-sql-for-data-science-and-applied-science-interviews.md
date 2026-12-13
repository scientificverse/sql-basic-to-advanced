# 33 SQL for Data Science and Applied Science Interviews

<sub>Level 6 · Building, Changing and Tuning · [Contents](../README.md)</sub>

The last chapter turns everything into the two things a data scientist actually does with SQL: build trustworthy training data, and pass the SQL round of the interview.

**In this chapter you will learn**

- Feature tables built point-in-time correct — no leakage
- Deterministic train/test splits and sampling in SQL
- A reusable data-quality check suite
- The interview problem patterns, solved, and how to talk through them

## 1. Point-in-time features: the leakage trap

> **Imagine This**  
> You want to predict, on 1 April, which customers will buy again in April. If any feature uses an order placed *in* April, the model has seen the answer. It will look brilliant in testing and be useless in production, because on the real 1 April that order does not exist yet.

<p align="center"><img src="../images/33-sql-for-data-science-and-applied-scie-1.png" alt="Every feature query has a WHERE event_time  :cutoff. Every label query has a window starting at the cut-off. No exceptio" width="723"></p>

<sub>Every feature query has a `WHERE event_time < :cutoff`. Every label query has a window starting at the cut-off. No exceptions.</sub>

**One training row per customer: features before 1 April, label from April**

```sql
WITH params AS (SELECT DATE('2024-04-01') AS cutoff),
features AS (
    SELECT   c.customer_id,
             JULIANDAY(p.cutoff) - JULIANDAY(c.signup_date)                     AS tenure_days,
             COUNT(DISTINCT o.order_id)                                         AS orders_before,
             COALESCE(JULIANDAY(p.cutoff) - JULIANDAY(MAX(o.order_date)), 999)  AS days_since_last,
             COALESCE(ROUND(SUM(i.quantity * i.unit_price
                                * (1 - i.discount)), 2), 0)                  AS revenue_before,
             COUNT(DISTINCT pr.category)                                        AS categories_bought
    FROM     customers AS c
    CROSS JOIN params AS p
    LEFT JOIN orders AS o      ON o.customer_id = c.customer_id
                              AND o.status      = 'completed'
                              AND o.order_date  < p.cutoff          -- before the cut-off only
    LEFT JOIN order_items AS i ON i.order_id    = o.order_id
    LEFT JOIN products AS pr   ON pr.product_id = i.product_id
    WHERE    c.signup_date < p.cutoff
    GROUP BY c.customer_id, p.cutoff, c.signup_date
),
labels AS (
    SELECT   c.customer_id,
             MAX(CASE WHEN o.order_date >= p.cutoff
                       AND o.order_date <  DATE(p.cutoff, '+1 month')
                       AND o.status = 'completed' THEN 1 ELSE 0 END) AS bought_next_month
    FROM     customers AS c CROSS JOIN params AS p
    LEFT JOIN orders AS o ON o.customer_id = c.customer_id
    GROUP BY c.customer_id
)
SELECT f.customer_id, CAST(f.tenure_days AS INTEGER) AS tenure_days, f.orders_before,
       CAST(f.days_since_last AS INTEGER) AS days_since_last, f.revenue_before,
       f.categories_bought, l.bought_next_month
FROM   features AS f JOIN labels AS l ON l.customer_id = f.customer_id
ORDER  BY f.customer_id
LIMIT  8;
```

<sub><b>Result</b></sub>

```text
┌────────────┬────────────┬────────────┬────────────┬────────────┬────────────┬────────────┐
│ customer_id │ tenure_days │ orders_before │ days_since_last │ revenue_before │ categories_bought │ bought_next_month │
├────────────┼────────────┼────────────┼────────────┼────────────┼────────────┼────────────┤
│          1 │        443 │          0 │        999 │          0 │          0 │          1 │
│          2 │        423 │          0 │        999 │          0 │          0 │          1 │
│          3 │        399 │          2 │         15 │    21631.8 │          4 │          0 │
│          4 │        387 │          2 │         18 │    21793.2 │          3 │          0 │
│          5 │        365 │          2 │         54 │       7097 │          3 │          1 │
│          6 │        348 │          1 │         19 │       4149 │          1 │          0 │
│          7 │        330 │          3 │         42 │    28302.6 │          3 │          1 │
│          8 │        314 │          1 │         36 │       2148 │          1 │          0 │
└────────────┴────────────┴────────────┴────────────┴────────────┴────────────┴────────────┘
(8 rows)
```

| Code | What the database does |
|---|---|
| `params AS (SELECT ... AS cutoff)` | the cut-off written **once**. Change it and the whole table rebuilds consistently for another date. |
| `o.order_date < p.cutoff (in the ON)` | the leakage guard. In `ON`, not `WHERE`, so customers with no prior orders keep a row (chapter 12). |
| `COALESCE(..., 999)` | a customer with no orders gets a sentinel recency — a modelling choice to state explicitly, not hide. |
| `COUNT(DISTINCT o.order_id)` | the joins to items and products fan out (chapter 15); `DISTINCT` counts orders, not lines. |
| `labels: >= cutoff AND < cutoff + 1 month` | the label window starts exactly where the features stop. |

> [!TIP]
> Build the same table for several cut-off dates (1 Feb, 1 Mar, 1 Apr...) and `UNION ALL` them. That gives far more training rows, and training on early cut-offs while testing on the last one is an honest **time-based validation** — the split that mirrors how the model will be used.

## 2. Splits and samples

**A deterministic 80/20 split from a hash of the id**

```sql
SELECT customer_id,
       (customer_id * 2654435761) % 100  AS bucket,
       CASE WHEN (customer_id * 2654435761) % 100 < 80 THEN 'train' ELSE 'test' END AS split
FROM   customers
ORDER  BY customer_id
LIMIT  8;
```

<sub><b>Result</b></sub>

```text
┌─────────────┬────────┬───────┐
│ customer_id │ bucket │ split │
├─────────────┼────────┼───────┤
│           1 │     61 │ train │
│           2 │     22 │ train │
│           3 │     83 │ test  │
│           4 │     44 │ train │
│           5 │      5 │ train │
│           6 │     66 │ train │
│           7 │     27 │ train │
│           8 │     88 │ test  │
└─────────────┴────────┴───────┘
(8 rows)
```

Hashing the id (here with a multiplicative hash; in BigQuery `FARM_FINGERPRINT`, in PostgreSQL `hashtext`) gives a split that is random-looking, **stable** — the same customer is always in the same split, on every rebuild, in every query — and needs no stored random seed.

**Check the proportions**

```sql
SELECT   split, COUNT(*) AS customers
FROM    (SELECT CASE WHEN (customer_id * 2654435761) % 100 < 80 THEN 'train' ELSE 'test' END AS split
         FROM   customers)
GROUP BY split;
```

<sub><b>Result</b></sub>

```text
┌───────┬───────────┐
│ split │ customers │
├───────┼───────────┤
│ test  │         4 │
│ train │        16 │
└───────┴───────────┘
(2 rows)
```

| Need | SQL |
|---|---|
| Reproducible split | `hash(id) % 100 < 80` |
| Split by *group* (no customer in both) | hash the **customer** id, not the row id |
| Time-based split | `WHERE event_time < '2024-05-01'` for train, `>=` for test |
| Random sample of rows | `WHERE hash(id) % 100 < 5` (≈5%); `TABLESAMPLE` in Postgres/BigQuery |
| Stratified sample | `ROW_NUMBER() OVER (PARTITION BY stratum ORDER BY hash(id)) <= k` |

> [!WARNING]
> Splitting **rows** when one customer has many rows leaks the customer across train and test — the model memorises people instead of learning patterns. Hash the entity the model will generalise over.

## 3. A data-quality check suite

Before any model or dashboard trusts a table, run checks that should all return zero. Each row below is a test; a non-zero `failures` is a bug report.

**Eight tests, one query — run it on every pipeline load**

```sql
SELECT 'orders: duplicate order_id'          AS test,
       (SELECT COUNT(*) FROM (SELECT order_id FROM orders
                              GROUP BY order_id HAVING COUNT(*) > 1)) AS failures
UNION ALL
SELECT 'orders: unknown status',
       (SELECT COUNT(*) FROM orders WHERE status NOT IN ('completed','pending','cancelled','returned'))
UNION ALL
SELECT 'orders: future dates',
       (SELECT COUNT(*) FROM orders WHERE order_date > '2024-06-30')
UNION ALL
SELECT 'order_items: orphan lines',
       (SELECT COUNT(*) FROM order_items i WHERE NOT EXISTS
               (SELECT 1 FROM orders o WHERE o.order_id = i.order_id))
UNION ALL
SELECT 'order_items: non-positive quantity',
       (SELECT COUNT(*) FROM order_items WHERE quantity <= 0)
UNION ALL
SELECT 'payments: more than one per order',
       (SELECT COUNT(*) FROM (SELECT order_id FROM payments GROUP BY order_id HAVING COUNT(*) > 1))
UNION ALL
SELECT 'completed orders with no payment',
       (SELECT COUNT(*) FROM orders o WHERE o.status = 'completed'
          AND NOT EXISTS (SELECT 1 FROM payments p WHERE p.order_id = o.order_id))
UNION ALL
SELECT 'reviews: rating out of range',
       (SELECT COUNT(*) FROM reviews WHERE rating NOT BETWEEN 1 AND 5);
```

<sub><b>Result</b></sub>

```text
┌────────────────────────────────────┬──────────┐
│ test                               │ failures │
├────────────────────────────────────┼──────────┤
│ orders: duplicate order_id         │        0 │
│ orders: unknown status             │        0 │
│ orders: future dates               │        0 │
│ order_items: orphan lines          │        0 │
│ order_items: non-positive quantity │        0 │
│ payments: more than one per order  │        1 │
│ completed orders with no payment   │        6 │
│ reviews: rating out of range       │        0 │
└────────────────────────────────────┴──────────┘
(8 rows)
```

Two tests fail — and both are the deliberate imperfections planted in the `shop` database: one double payment, and the completed orders that were never paid. Notice also what *passes*: the constraints from chapter 25 make several failures impossible, so their tests cost nothing and prove the constraints are still there. Tools like **dbt tests** and **Great Expectations** are this exact query pattern, made declarative.

## 4. SQL ↔ pandas, for the notebook half of the job

| SQL | pandas |
|---|---|
| `SELECT a, b FROM t` | `df[['a', 'b']]` |
| `WHERE x > 5 AND y = 'k'` | `df[(df.x > 5) & (df.y == 'k')]` |
| `GROUP BY g` + `SUM(v)` | `df.groupby('g')['v'].sum()` |
| `HAVING COUNT(*) > 3` | `.filter(lambda d: len(d) > 3)` or filter after `.size()` |
| `JOIN ... ON` / `LEFT JOIN` | `df.merge(other, on='k', how='inner' / 'left')` |
| `ORDER BY v DESC LIMIT 5` | `df.nlargest(5, 'v')` |
| `ROW_NUMBER() OVER (PARTITION BY g ORDER BY v)` | `df.groupby('g')['v'].rank(method='first')` |
| `SUM(v) OVER (PARTITION BY g ORDER BY d)` | `df.sort_values('d').groupby('g')['v'].cumsum()` |
| `LAG(v) OVER (PARTITION BY g ORDER BY d)` | `df.sort_values('d').groupby('g')['v'].shift()` |
| `CASE WHEN ... THEN ... END` | `np.where(...)` / `np.select(...)` |
| `COALESCE(a, b)` | `df.a.fillna(df.b)` |
| `UNION ALL` | `pd.concat([df1, df2])` |

> [!NOTE]
> A useful rule for where work belongs: **SQL until the data fits comfortably in memory, pandas after.** Filter, join and aggregate in the warehouse, where the data lives and the engine is parallel; pull the much smaller result into Python for modelling and plots.

## 5. The interview patterns, solved

Data-science SQL rounds draw from a small set of shapes. Here they are on the `shop` data — each one a pattern from an earlier chapter.

### Problem 1: Three months in a row `MEDIUM` <sub>gaps & islands</sub>

Find customers who placed completed orders in at least three **consecutive** months.

> **Approach**  
> Gaps and islands (chapter 24) on months: turn each month into a number, subtract a `ROW_NUMBER` per customer, and group by the difference.

```sql
WITH months AS (
    SELECT DISTINCT customer_id,
           CAST(strftime('%Y', order_date) AS INTEGER) * 12
         + CAST(strftime('%m', order_date) AS INTEGER) AS m
    FROM   orders WHERE status = 'completed'
),
islands AS (
    SELECT customer_id, m,
           m - ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY m) AS grp
    FROM   months
)
SELECT   customer_id, COUNT(*) AS consecutive_months
FROM     islands
GROUP BY customer_id, grp
HAVING   COUNT(*) >= 3
ORDER BY consecutive_months DESC, customer_id;
```

<sub><b>Result</b></sub>

```text
┌─────────────┬────────────────────┐
│ customer_id │ consecutive_months │
├─────────────┼────────────────────┤
│           5 │                  3 │
│          12 │                  3 │
└─────────────┴────────────────────┘
(2 rows)
```

### Problem 2: Top earners per department, ties included `MEDIUM` <sub>DENSE_RANK</sub>

Return every employee who is among the top **two distinct** salaries of their department.

> **Approach**  
> `DENSE_RANK` partitioned by department, because *distinct salaries* and *ties included* both point to it (chapter 21).

```sql
WITH r AS (
    SELECT dept, name, salary,
           DENSE_RANK() OVER (PARTITION BY dept ORDER BY salary DESC) AS rnk
    FROM   employees
)
SELECT dept, name, salary, rnk
FROM   r
WHERE  rnk <= 2
ORDER  BY dept, rnk, name;
```

<sub><b>Result</b></sub>

```text
┌─────────────┬──────────────┬────────┬─────┐
│ dept        │ name         │ salary │ rnk │
├─────────────┼──────────────┼────────┼─────┤
│ Engineering │ Sandra Fox   │ 300000 │   1 │
│ Engineering │ Mei Lin      │ 210000 │   2 │
│ Executive   │ Vikram Desai │ 420000 │   1 │
│ Sales       │ Rahul Verma  │ 290000 │   1 │
│ Sales       │ Elif Demir   │ 180000 │   2 │
└─────────────┴──────────────┴────────┴─────┘
(5 rows)
```

### Problem 3: Share of revenue from a customer's first order `MEDIUM` <sub>pre-aggregate · ROW_NUMBER · conditional sum</sub>

For each customer with at least two completed orders, what percentage of their revenue came from their very first order?

> **Approach**  
> Value per order (pre-aggregated — chapter 15), number the orders per customer, then conditional-sum the first one over the total.

```sql
WITH order_value AS (
    SELECT   o.customer_id, o.order_id, o.order_date,
             SUM(i.quantity * i.unit_price * (1 - i.discount)) AS value
    FROM     orders o JOIN order_items i ON i.order_id = o.order_id
    WHERE    o.status = 'completed'
    GROUP BY o.customer_id, o.order_id, o.order_date
),
numbered AS (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY customer_id
                                 ORDER BY order_date, order_id) AS n,
              COUNT(*)     OVER (PARTITION BY customer_id)      AS orders
    FROM   order_value
)
SELECT   customer_id, MAX(orders) AS orders,
         ROUND(100.0 * SUM(CASE WHEN n = 1 THEN value END) / SUM(value), 1) AS first_order_pct
FROM     numbered
WHERE    orders >= 2
GROUP BY customer_id
ORDER BY first_order_pct DESC
LIMIT    6;
```

<sub><b>Result</b></sub>

```text
┌─────────────┬────────┬─────────────────┐
│ customer_id │ orders │ first_order_pct │
├─────────────┼────────┼─────────────────┤
│           3 │      2 │              79 │
│          16 │      2 │              74 │
│          17 │      5 │            60.7 │
│          14 │      3 │            60.2 │
│           4 │      3 │            40.3 │
│           9 │      2 │              35 │
└─────────────┴────────┴─────────────────┘
(6 rows)
```

### Problem 4: Products bought together `MEDIUM` <sub>self join · market basket</sub>

Which pairs of products appear in the same order most often?

> **Approach**  
> A self-join of `order_items` on `order_id` with `a.product_id < b.product_id` (chapter 13) gives each pair once per order; then count.

```sql
SELECT   pa.name AS product_a, pb.name AS product_b, COUNT(*) AS orders_together
FROM     order_items a
JOIN     order_items b ON b.order_id = a.order_id AND b.product_id > a.product_id
JOIN     products pa   ON pa.product_id = a.product_id
JOIN     products pb   ON pb.product_id = b.product_id
GROUP BY pa.name, pb.name
HAVING   COUNT(*) >= 2
ORDER BY orders_together DESC, product_a
LIMIT    6;
```

<sub><b>Result</b></sub>

```text
┌─────────────────────┬─────────────────┬─────────────────┐
│ product_a           │ product_b       │ orders_together │
├─────────────────────┼─────────────────┼─────────────────┤
│ Cotton Bedsheet     │ Water Bottle    │               5 │
│ Mechanical Keyboard │ USB-C Hub       │               5 │
│ USB-C Hub           │ Water Bottle    │               5 │
│ Ceramic Mug         │ Water Bottle    │               4 │
│ USB-C Hub           │ Cotton Bedsheet │               4 │
│ Ceramic Mug         │ Cotton Bedsheet │               3 │
└─────────────────────┴─────────────────┴─────────────────┘
(6 rows)
```

### Problem 5: Rolling 7-day active users `HARD` <sub>date spine · range join · distinct count</sub>

For each day in March, how many distinct customers had any event in the 7 days ending that day?

> **Approach**  
> `COUNT(DISTINCT ...) OVER` with a frame is not allowed in most engines. Instead, build a date spine and join each day to the events in its 7-day window, then count distinct.

```sql
WITH RECURSIVE days(d) AS (
    SELECT DATE('2024-03-01') UNION ALL
    SELECT DATE(d, '+1 day') FROM days WHERE d < '2024-03-31'
)
SELECT   days.d                                 AS day,
         COUNT(DISTINCT e.customer_id)          AS wau_7d
FROM     days
LEFT JOIN events e
       ON e.event_time >= DATE(days.d, '-6 days')
      AND e.event_time <  DATE(days.d, '+1 day')
GROUP BY days.d
ORDER BY days.d
LIMIT    10;
```

<sub><b>Result</b></sub>

```text
┌────────────┬────────┐
│ day        │ wau_7d │
├────────────┼────────┤
│ 2024-03-01 │      3 │
│ 2024-03-02 │      7 │
│ 2024-03-03 │     10 │
│ 2024-03-04 │     10 │
│ 2024-03-05 │     12 │
│ 2024-03-06 │     13 │
│ 2024-03-07 │     15 │
│ 2024-03-08 │     16 │
│ 2024-03-09 │     17 │
│ 2024-03-10 │     16 │
└────────────┴────────┘
(10 rows)
```

### How to talk through a SQL interview question

1. **Restate the question** and pin down ambiguity: ties? NULLs? which date? "distinct"?
2. **Name the grain** of the answer — one row per what?
3. **Sketch the steps as CTEs** out loud before writing any SQL.
4. **Write it**, clause by clause, explaining the join type and each filter.
5. **Test it in your head** on a tiny example — including an empty group, a tie and a NULL.
6. **Mention scale**: which index or partition makes it fast, and where fan-out could bite.

> [!IMPORTANT]
> Interviewers grade the *reasoning* as much as the query. Saying "I'll use `DENSE_RANK` because the question says distinct salaries, and a `LEFT JOIN` so departments with nobody still appear" earns more than a silent perfect answer.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `MEDIUM` A feature `orders_last_30_days` is computed with `WHERE order_date >= DATE('now', '-30 days')`. What is wrong for a training table?

**Q2.** `EASY` Why hash the customer id rather than the row id for a train/test split of an orders table?

**Q3.** `CODE` Write a query listing customers whose completed-order revenue in Q2 (Apr–Jun) dropped by more than half compared with Q1 (Jan–Mar).

**Q4.** `TRICKY` Your model's test AUC is 0.97 on a churn problem where the industry expects \~0.75. What do you check first?

### Interview Corner: What interviewers ask

**Q: What is data leakage and how do you prevent it in SQL?**

**A:** Information that would not be available at prediction time making its way into the features. Prevent it with an explicit cut-off per training row: every feature join filtered to `< cutoff`, labels from `>= cutoff`, and train/test split by entity or by time.

**Q: How would you build a feature table for a churn model?**

**A:** One row per (customer, cut-off date). Features from strictly before the cut-off — recency, frequency, monetary, tenure, trends, category mix, support contacts. Label from a window after it. Repeat for several cut-offs, validate on the latest, check for leakage and fan-out with row counts.

**Q: How do you sample reproducibly in SQL?**

**A:** Filter on a hash of a stable id modulo 100 (or use `TABLESAMPLE` with a seed where supported). Hash the entity you want to keep together. Avoid `ORDER BY RANDOM()` — non-reproducible and a full sort.

**Q: Which SQL topics come up most in data-science interviews?**

**A:** Joins and their row counts, `GROUP BY`/`HAVING`, `CASE`-based conditional aggregation, window functions (rank, lag, running totals), date handling, NULL logic, and multi-step CTE problems: retention, funnels, consecutive streaks, top-N per group, and rolling metrics.

### Cheat Sheet: Revise this in 60 seconds

- **Point-in-time** — features `< cutoff`, labels `>= cutoff` — in the `ON` clause
- **Many cut-offs** — `UNION ALL` several snapshots; validate on the latest
- **Split** — `hash(entity_id) % 100 < 80` — stable and leak-free
- **Sample** — `hash(id) % 100 < k`; never `ORDER BY RANDOM()` at scale
- **Quality suite** — `UNION ALL` of `COUNT(*)` tests that should be 0
- **SQL vs pandas** — SQL to shrink the data, pandas once it fits in memory
- **Interview** — restate → grain → CTE plan → write → test edge cases → scale
- **Too-good model** — look for the missing time filter

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

It is relative to *today*, not to each row's cut-off date, so historical training rows get features computed from the future relative to their own prediction time. Use `order_date >= DATE(cutoff, '-30 days') AND order_date < cutoff`.

</details>

<details><summary><b>Q2</b> answer</summary>

So all of one customer's rows land in the same split. Otherwise the model sees part of a customer in training and is tested on the rest of the same customer — leakage that inflates the test score.

</details>

<details><summary><b>Q3</b> answer</summary>

```sql
WITH q AS (
    SELECT   o.customer_id,
             SUM(CASE WHEN o.order_date <  '2024-04-01'
                      THEN i.quantity * i.unit_price * (1 - i.discount) ELSE 0 END) AS q1,
             SUM(CASE WHEN o.order_date >= '2024-04-01'
                      THEN i.quantity * i.unit_price * (1 - i.discount) ELSE 0 END) AS q2
    FROM     orders o JOIN order_items i ON i.order_id = o.order_id
    WHERE    o.status = 'completed'
    GROUP BY o.customer_id
)
SELECT customer_id, ROUND(q1, 2) AS q1, ROUND(q2, 2) AS q2,
       ROUND(100.0 * (q2 - q1) / q1, 1) AS change_pct
FROM   q
WHERE  q1 > 0 AND q2 < 0.5 * q1
ORDER  BY change_pct;
```

<sub><b>Result</b></sub>

```text
┌─────────────┬──────────┬─────────┬────────────┐
│ customer_id │ q1       │ q2      │ change_pct │
├─────────────┼──────────┼─────────┼────────────┤
│           3 │  21631.8 │       0 │       -100 │
│          18 │   2599.1 │       0 │       -100 │
│          13 │  17413.2 │    1598 │      -90.8 │
│           4 │  21793.2 │  3867.3 │      -82.3 │
│          17 │ 19510.15 │  6845.2 │      -64.9 │
│           7 │  28302.6 │ 14059.1 │      -50.3 │
└─────────────┴──────────┴─────────┴────────────┘
(6 rows)
```

</details>

<details><summary><b>Q4</b> answer</summary>

Leakage. Look for any feature computed with data at or after the cut-off (including "last activity date" joined without a time filter), for the label's own signal leaking in (a cancellation flag, a status column), and for entity overlap between train and test. Almost every too-good model is a SQL `WHERE` clause that is missing.

</details>

---

[← 32 Analysing A/B Tests in SQL](32-analysing-a-b-tests-in-sql.md) · [Contents](../README.md) · [A.1 Function Reference →](A.1-function-reference.md)
