# 31 Analytics Patterns: Cohorts, Retention and RFM

<sub>Level 6 · Building, Changing and Tuning · [Contents](../README.md)</sub>

The questions every product and growth team asks, written as SQL you can reuse: who comes back, how fast they leave, who your best customers are, and how concentrated revenue is.

**In this chapter you will learn**

- Defining a cohort, and building the classic retention triangle
- Monthly active customers, new versus returning, and churn
- RFM segmentation with `NTILE`
- Repeat-purchase rate, revenue concentration and a simple lifetime value

## 1. Cohorts: group people by when they started

A **cohort** is everyone who did their first thing in the same period — here, everyone whose first completed order fell in the same month. Comparing cohorts separates *"the product got better"* from *"we just acquired more people"*.

**Step 1 — assign every customer to a cohort**

```sql
WITH first_order AS (
    SELECT   customer_id,
             MIN(order_date)                       AS first_date,
             strftime('%Y-%m', MIN(order_date))    AS cohort
    FROM     orders
    WHERE    status = 'completed'
    GROUP BY customer_id
)
SELECT   cohort, COUNT(*) AS new_customers
FROM     first_order
GROUP BY cohort
ORDER BY cohort;
```

<sub><b>Result</b></sub>

```text
┌─────────┬───────────────┐
│ cohort  │ new_customers │
├─────────┼───────────────┤
│ 2024-01 │             4 │
│ 2024-02 │             3 │
│ 2024-03 │             5 │
│ 2024-04 │             4 │
└─────────┴───────────────┘
(4 rows)
```

**Step 2 — the retention triangle: active customers by months since first order**

```sql
WITH first_order AS (
    SELECT customer_id, strftime('%Y-%m', MIN(order_date)) AS cohort
    FROM   orders WHERE status = 'completed'
    GROUP  BY customer_id
),
activity AS (
    SELECT DISTINCT o.customer_id, strftime('%Y-%m', o.order_date) AS active_month
    FROM   orders AS o WHERE o.status = 'completed'
),
joined AS (
    SELECT f.cohort,
           a.customer_id,
           (CAST(substr(a.active_month, 1, 4) AS INTEGER) * 12
            + CAST(substr(a.active_month, 6, 2) AS INTEGER))
         - (CAST(substr(f.cohort, 1, 4) AS INTEGER) * 12
            + CAST(substr(f.cohort, 6, 2) AS INTEGER))
             AS month_number
    FROM   first_order AS f
    JOIN   activity    AS a ON a.customer_id = f.customer_id
)
SELECT   cohort,
         COUNT(DISTINCT CASE WHEN month_number = 0 THEN customer_id END) AS m0,
         COUNT(DISTINCT CASE WHEN month_number = 1 THEN customer_id END) AS m1,
         COUNT(DISTINCT CASE WHEN month_number = 2 THEN customer_id END) AS m2,
         COUNT(DISTINCT CASE WHEN month_number = 3 THEN customer_id END) AS m3,
         COUNT(DISTINCT CASE WHEN month_number = 4 THEN customer_id END) AS m4,
         COUNT(DISTINCT CASE WHEN month_number = 5 THEN customer_id END) AS m5
FROM     joined
GROUP BY cohort
ORDER BY cohort;
```

<sub><b>Result</b></sub>

```text
┌─────────┬────┬────┬────┬────┬────┬────┐
│ cohort  │ m0 │ m1 │ m2 │ m3 │ m4 │ m5 │
├─────────┼────┼────┼────┼────┼────┼────┤
│ 2024-01 │  4 │  3 │  0 │  2 │  3 │  2 │
│ 2024-02 │  3 │  2 │  0 │  1 │  1 │  0 │
│ 2024-03 │  5 │  1 │  3 │  1 │  0 │  0 │
│ 2024-04 │  4 │  1 │  1 │  0 │  0 │  0 │
└─────────┴────┴────┴────┴────┴────┴────┘
(4 rows)
```

