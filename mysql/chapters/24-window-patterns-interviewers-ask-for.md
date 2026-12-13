# 24 Window Patterns Interviewers Ask For

<sub>Level 5 · Window Functions · [Contents](../README.md)</sub>

Six patterns built from the last four chapters. Between them they cover most of what a data interview will throw at you, and most of what an analytics job needs on a Tuesday.

**In this chapter you will learn**

- Top N per group, and what to do about ties
- Deduplication: keeping exactly one row per key
- Gaps and islands: finding consecutive runs
- Sessionisation, funnels and a median without a percentile function

## 1. Pattern 1 — top N per group

### Problem 1: The two best-selling products in every category `MEDIUM` <sub>ROW_NUMBER · CTE</sub>

For each category, list its top two products by units sold, with the units and the rank.

> **Approach**  
> Aggregate to one row per product, rank within the category with `ROW_NUMBER`, then filter `rn <= 2` in the outer query. Add a tiebreaker to the `ORDER BY` so the choice is stable.

```sql
WITH product_units AS (
    SELECT   p.category, p.product_id, p.name, SUM(i.quantity) AS units
    FROM     order_items AS i
    JOIN     products AS p ON p.product_id = i.product_id
    GROUP BY p.category, p.product_id, p.name
),
ranked AS (
    SELECT category, name, units,
           ROW_NUMBER() OVER (PARTITION BY category
                              ORDER BY units DESC, product_id) AS rn
    FROM   product_units
)
SELECT category, rn, name, units
FROM   ranked
WHERE  rn <= 2
ORDER  BY category, rn;
```

<sub><b>Result</b></sub>

```text
+-------------+----+-----------------------------+-------+
| category    | rn | name                        | units |
+-------------+----+-----------------------------+-------+
| books       |  1 | Deep Learning               |    21 |
| books       |  2 | SQL Puzzles                 |    20 |
| electronics |  1 | Noise Cancelling Headphones |    17 |
| electronics |  2 | Mechanical Keyboard         |    17 |
| home        |  1 | Cotton Bedsheet             |    26 |
| home        |  2 | Ceramic Mug                 |    12 |
| sports      |  1 | Yoga Mat                    |    18 |
| sports      |  2 | Water Bottle                |    13 |
| toys        |  1 | Building Blocks             |    11 |
| toys        |  2 | Wooden Puzzle               |     9 |
+-------------+----+-----------------------------+-------+
10 rows in set
```

Swap `ROW_NUMBER` for `RANK` if tied products should **all** be included — then "top 2" may return three rows. Neither is more correct; the question decides.

## 2. Pattern 2 — deduplication

Duplicate rows arrive from re-run pipelines, retried API calls and merged systems. The standard fix: number the rows within each key, keep number 1, and say explicitly which one that is.

**Find the duplicates and number them**

```sql
WITH numbered AS (
    SELECT payment_id, order_id, amount, method, paid_at,
           ROW_NUMBER() OVER (PARTITION BY order_id
                              ORDER BY paid_at, payment_id) AS rn,
           COUNT(*)     OVER (PARTITION BY order_id)         AS copies
    FROM   payments
)
SELECT payment_id, order_id, amount, method, rn, copies
FROM   numbered
WHERE  copies > 1
ORDER  BY order_id, rn;
```

<sub><b>Result</b></sub>

```text
+------------+----------+---------+--------+----+--------+
| payment_id | order_id | amount  | method | rn | copies |
+------------+----------+---------+--------+----+--------+
|       5016 |     1029 | 4149.00 | card   |  1 |      2 |
|       5046 |     1029 | 4149.00 | card   |  2 |      2 |
+------------+----------+---------+--------+----+--------+
2 rows in set
```

**Keep the earliest payment per order — the total is now correct**

```sql
WITH numbered AS (
    SELECT payment_id, order_id, amount,
           ROW_NUMBER() OVER (PARTITION BY order_id ORDER BY paid_at, payment_id) AS rn
    FROM   payments
)
SELECT   COUNT(*)                   AS kept_rows,
         ROUND(SUM(amount), 2)      AS revenue_deduplicated
FROM     numbered
WHERE    rn = 1;
```

<sub><b>Result</b></sub>

```text
+-----------+----------------------+
| kept_rows | revenue_deduplicated |
+-----------+----------------------+
|        46 |            265257.20 |
+-----------+----------------------+
1 row in set
```

> [!IMPORTANT]
> `ORDER BY` inside the `PARTITION` is **the policy decision**: earliest, latest, highest amount, most complete record. Write it deliberately and put a comment next to it. A deduplication whose rule nobody can state is a time bomb.

## 3. Pattern 3 — gaps and islands

