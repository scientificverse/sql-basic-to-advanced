# 32 Analysing A/B Tests in SQL

<sub>Level 6 · Building, Changing and Tuning · [Contents](../README.md)</sub>

An experiment is only as trustworthy as the query that reads it. This chapter computes a proper readout — sanity checks first, then the metric, the uncertainty and the decision — entirely in SQL.

**In this chapter you will learn**

- Sanity checks before results: assignment balance and sample-ratio mismatch
- Choosing the unit of analysis, and why sessions are not independent
- Conversion and revenue per user, with standard errors and a z-test
- Guardrails, novelty effects, and what a small sample can and cannot tell you

## 1. The experiment in the `shop` database

`ab_assignments` puts each customer into variant **A** or **B** on 2024-03-01, and `events` records what they did in March. The question: did variant B change the purchase rate?

**Who is in which arm**

```sql
SELECT   variant,
         COUNT(*)                 AS customers,
         MIN(assigned_at)         AS from_date,
         MAX(assigned_at)         AS to_date
FROM     ab_assignments
GROUP BY variant;
```

<sub><b>Result</b></sub>

```text
+---------+-----------+------------+------------+
| variant | customers | from_date  | to_date    |
+---------+-----------+------------+------------+
| A       |        10 | 2024-03-01 | 2024-03-01 |
| B       |        10 | 2024-03-01 | 2024-03-01 |
+---------+-----------+------------+------------+
2 rows in set
```

> [!WARNING]
> In this sample database the split is by odd/even `customer_id` — deterministic, not random, and only 20 people. It is perfect for practising the SQL and useless for a real decision. Everything below shows how the readout is *built*; the closing section shows why this particular one cannot conclude anything.

## 2. Sanity checks come first

Before looking at any outcome, check that the experiment ran the way it was designed. A broken assignment invalidates every number after it, however significant it looks.

**Sample-ratio mismatch (SRM): is the split what we designed?**

```sql
WITH counts AS (
    SELECT variant, COUNT(*) AS n FROM ab_assignments GROUP BY variant
),
tot AS (SELECT SUM(n) AS total FROM counts)
SELECT c.variant, c.n,
       ROUND(1.0 * c.n / t.total, 3)                              AS share,
       0.5                                                        AS expected_share,
       ROUND((c.n - 0.5 * t.total) * (c.n - 0.5 * t.total) / (0.5 * t.total), 3) AS chi_sq_part
FROM   counts AS c CROSS JOIN tot AS t;
```

<sub><b>Result</b></sub>

```text
+---------+----+-------+----------------+-------------+
| variant | n  | share | expected_share | chi_sq_part |
+---------+----+-------+----------------+-------------+
| A       | 10 | 0.500 |            0.5 |       0.000 |
| B       | 10 | 0.500 |            0.5 |       0.000 |
+---------+----+-------+----------------+-------------+
2 rows in set
```

Sum the `chi_sq_part` column for the chi-square statistic with 1 degree of freedom; a value above 3.84 means p &lt; 0.05 and the split is **suspicious**. A real SRM usually means a bug — a variant that crashes for some browsers, a redirect that loses users — and the right response is to stop and investigate, not to analyse the results.

**Exposure check: did everyone assigned actually show up, and only after assignment?**

```sql
SELECT   a.variant,
         COUNT(DISTINCT a.customer_id)                         AS assigned,
         COUNT(DISTINCT e.customer_id)                         AS seen_in_events,
         COUNT(DISTINCT CASE WHEN e.event_time < '2024-03-01'
                             THEN e.customer_id END)            AS events_before_assignment
FROM     ab_assignments AS a
LEFT JOIN events AS e ON e.customer_id = a.customer_id
GROUP BY a.variant;
```

<sub><b>Result</b></sub>

```text
+---------+----------+----------------+--------------------------+
| variant | assigned | seen_in_events | events_before_assignment |
+---------+----------+----------------+--------------------------+
| A       |       10 |              9 |                        0 |
| B       |       10 |              9 |                        0 |
+---------+----------+----------------+--------------------------+
2 rows in set
```

## 3. Choose the unit of analysis

Customers were randomised, so **customers** are the independent units. Sessions are not: one keen customer contributes many sessions, and their sessions resemble each other. Treating sessions as independent shrinks the standard error and manufactures false confidence.

**Per session — tempting, but not the randomisation unit**