| Code | What the database does |
|---|---|
| `first_order` | one row per customer: their cohort month. |
| `activity` | one row per (customer, month they bought something) — `DISTINCT` because two orders in one month are one active month. |
| `month_number` | months between the cohort and the activity month: year × 12 + month, subtracted. Month 0 is the first month itself. |
| `COUNT(DISTINCT CASE WHEN month_number = k ...)` | conditional aggregation (chapter 9) pivots each month offset into a column. |

It is a triangle because a cohort that started in April has not *had* a month 3 yet — those cells are 0 because the future has not happened, not because everybody left. Always state the data cut-off date next to a retention chart.

**Step 3 — as percentages of the cohort, which is how it is always presented**

```sql
WITH first_order AS (
    SELECT customer_id, strftime('%Y-%m', MIN(order_date)) AS cohort
    FROM   orders WHERE status = 'completed' GROUP BY customer_id
),
activity AS (
    SELECT DISTINCT customer_id, strftime('%Y-%m', order_date) AS active_month
    FROM   orders WHERE status = 'completed'
),
joined AS (
    SELECT f.cohort, a.customer_id,
           (CAST(substr(a.active_month,1,4) AS INTEGER)*12
            + CAST(substr(a.active_month,6,2) AS INTEGER))
         - (CAST(substr(f.cohort,1,4) AS INTEGER)*12
            + CAST(substr(f.cohort,6,2) AS INTEGER)) AS k
    FROM first_order f JOIN activity a ON a.customer_id = f.customer_id
),
sizes AS (SELECT cohort, COUNT(*) AS size FROM first_order GROUP BY cohort)
SELECT   j.cohort, s.size,
         ROUND(100.0 * COUNT(DISTINCT CASE WHEN k = 1 THEN j.customer_id END) / s.size) AS m1_pct,
         ROUND(100.0 * COUNT(DISTINCT CASE WHEN k = 2 THEN j.customer_id END) / s.size) AS m2_pct,
         ROUND(100.0 * COUNT(DISTINCT CASE WHEN k = 3 THEN j.customer_id END) / s.size) AS m3_pct
FROM     joined AS j JOIN sizes AS s ON s.cohort = j.cohort
GROUP BY j.cohort, s.size
ORDER BY j.cohort;
```

<sub><b>Result</b></sub>

```text
┌─────────┬──────┬────────┬────────┬────────┐
│ cohort  │ size │ m1_pct │ m2_pct │ m3_pct │
├─────────┼──────┼────────┼────────┼────────┤
│ 2024-01 │    4 │     75 │      0 │     50 │
│ 2024-02 │    3 │     67 │      0 │     33 │
│ 2024-03 │    5 │     20 │     60 │     20 │
│ 2024-04 │    4 │     25 │     25 │      0 │
└─────────┴──────┴────────┴────────┴────────┘
(4 rows)
```

> [!WARNING]
> With four or five customers per cohort, one person is 20–25 points of retention. Real analyses need hundreds per cohort before differences between cohorts mean anything — and the honest chart shows the cohort size beside every row, exactly as above.

## 2. Active, new, returning and churned

**Monthly active customers, split into new and returning**

```sql
WITH monthly AS (
    SELECT DISTINCT customer_id, strftime('%Y-%m', order_date) AS month
    FROM   orders WHERE status = 'completed'
),
labelled AS (
    SELECT m.month, m.customer_id,
           CASE WHEN m.month = MIN(m.month) OVER (PARTITION BY m.customer_id)
                THEN 'new' ELSE 'returning' END AS kind
    FROM   monthly AS m
)
SELECT   month,
         COUNT(*)                                          AS active,
         SUM(CASE WHEN kind = 'new'       THEN 1 ELSE 0 END) AS new_customers,
         SUM(CASE WHEN kind = 'returning' THEN 1 ELSE 0 END) AS returning_customers   -- not
                                                             -- just "returning": a keyword
FROM     labelled
GROUP BY month
ORDER BY month;
```