Find runs of consecutive things: streaks of active days, unbroken id ranges, periods with no orders. The trick is beautiful: **subtract a row number from the value**. Within a consecutive run the difference is constant, so you can group by it.

**Runs of consecutive days that had at least one order**

```sql
WITH days AS (
    SELECT DISTINCT order_date FROM orders
    WHERE order_date >= '2024-01-01' AND order_date < '2024-03-01'
),
grouped AS (
    SELECT order_date,
           ROW_NUMBER() OVER (ORDER BY order_date)                              AS rn,
           order_date - INTERVAL ROW_NUMBER() OVER (ORDER BY order_date) DAY    AS island_key
    FROM   days
)
SELECT   island_key,
         COUNT(*)        AS consecutive_days,
         MIN(order_date) AS run_start,
         MAX(order_date) AS run_end
FROM     grouped
GROUP BY island_key
HAVING   COUNT(*) > 1
ORDER BY consecutive_days DESC, run_start;
```

<sub><b>Result</b></sub>

```text
+------------+------------------+------------+------------+
| island_key | consecutive_days | run_start  | run_end    |
+------------+------------------+------------+------------+
| 2024-01-15 |                4 | 2024-01-22 | 2024-01-25 |
| 2024-01-07 |                2 | 2024-01-11 | 2024-01-12 |
| 2024-01-26 |                2 | 2024-02-06 | 2024-02-07 |
| 2024-02-09 |                2 | 2024-02-25 | 2024-02-26 |
+------------+------------------+------------+------------+
4 rows in set
```

<p align="center"><img src="../images/24-window-patterns-interviewers-ask-for-1.png" alt="Consecutive dates advance in step with the row number, so the difference stays fixed. A gap in the dates makes the diffe" width="723"></p>

<sub>Consecutive dates advance in step with the row number, so the difference stays fixed. A gap in the dates makes the difference jump — and that is the new island.</sub>

## 4. Pattern 4 — sessionisation

A session is a run of events with no long gap. `LAG` finds each gap, a flag marks every gap over the threshold, and a running `SUM` of those flags numbers the sessions.

**30-minute sessionisation from raw events**

```sql
WITH gaps AS (
    SELECT customer_id, event_time, event_type,
           TIMESTAMPDIFF(SECOND,
                         LAG(event_time) OVER (PARTITION BY customer_id ORDER BY event_time),
                         event_time) / 60                    AS minutes_since_previous
    FROM   events
),
flagged AS (
    SELECT *,
           CASE WHEN minutes_since_previous IS NULL
                  OR minutes_since_previous > 30 THEN 1 ELSE 0 END AS is_new_session
    FROM   gaps
),
sessionised AS (
    SELECT customer_id, event_time, event_type,
           SUM(is_new_session) OVER (PARTITION BY customer_id
                                     ORDER BY event_time
                                     ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)
             AS session_number
    FROM   flagged
)
SELECT   customer_id, session_number,
         COUNT(*)            AS events,
         MIN(event_time)     AS started,
         ROUND(TIMESTAMPDIFF(SECOND, MIN(event_time), MAX(event_time)) / 60, 1)
           AS minutes
FROM     sessionised
GROUP BY customer_id, session_number
ORDER BY events DESC, customer_id
LIMIT    8;
```

<sub><b>Result</b></sub>

```text
+-------------+----------------+--------+---------------------+---------+
| customer_id | session_number | events | started             | minutes |
+-------------+----------------+--------+---------------------+---------+
|           2 |             23 |      6 | 2024-03-31 08:18:04 |    42.1 |
|           2 |             16 |      6 | 2024-03-22 11:10:44 |    29.6 |
|          12 |              8 |      6 | 2024-03-26 12:55:43 |    51.3 |
|          14 |             15 |      6 | 2024-03-29 11:45:16 |    27.0 |
|           2 |             14 |      5 | 2024-03-21 12:40:29 |    38.7 |
|           4 |              4 |      5 | 2024-03-14 08:14:41 |    28.6 |
|           5 |             11 |      5 | 2024-03-22 10:20:46 |    28.1 |
|           5 |              9 |      5 | 2024-03-15 08:39:54 |    40.1 |
+-------------+----------------+--------+---------------------+---------+
8 rows in set
```

> [!NOTE]
> This is exactly how web analytics tools define a session, and it is a very common interview task. The three steps — gap, flag, running sum — are worth memorising as a unit; the same shape solves "consecutive logins", "streaks" and "shifts".

## 5. Pattern 5 — the funnel

**A four-step funnel, one row, one scan**