```sql
SELECT   a.variant,
         COUNT(DISTINCT e.session_id)                                           AS sessions,
         COUNT(DISTINCT CASE WHEN e.event_type = 'purchase'
                             THEN e.session_id END)                    AS purchase_sessions,
         ROUND(100.0 * COUNT(DISTINCT CASE WHEN e.event_type = 'purchase' THEN e.session_id END)
               / COUNT(DISTINCT e.session_id), 2)                               AS session_conv_pct
FROM     ab_assignments AS a
JOIN     events AS e ON e.customer_id = a.customer_id
GROUP BY a.variant;
```

<sub><b>Result</b></sub>

```text
+---------+----------+-------------------+------------------+
| variant | sessions | purchase_sessions | session_conv_pct |
+---------+----------+-------------------+------------------+
| A       |      123 |                21 |            17.07 |
| B       |      125 |                23 |            18.40 |
+---------+----------+-------------------+------------------+
2 rows in set
```

**Per customer — the unit that was randomised**

```sql
WITH per_customer AS (
    SELECT a.customer_id, a.variant,
           MAX(CASE WHEN e.event_type = 'purchase' THEN 1 ELSE 0 END) AS purchased,
           COUNT(DISTINCT e.session_id)                              AS sessions
    FROM   ab_assignments AS a
    LEFT JOIN events AS e ON e.customer_id = a.customer_id
                         AND e.event_time >= a.assigned_at
    GROUP  BY a.customer_id, a.variant
)
SELECT   variant,
         COUNT(*)                       AS customers,
         SUM(purchased)                 AS purchasers,
         ROUND(AVG(purchased), 3)       AS conversion,
         ROUND(AVG(sessions), 1)        AS sessions_per_customer
FROM     per_customer
GROUP BY variant;
```

<sub><b>Result</b></sub>

```text
+---------+-----------+------------+------------+-----------------------+
| variant | customers | purchasers | conversion | sessions_per_customer |
+---------+-----------+------------+------------+-----------------------+
| A       |        10 |          8 |      0.800 |                  12.3 |
| B       |        10 |          8 |      0.800 |                  12.5 |
+---------+-----------+------------+------------+-----------------------+
2 rows in set
```

> [!IMPORTANT]
> **Analyse at the level you randomised.** If you randomise users, the metric is per user (`purchased` = 0/1 per user, then averaged). If you must report a per-session ratio, its variance needs the delta method or a bootstrap over users — not the naive session count.

## 4. The readout: difference, standard error, z

For a conversion rate p measured on n users, the standard error is √(p(1−p)/n). The difference between two independent arms has standard error √(SE_A² + SE_B²), and z = difference ÷ SE. All of it is arithmetic SQL can do:

**Two-proportion z-test, per customer, in SQL**

```sql
WITH per_customer AS (
    SELECT a.customer_id, a.variant,
           MAX(CASE WHEN e.event_type = 'purchase' THEN 1.0 ELSE 0.0 END) AS y
    FROM   ab_assignments AS a
    LEFT JOIN events AS e ON e.customer_id = a.customer_id AND e.event_time >= a.assigned_at
    GROUP  BY a.customer_id, a.variant
),
arms AS (
    SELECT variant, COUNT(*) AS n, AVG(y) AS p
    FROM   per_customer GROUP BY variant
),
a AS (SELECT * FROM arms WHERE variant = 'A'),
b AS (SELECT * FROM arms WHERE variant = 'B')
SELECT ROUND(a.p, 3)                                              AS conv_a,
       ROUND(b.p, 3)                                              AS conv_b,
       ROUND(b.p - a.p, 3)                                        AS diff,
       ROUND(SQRT(a.p*(1-a.p)/a.n + b.p*(1-b.p)/b.n), 3)          AS se_diff,
       ROUND((b.p - a.p) / NULLIF(SQRT(a.p*(1-a.p)/a.n + b.p*(1-b.p)/b.n), 0), 2) AS z,
       ROUND(b.p - a.p - 1.96 * SQRT(a.p*(1-a.p)/a.n + b.p*(1-b.p)/b.n), 3) AS ci_low,
       ROUND(b.p - a.p + 1.96 * SQRT(a.p*(1-a.p)/a.n + b.p*(1-b.p)/b.n), 3) AS ci_high
FROM   a CROSS JOIN b;
```

<sub><b>Result</b></sub>