<sub><b>Result</b></sub>

```text
┌─────────┬────────┬───────────────┬─────────────────────┐
│ month   │ active │ new_customers │ returning_customers │
├─────────┼────────┼───────────────┼─────────────────────┤
│ 2024-01 │      4 │             4 │                   0 │
│ 2024-02 │      6 │             3 │                   3 │
│ 2024-03 │      7 │             5 │                   2 │
│ 2024-04 │      7 │             4 │                   3 │
│ 2024-05 │      8 │             0 │                   8 │
│ 2024-06 │      5 │             0 │                   5 │
└─────────┴────────┴───────────────┴─────────────────────┘
(6 rows)
```

**Churn signal: who was never seen again, who came back the very next month**

```sql
WITH monthly AS (
    SELECT DISTINCT customer_id, strftime('%Y-%m', order_date) AS month
    FROM   orders WHERE status = 'completed'
),
with_next AS (
    SELECT customer_id, month,
           LEAD(month) OVER (PARTITION BY customer_id ORDER BY month) AS next_active
    FROM   monthly
)
SELECT   month,
         COUNT(*) AS active,
         SUM(CASE WHEN next_active IS NULL THEN 1 ELSE 0 END)                     AS never_seen_again,
         SUM(CASE WHEN next_active = strftime('%Y-%m', DATE(month || '-01', '+1 month'))
                  THEN 1 ELSE 0 END)                                              AS back_next_month
FROM     with_next
WHERE    month < '2024-06'          -- the last month cannot show who comes back
GROUP BY month
ORDER BY month;
```

<sub><b>Result</b></sub>

```text
┌─────────┬────────┬──────────────────┬─────────────────┐
│ month   │ active │ never_seen_again │ back_next_month │
├─────────┼────────┼──────────────────┼─────────────────┤
│ 2024-01 │      4 │                0 │               3 │
│ 2024-02 │      6 │                0 │               2 │
│ 2024-03 │      7 │                2 │               1 │
│ 2024-04 │      7 │                2 │               4 │
│ 2024-05 │      8 │                7 │               1 │
└─────────┴────────┴──────────────────┴─────────────────┘
(5 rows)
```

> [!NOTE]
> "Churn" needs a definition before it needs SQL — *no order for 60 days*, *subscription cancelled*, *not seen again before the data cut-off*. Write the definition in a comment at the top of the query; two analysts with two definitions will otherwise produce two numbers and a long meeting.

## 3. RFM: recency, frequency, monetary

**RFM** scores every customer on three behaviours — how recently they bought, how often, and how much — and combines the scores into segments. It is crude, interpretable, and a surprisingly strong baseline for any customer model.

**Score, combine, label**

```sql
WITH per_customer AS (
    SELECT   o.customer_id,
             JULIANDAY('2024-07-01') - JULIANDAY(MAX(o.order_date))            AS recency_days,
             COUNT(DISTINCT o.order_id)                                         AS frequency,
             SUM(i.quantity * i.unit_price * (1 - i.discount))                  AS monetary
    FROM     orders AS o
    JOIN     order_items AS i ON i.order_id = o.order_id
    WHERE    o.status = 'completed'
    GROUP BY o.customer_id
),
scored AS (
    SELECT customer_id, recency_days, frequency, ROUND(monetary, 2) AS monetary,
           NTILE(3) OVER (ORDER BY recency_days DESC) AS r,   -- recent = high score
           NTILE(3) OVER (ORDER BY frequency)         AS f,
           NTILE(3) OVER (ORDER BY monetary)          AS m
    FROM   per_customer
)
SELECT   customer_id, CAST(recency_days AS INTEGER) AS recency_days, frequency, monetary,
         r || f || m AS rfm,
         CASE WHEN r = 3 AND f >= 2 AND m >= 2 THEN 'champion'
              WHEN r = 1 AND m >= 2             THEN 'at risk — was valuable'
              WHEN r = 1                        THEN 'lapsed'
              WHEN f = 1                        THEN 'new / occasional'
              ELSE                                   'steady' END AS segment
FROM     scored
ORDER BY rfm DESC, monetary DESC;
```