```sql
WITH first_step AS (
    SELECT   customer_id, session_id,
             MAX(CASE WHEN event_type = 'view'        THEN 1 ELSE 0 END) AS viewed,
             MAX(CASE WHEN event_type = 'add_to_cart' THEN 1 ELSE 0 END) AS carted,
             MAX(CASE WHEN event_type = 'checkout'    THEN 1 ELSE 0 END) AS checked_out,
             MAX(CASE WHEN event_type = 'purchase'    THEN 1 ELSE 0 END) AS purchased
    FROM     events
    GROUP BY customer_id, session_id
)
SELECT SUM(viewed)      AS sessions_viewed,
       SUM(carted)      AS added_to_cart,
       SUM(checked_out) AS reached_checkout,
       SUM(purchased)   AS purchased,
       ROUND(100.0 * SUM(carted)      / NULLIF(SUM(viewed), 0), 1)  AS view_to_cart_pct,
       ROUND(100.0 * SUM(checked_out) / NULLIF(SUM(carted), 0), 1)  AS cart_to_checkout_pct,
       ROUND(100.0 * SUM(purchased)   / NULLIF(SUM(checked_out), 0), 1) AS checkout_to_buy_pct
FROM   first_step;
```

<sub><b>Result</b></sub>

```text
+------------+------------+------------+-----------+------------+------------+-------------+
| sessions_viewed | added_to_cart | reached_checkout | purchased | view_to_cart_pct | cart_to_checkout_pct | checkout_to_buy_pct |
+------------+------------+------------+-----------+------------+------------+-------------+
|        248 |        146 |         83 |        44 |       58.9 |       56.8 |        53.0 |
+------------+------------+------------+-----------+------------+------------+-------------+
1 row in set
```

## 6. Pattern 6 — median and percentiles without a percentile function

MySQL has no `PERCENTILE_CONT` and no `MEDIAN`. It does not need them: `ROW_NUMBER` from both ends finds the middle, and `NTILE` or `PERCENT_RANK` give any other cut point.

**The median: the row(s) where the two rankings meet**

```sql
WITH ordered AS (
    SELECT price,
           ROW_NUMBER() OVER (ORDER BY price)      AS asc_n,
           ROW_NUMBER() OVER (ORDER BY price DESC) AS desc_n,
           COUNT(*)     OVER ()                    AS n
    FROM   products
)
SELECT ROUND(AVG(price), 2) AS median_price,
       MIN(n)               AS rows_used
FROM   ordered
WHERE  asc_n IN (desc_n, desc_n - 1, desc_n + 1);
```

<sub><b>Result</b></sub>

```text
+--------------+-----------+
| median_price | rows_used |
+--------------+-----------+
|      1224.50 |        14 |
+--------------+-----------+
1 row in set
```

For an odd number of rows exactly one row has `asc_n = desc_n`. For an even number, two rows sit either side and `AVG` takes their midpoint — which is the definition of the median.

**p50 / p75 / p90 from PERCENT_RANK**

```sql
WITH per_customer AS (
    SELECT   o.customer_id,
             SUM(i.quantity * i.unit_price * (1 - i.discount)) AS revenue
    FROM     orders AS o
    JOIN     order_items AS i ON i.order_id = o.order_id
    WHERE    o.status = 'completed'
    GROUP BY o.customer_id
),
ranked AS (
    SELECT revenue, PERCENT_RANK() OVER (ORDER BY revenue) AS pr
    FROM   per_customer
)
SELECT ROUND(MIN(CASE WHEN pr >= 0.50 THEN revenue END), 2) AS p50,
       ROUND(MIN(CASE WHEN pr >= 0.75 THEN revenue END), 2) AS p75,
       ROUND(MIN(CASE WHEN pr >= 0.90 THEN revenue END), 2) AS p90
FROM   ranked;
```

<sub><b>Result</b></sub>

```text
+----------+----------+----------+
| p50      | p75      | p90      |
+----------+----------+----------+
| 18594.35 | 25533.60 | 26355.35 |
+----------+----------+----------+
1 row in set
```

| Task | MySQL | PostgreSQL | SQLite |
|---|---|---|---|
| Median | `the trick above` | `PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY x)` | `the trick above` |
| Any percentile | `PERCENT_RANK` | `PERCENTILE_CONT(p) WITHIN GROUP (...)` | `PERCENT_RANK` / `NTILE` |
| Mode | `same` | `same` | `GROUP BY x ORDER BY COUNT(*) DESC LIMIT 1` |

> [!TIP]
> Report the **median** rather than the mean whenever the distribution is skewed — revenue per customer, session length, page load time. One whale customer moves the mean and not the median, and the median is what a human would call typical.

#### ✗ Top-N with `RANK` when you need exactly N

**Wrong**

```sql
WHERE rank <= 3
```

**Right**

```sql
WHERE rn <= 3   -- ROW_NUMBER
```

`RANK` returns more than 3 rows when there are ties at the boundary. Decide which you want and name the function accordingly.

#### ✗ Deduplicating without an explicit order