```text
+--------+--------+-------+---------+-----+--------+---------+
| conv_a | conv_b | diff  | se_diff | z   | ci_low | ci_high |
+--------+--------+-------+---------+-----+--------+---------+
|  0.800 |  0.800 | 0.000 |   0.179 | 0.0 | -0.351 |   0.351 |
+--------+--------+-------+---------+-----+--------+---------+
1 row in set
```

| Code | What MySQL does |
|---|---|
| `MAX(CASE ... THEN 1.0 ...) AS y` | one 0/1 outcome per randomised customer. `1.0` keeps the average decimal. |
| `AVG(y) AS p` | the conversion rate of each arm. |
| `SQRT(a.p*(1-a.p)/a.n + ...)` | standard error of the difference of two independent proportions. |
| `(b.p - a.p) / NULLIF(SE, 0)` | the z statistic; \|z\| > 1.96 ⇔ p &lt; 0.05 two-sided. |
| `± 1.96 × SE` | a 95% confidence interval for the difference — report this, not just z. |

> [!TIP]
> Report the **confidence interval**, not only the p-value. "B changed conversion by +x points, 95% CI [−a, +b]" tells a decision-maker both the best guess and how unsure it is. An interval that straddles zero and is wider than any effect you care about means *inconclusive*, not *no effect*.

### A continuous metric: revenue per customer

**Mean, standard deviation and standard error per arm — no STDDEV function needed**

```sql
WITH spend AS (
    SELECT   a.customer_id, a.variant,
             COALESCE(SUM(CASE WHEN o.order_date >= '2024-03-01' AND o.order_date < '2024-04-01'
                               AND o.status = 'completed'
                          THEN i.quantity * i.unit_price * (1 - i.discount) END), 0) AS revenue
    FROM     ab_assignments AS a
    LEFT JOIN orders AS o      ON o.customer_id = a.customer_id
    LEFT JOIN order_items AS i ON i.order_id    = o.order_id
    GROUP BY a.customer_id, a.variant
)
SELECT   variant,
         COUNT(*)                                             AS n,
         ROUND(AVG(revenue), 2)                               AS mean_rev,
         ROUND(SQRT(SUM((revenue - m) * (revenue - m)) / (COUNT(*) - 1)), 2) AS sd_rev,
         ROUND(SQRT(SUM((revenue - m) * (revenue - m)) / (COUNT(*) - 1))
               / SQRT(COUNT(*)), 2)                    AS se_mean
FROM    (SELECT spend.*, AVG(revenue) OVER (PARTITION BY variant) AS m FROM spend) AS t
GROUP BY variant;
```

<sub><b>Result</b></sub>

```text
+---------+----+----------+---------+---------+
| variant | n  | mean_rev | sd_rev  | se_mean |
+---------+----+----------+---------+---------+
| A       | 10 |  2551.51 |  5491.5 | 1736.56 |
| B       | 10 |  2175.28 | 3656.45 | 1156.27 |
+---------+----+----------+---------+---------+
2 rows in set
```

> [!NOTE]
> `LEFT JOIN` and `COALESCE(..., 0)` are essential: customers who bought nothing must count as **zero**, not disappear. Dropping non-buyers turns *revenue per user* into *revenue per buyer*, a different metric that can move in the opposite direction.

## 5. Guardrails, novelty, and the honest conclusion

**Novelty check: does any difference fade over the test?**

```sql
WITH daily AS (
    SELECT   a.variant, DATE(e.event_time) AS day,
             COUNT(DISTINCT e.customer_id)                                         AS active,
             COUNT(DISTINCT CASE WHEN e.event_type = 'purchase' THEN e.customer_id END) AS buyers
    FROM     ab_assignments AS a
    JOIN     events AS e ON e.customer_id = a.customer_id
    GROUP BY a.variant, DATE(e.event_time)
)
SELECT   CASE WHEN day < '2024-03-11' THEN 'days 1-10'
              WHEN day < '2024-03-21' THEN 'days 11-20'
              ELSE 'days 21-31' END                      AS period,
         variant,
         ROUND(1.0 * SUM(buyers) / SUM(active), 3)       AS buyer_rate
FROM     daily
GROUP BY period, variant
ORDER BY period, variant;
```

<sub><b>Result</b></sub>

```text
+------------+---------+------------+
| period     | variant | buyer_rate |
+------------+---------+------------+
| days 1-10  | A       |      0.269 |
| days 1-10  | B       |      0.263 |
| days 11-20 | A       |      0.154 |
| days 11-20 | B       |      0.138 |
| days 21-31 | A       |      0.250 |
| days 21-31 | B       |      0.382 |
+------------+---------+------------+
6 rows in set
```