<sub><b>Result</b></sub>

```text
┌─────────────┬──────────────┬───────────┬──────────┬─────┬────────────────────────┐
│ customer_id │ recency_days │ frequency │ monetary │ rfm │ segment                │
├─────────────┼──────────────┼───────────┼──────────┼─────┼────────────────────────┤
│          17 │            7 │         5 │ 26355.35 │ 333 │ champion               │
│           4 │            3 │         3 │  25660.5 │ 333 │ champion               │
│           5 │           18 │         5 │ 22817.15 │ 333 │ champion               │
│           6 │            3 │         3 │ 18594.35 │ 322 │ champion               │
│           2 │           22 │         2 │   6294.2 │ 311 │ new / occasional       │
│           7 │           41 │         6 │  42361.7 │ 233 │ steady                 │
│          13 │           35 │         3 │  19011.2 │ 232 │ steady                 │
│          14 │           38 │         3 │ 16772.35 │ 222 │ steady                 │
│          16 │           35 │         2 │  15036.3 │ 221 │ steady                 │
│           8 │           36 │         2 │     6196 │ 211 │ new / occasional       │
│           3 │          106 │         2 │  21631.8 │ 122 │ at risk — was valuable │
│          12 │           59 │         3 │  17753.8 │ 122 │ at risk — was valuable │
│           1 │           68 │         1 │  25533.6 │ 113 │ at risk — was valuable │
│          15 │           77 │         1 │  10237.1 │ 111 │ lapsed                 │
│           9 │           54 │         2 │  10174.9 │ 111 │ lapsed                 │
│          18 │          121 │         1 │   2599.1 │ 111 │ lapsed                 │
└─────────────┴──────────────┴───────────┴──────────┴─────┴────────────────────────┘
(16 rows)
```

> [!IMPORTANT]
> Note `ORDER BY recency_days DESC` for the `r` score: the *fewest* days since the last order should get the *highest* score. Getting one direction backwards silently labels your best customers as lapsed.

## 4. Repeat rate, concentration and a simple LTV

**Repeat-purchase rate**

```sql
WITH per_customer AS (
    SELECT customer_id, COUNT(*) AS orders
    FROM   orders WHERE status = 'completed'
    GROUP  BY customer_id
)
SELECT COUNT(*)                                                     AS buyers,
       SUM(CASE WHEN orders >= 2 THEN 1 ELSE 0 END)                 AS repeat_buyers,
       ROUND(100.0 * SUM(CASE WHEN orders >= 2 THEN 1 ELSE 0 END) / COUNT(*), 1) AS repeat_rate_pct,
       ROUND(AVG(orders), 2)                                        AS orders_per_buyer
FROM   per_customer;
```

<sub><b>Result</b></sub>

```text
┌────────┬───────────────┬─────────────────┬──────────────────┐
│ buyers │ repeat_buyers │ repeat_rate_pct │ orders_per_buyer │
├────────┼───────────────┼─────────────────┼──────────────────┤
│     16 │            13 │            81.3 │             2.75 │
└────────┴───────────────┴─────────────────┴──────────────────┘
(1 row)
```

**Revenue concentration — the Pareto curve as a table**