**Wrong**

```sql
ROW_NUMBER() OVER
  (PARTITION BY order_id)
```

**Right**

```sql
ROW_NUMBER() OVER
  (PARTITION BY order_id
   ORDER BY paid_at, payment_id)
```

With no `ORDER BY` the row you keep is arbitrary and may change between runs — a non-reproducible pipeline.

#### ✗ Sessionising without partitioning by user

**Wrong**

```sql
LAG(event_time) OVER
  (ORDER BY event_time)
```

**Right**

```sql
LAG(event_time) OVER
  (PARTITION BY customer_id
   ORDER BY event_time)
```

Without the partition, one user's event is compared with a different user's, and every session boundary is wrong.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `TRICKY` Why does the gaps-and-islands trick work?

**Q2.** `CODE` Write a query finding each customer's **first** order (one row per customer).

**Q3.** `MEDIUM` A session is defined as a 30-minute gap. Name the three steps.

**Q4.** `EASY` Why prefer the median to the mean for revenue per customer?

### Interview Corner: What interviewers ask

**Q: How do you remove duplicate rows keeping one per key?**

**A:** `ROW_NUMBER() OVER (PARTITION BY key ORDER BY <explicit rule>)` in a CTE, keep `rn = 1`. The ordering rule is the policy — earliest, latest, most complete — and should be stated in a comment.

**Q: Explain gaps and islands.**

**A:** Finding runs of consecutive values. Subtract a `ROW_NUMBER` from the value: within a run the difference is constant, so grouping by it gives one group per run, and `MIN`/`MAX` give each run's boundaries.

**Q: How would you sessionise event data?**

**A:** `LAG` for the gap per user, a flag for gaps over the threshold, a running `SUM` of the flag as the session id, then group by (user, session id) for length and event counts.

**Q: Calculate a median in SQL.**

**A:** `PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY x)` where it exists. Otherwise rank ascending and descending and average the rows where the two ranks meet — which handles both odd and even row counts.

### Cheat Sheet: Revise this in 60 seconds

- **Top N per group** — `ROW_NUMBER() OVER (PARTITION BY g ORDER BY m DESC)` → `rn <= N`
- **Ties included** — use `RANK()` instead
- **Dedup** — `ROW_NUMBER() OVER (PARTITION BY key ORDER BY rule)` → `rn = 1`
- **Gaps & islands** — group by `value − ROW_NUMBER()`
- **Sessionise** — `LAG` gap → flag > threshold → running `SUM` of the flag
- **Funnel** — `MAX(CASE WHEN step THEN 1 ELSE 0 END)` per session, then `SUM`
- **Median** — ascending rank = descending rank, then `AVG`
- **Percentiles** — `PERCENT_RANK()` and `MIN(CASE WHEN pr >= p THEN x END)`
- **Skewed data** — report the median, not the mean

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

Within a run of consecutive values, both the value and the row number increase by one per row, so their difference is constant. A gap advances the value by more than the row number, so the difference jumps — giving every run its own key to group by.

</details>

<details><summary><b>Q2</b> answer</summary>

```sql
WITH numbered AS (
    SELECT customer_id, order_id, order_date, status,
           ROW_NUMBER() OVER (PARTITION BY customer_id
                              ORDER BY order_date, order_id) AS rn
    FROM   orders
)
SELECT customer_id, order_id, order_date, status
FROM   numbered WHERE rn = 1
ORDER  BY order_date
LIMIT  6;
```

<sub><b>Result</b></sub>

```text
+-------------+----------+------------+-----------+
| customer_id | order_id | order_date | status    |
+-------------+----------+------------+-----------+
|          17 |     1008 | 2024-01-04 | completed |
|          16 |     1000 | 2024-01-06 | pending   |
|          14 |     1004 | 2024-01-08 | completed |
|           5 |     1006 | 2024-01-11 | returned  |
|           7 |     1005 | 2024-01-12 | completed |
|           2 |     1009 | 2024-01-19 | cancelled |
+-------------+----------+------------+-----------+
6 rows in set
```

</details>

<details><summary><b>Q3</b> answer</summary>

(1) `LAG` to get the gap to the previous event, partitioned by user. (2) A `CASE` flag that is 1 when the gap is NULL or over the threshold. (3) A running `SUM` of that flag to number the sessions.

</details>

<details><summary><b>Q4</b> answer</summary>

Revenue is heavily skewed: a handful of large customers pull the mean well above what a typical customer spends. The median is robust to those outliers and answers "what does a normal customer look like?".

</details>

---

[← 23 Frames, Running Totals and Moving Averages](23-frames-running-totals-and-moving-averages.md) · [Contents](../README.md) · [25 Creating Tables and Constraints →](25-creating-tables-and-constraints.md)