A change that people notice often gets a burst of curiosity that fades. If B's advantage shrinks period by period, the long-run effect is smaller than the average suggests. The same split-by-time view also catches a bug introduced half-way through.

| Check | Question | Done above? |
|---|---|---|
| Sample-ratio mismatch | Is the split what we designed? | yes |
| Exposure | Did assigned users actually experience the variant, after assignment? | yes |
| Unit of analysis | Are we computing variance at the randomisation unit? | yes |
| Primary metric + CI | What is the effect and how sure are we? | yes |
| Guardrails | Did anything we must not hurt get worse (refunds, latency, cancellations)? | your turn |
| Novelty / time | Is the effect stable over the test period? | yes |
| Power | Was the test big enough to detect the effect we cared about? | below |

> [!IMPORTANT]
> With 10 customers per arm the confidence interval spans tens of percentage points, so this experiment **cannot** detect any realistic effect — the right report says "inconclusive, underpowered". Detecting a 2-point lift on a 10% base rate needs roughly 3,800 users per arm (80% power, α = 0.05). Run the power calculation *before* launching, not after.

**Sample size — the standard VALUES syntax**

```sql
-- Users per arm for a two-proportion test:  n ≈ (z_a + z_b)² · (p1(1−p1) + p2(1−p2)) / (p1 − p2)²
SELECT p1, p2,
       ROUND((1.96 + 0.84) * (1.96 + 0.84) * (p1*(1-p1) + p2*(1-p2))
             / ((p1 - p2) * (p1 - p2))) AS users_per_arm
FROM  (VALUES (0.10, 0.12), (0.10, 0.11), (0.30, 0.33), (0.50, 0.52)) AS t(p1, p2);
```

<sub><b>Result</b></sub>

```text
ERROR 1064: You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near '(0.10, 0.12), (0.10, 0.11), (0.30, 0.33), (0.50, 0.52)) AS t(p1, p2)' at line 5
```

**Sample size — MySQL wants the word ROW**

```sql
SELECT p1, p2,
       ROUND((1.96 + 0.84) * (1.96 + 0.84) * (p1*(1-p1) + p2*(1-p2))
             / ((p1 - p2) * (p1 - p2))) AS users_per_arm
FROM  (VALUES ROW(0.10, 0.12), ROW(0.10, 0.11), ROW(0.30, 0.33), ROW(0.50, 0.52)) AS t(p1, p2);
```

<sub><b>Result</b></sub>

```text
+------+------+---------------+
| p1   | p2   | users_per_arm |
+------+------+---------------+
| 0.10 | 0.12 |          3834 |
| 0.10 | 0.11 |         14731 |
| 0.30 | 0.33 |          3755 |
| 0.50 | 0.52 |          9792 |
+------+------+---------------+
4 rows in set
```

Standard SQL (and PostgreSQL) write an inline table as `VALUES (...), (...)`; MySQL insists on `VALUES ROW(...), ROW(...)`. Both then let you name the columns with `AS t(p1, p2)`. The result itself is the most useful single fact in experiment design: halving the effect you want to detect roughly **quadruples** the sample you need.

#### ✗ Analysing sessions when users were randomised

**Wrong**

```sql
conversion = purchase_sessions
           / sessions
-- SE from session count
```

**Right**

```sql
conversion = AVG(purchased_flag)
-- one row per user
```

Sessions from one user are correlated; treating them as independent understates the variance and produces false positives.

#### ✗ Dropping zeros from a per-user mean

**Wrong**

```sql
AVG(revenue) FROM orders
JOIN assignments ...
```

**Right**

```sql
AVG(COALESCE(revenue, 0))
FROM assignments
LEFT JOIN orders ...
```

An inner join keeps only buyers, so you measure revenue per buyer. Every assigned user must contribute a row, zero or not.

#### ✗ Counting activity from before assignment

**Wrong**

```sql
JOIN events e
  ON e.customer_id = a.customer_id
```

**Right**

```sql
JOIN events e
  ON e.customer_id = a.customer_id
 AND e.event_time >= a.assigned_at
```

Pre-assignment behaviour cannot have been caused by the variant; including it dilutes the effect (or, if one arm was more active beforehand, invents one).

#### ✗ Peeking every day and stopping at p &lt; 0.05