```sql
WITH revenue AS (
    SELECT   o.customer_id, SUM(i.quantity * i.unit_price * (1 - i.discount)) AS rev
    FROM     orders AS o JOIN order_items AS i ON i.order_id = o.order_id
    WHERE    o.status = 'completed'
    GROUP BY o.customer_id
),
ranked AS (
    SELECT customer_id, rev,
           ROW_NUMBER() OVER (ORDER BY rev DESC)                    AS rnk,
           COUNT(*)     OVER ()                                     AS n,
           SUM(rev)     OVER (ORDER BY rev DESC
                              ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running,
           SUM(rev)     OVER ()                                     AS total
    FROM   revenue
)
SELECT rnk,
       ROUND(100.0 * rnk / n)          AS top_pct_of_customers,
       ROUND(100.0 * running / total)  AS pct_of_revenue
FROM   ranked
ORDER  BY rnk
LIMIT  6;
```

<sub><b>Result</b></sub>

```text
┌─────┬──────────────────────┬────────────────┐
│ rnk │ top_pct_of_customers │ pct_of_revenue │
├─────┼──────────────────────┼────────────────┤
│   1 │                    6 │             15 │
│   2 │                   13 │             24 │
│   3 │                   19 │             33 │
│   4 │                   25 │             42 │
│   5 │                   31 │             50 │
│   6 │                   38 │             57 │
└─────┴──────────────────────┴────────────────┘
(6 rows)
```

Read across a row: *the top N% of customers produce M% of revenue*. The classic 80/20 is rarely exact, but the shape — a steep start that flattens — appears in almost every business, and it is why "protect the top decile" is such a common strategy.

**Ingredients of a (very) simple lifetime value**

```sql
WITH per_customer AS (
    SELECT   o.customer_id,
             SUM(i.quantity * i.unit_price * (1 - i.discount))                   AS revenue,
             JULIANDAY(MAX(o.order_date)) - JULIANDAY(MIN(o.order_date)) + 1    AS active_days
    FROM     orders AS o JOIN order_items AS i ON i.order_id = o.order_id
    WHERE    o.status = 'completed'
    GROUP BY o.customer_id
)
SELECT ROUND(AVG(revenue), 2)                    AS avg_revenue_per_buyer,
       ROUND(SUM(revenue) / SUM(active_days) * 30, 2) AS revenue_per_buyer_per_30_days,
       ROUND(AVG(active_days), 1)                AS avg_days_between_first_and_last
FROM   per_customer;
```

<sub><b>Result</b></sub>

```text
┌───────────────────────┬───────────────────────────────┬─────────────────────────────────┐
│ avg_revenue_per_buyer │ revenue_per_buyer_per_30_days │ avg_days_between_first_and_last │
├───────────────────────┼───────────────────────────────┼─────────────────────────────────┤
│              17939.34 │                       7134.12 │                            75.4 │
└───────────────────────┴───────────────────────────────┴─────────────────────────────────┘
(1 row)
```

> [!NOTE]
> A real LTV model needs survival curves, margins and discounting, and usually lives in Python. But every one of its inputs — revenue per period, retention per cohort, active lifetime — comes out of SQL shaped exactly like the queries in this chapter.

#### ✗ Cohort by signup, activity by anything

**Wrong**

```sql
cohort = signup month
active  = any event
```

**Right**

```sql
cohort = first PURCHASE month
active  = a PURCHASE that month
```

Mixing definitions makes month 0 retention less than 100% and the chart uninterpretable. Use the same event for "start" and for "active".

#### ✗ Reading the triangle's empty corner as churn

**Wrong**

```sql
-- June cohort, month 3: 0%
```

**Right**

```sql
-- June cohort, month 3: not yet observable
```

The future has not happened. Blank those cells or label them, never plot them as zero.

#### ✗ RFM scores pointing the wrong way

**Wrong**

```sql
NTILE(3) OVER (ORDER BY recency_days) AS r
```

**Right**

```sql
NTILE(3) OVER (ORDER BY recency_days DESC) AS r
```

Smaller recency is better. Ascending order gives the most recent customers the *lowest* score.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `EASY` What is month 0 retention, always?

**Q2.** `CODE` Write a query for monthly active customers (completed orders) and the share of them who had also been active in the previous month.