**Wrong**

```sql
-- check daily, stop when significant
```

**Right**

```sql
-- fix the sample size up front;
-- or use a sequential test
```

Repeated looks inflate the false-positive rate far above 5%. Decide the duration first.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `MEDIUM` Your test was designed 50/50 and has 50,600 users in A and 49,400 in B. Is that a problem?

**Q2.** `EASY` Why must the A/B readout use `LEFT JOIN` from assignments to outcomes?

**Q3.** `CODE` Write a query giving, per variant, the share of customers who reached **checkout** in March after assignment.

**Q4.** `TRICKY` The 95% CI for the lift is [−0.4, +3.1] points. What do you tell the product manager?

### Interview Corner: What interviewers ask

**Q: How do you analyse an A/B test with SQL?**

**A:** Sanity checks first (SRM, exposure, pre-period balance). Then one row per randomised unit with its outcome, aggregate per arm to mean and variance, compute the difference, its standard error, a confidence interval and z/p. Check guardrails and stability over time before recommending a decision.

**Q: What is sample-ratio mismatch?**

**A:** When the observed split between arms differs from the designed split by more than chance allows (chi-square test). It signals a bug in assignment or logging and invalidates the experiment until explained.

**Q: Why is the unit of analysis important?**

**A:** Variance must be computed over independent units — the randomisation unit. Using a finer unit (sessions, page views) ignores within-user correlation and underestimates the standard error.

**Q: What is CUPED?**

**A:** A variance-reduction technique: adjust each user's outcome by their pre-experiment value of the same metric (`y − θ·(x − mean(x))`, θ = cov(x, y)/var(x)). It removes predictable variance, tightening confidence intervals — often equivalent to running the test 30–50% longer. Every piece of it is a SQL aggregate.

### Cheat Sheet: Revise this in 60 seconds

- **First** — SRM chi-square, exposure, assignment timing
- **Unit** — analyse at the randomisation unit — one row per user
- **Zeros** — `LEFT JOIN` + `COALESCE(..., 0)` so non-converters count
- **After assignment** — `AND event_time >= assigned_at`
- **Proportion SE** — `SQRT(p*(1-p)/n)`
- **Difference SE** — `SQRT(se_a² + se_b²)`; z = diff / SE
- **95% CI** — diff ± 1.96 × SE — report it
- **Sample size** — ≈ 7.84 · (p1q1 + p2q2) / (p1 − p2)² per arm
- **Don't** — peek and stop; analyse sessions; drop zeros

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

Compute the SRM chi-square: expected 50,000 each, so (600² / 50,000) × 2 = 14.4, far above 3.84 (p ≈ 0.0001). Yes — something is losing B users. Investigate the assignment and logging before reading any outcome.

</details>

<details><summary><b>Q2</b> answer</summary>

So that every randomised user appears exactly once, including those with no outcome events. Their outcome is 0, and leaving them out changes both the metric and its variance.

</details>

<details><summary><b>Q3</b> answer</summary>

```sql
WITH per_customer AS (
    SELECT a.customer_id, a.variant,
           MAX(CASE WHEN e.event_type = 'checkout' THEN 1.0 ELSE 0.0 END) AS reached
    FROM   ab_assignments a
    LEFT JOIN events e ON e.customer_id = a.customer_id
                      AND e.event_time >= a.assigned_at
    GROUP  BY a.customer_id, a.variant
)
SELECT variant, COUNT(*) AS customers,
       ROUND(AVG(reached), 3) AS checkout_rate
FROM   per_customer GROUP BY variant;
```

<sub><b>Result</b></sub>

```text
+---------+-----------+---------------+
| variant | customers | checkout_rate |
+---------+-----------+---------------+
| A       |        10 |         0.900 |
| B       |        10 |         0.900 |
+---------+-----------+---------------+
2 rows in set
```

</details>

<details><summary><b>Q4</b> answer</summary>

That the best estimate is positive but the data are consistent with anything from a small loss to a 3-point gain, so we cannot claim an improvement at this sample size. If a lift of 1 point would matter, the test is underpowered — extend it or accept the risk explicitly.

</details>

---

[← 31 Analytics Patterns: Cohorts, Retention and RFM](31-analytics-patterns-cohorts-retention-and-rfm.md) · [Contents](../README.md) · [33 SQL for Data Science and Applied Science Interviews →](33-sql-for-data-science-and-applied-science-interviews.md)