**Q3.** `MEDIUM` Why compare cohorts instead of total monthly revenue?

**Q4.** `TRICKY` Revenue concentration shows the top 10% of customers bring 45% of revenue. What would you check before acting on it?

### Interview Corner: What interviewers ask

**Q: How do you build a retention cohort table in SQL?**

**A:** Find each user's cohort (first period of the defining event), list every (user, active period), compute the period offset between them, then pivot counts of distinct users by offset with conditional aggregation — and divide by cohort size.

**Q: How would you define and measure churn?**

**A:** Agree a definition first (inactivity window, explicit cancellation), then compute per period the share of active users who are not active in the next period — `LEAD` over each user's active periods. Exclude periods too recent to observe.

**Q: What is RFM?**

**A:** Recency, frequency and monetary value — each scored (often by quantile with `NTILE`) and combined into segments such as champions, at-risk and lapsed. A simple, explainable baseline for targeting and churn models.

### Cheat Sheet: Revise this in 60 seconds

- **Cohort** — users grouped by the period of their first defining event
- **Month offset** — `(y2*12+m2) − (y1*12+m1)`
- **Triangle** — `COUNT(DISTINCT CASE WHEN k = n THEN user END)` per offset column
- **Percent** — ÷ cohort size; show the size beside the row
- **New vs returning** — `month = MIN(month) OVER (PARTITION BY user)`
- **Churn** — define it; `LEAD(month)` per user; skip the last observable period
- **RFM** — `NTILE` per dimension — recency **DESC**
- **Pareto** — running `SUM ... ORDER BY rev DESC` ÷ total
- **Always state** — the data cut-off date

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

100% — by definition every member of a cohort was active in the month that defines the cohort. If your month 0 is not 100%, the cohort and activity definitions disagree.

</details>

<details><summary><b>Q2</b> answer</summary>

```sql
WITH m AS (
    SELECT DISTINCT customer_id, strftime('%Y-%m', order_date) AS month
    FROM   orders WHERE status = 'completed'
),
w AS (
    SELECT customer_id, month,
           LAG(month) OVER (PARTITION BY customer_id ORDER BY month) AS prev
    FROM   m
)
SELECT   month,
         COUNT(*) AS active,
         ROUND(100.0 * SUM(CASE WHEN prev = strftime('%Y-%m',
               DATE(month || '-01', '-1 month')) THEN 1 ELSE 0 END) / COUNT(*), 1)
           AS pct_retained_from_last_month
FROM     w
GROUP BY month
ORDER BY month;
```

<sub><b>Result</b></sub>

```text
┌─────────┬────────┬──────────────────────────────┐
│ month   │ active │ pct_retained_from_last_month │
├─────────┼────────┼──────────────────────────────┤
│ 2024-01 │      4 │                            0 │
│ 2024-02 │      6 │                           50 │
│ 2024-03 │      7 │                         28.6 │
│ 2024-04 │      7 │                         14.3 │
│ 2024-05 │      8 │                           50 │
│ 2024-06 │      5 │                           20 │
└─────────┴────────┴──────────────────────────────┘
(6 rows)
```

</details>

<details><summary><b>Q3</b> answer</summary>

Total revenue mixes two effects: how many new customers you acquired and how well you keep them. A growing total can hide falling retention if acquisition is rising faster. Cohorts hold the starting group fixed, so a change in their curve is a change in behaviour.

</details>

<details><summary><b>Q4</b> answer</summary>

Whether the top customers are genuinely distinct businesses (not one account split, or a reseller), whether a single huge order drives it, how stable the ranking is month to month, and whether refunds and returns have been netted out.

</details>

---

[← 30 Writing SQL People Can Read](30-writing-sql-people-can-read.md) · [Contents](../README.md) · [32 Analysing A/B Tests in SQL →](32-analysing-a-b-tests-in-sql.md)
