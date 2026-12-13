# 22 LAG, LEAD and Period-over-Period

<sub>Level 5 · Window Functions · [Contents](../README.md)</sub>

Every growth metric is the same shape: this row, compared with the one before it. `LAG` fetches the previous row's value; `LEAD` fetches the next one. Two functions, a hundred reports.

**In this chapter you will learn**

- `LAG` and `LEAD`, with offsets and defaults
- Month-over-month change and growth percentage
- Time between events, and `FIRST_VALUE` / `LAST_VALUE` / `NTH_VALUE`
- Why the frame matters for `LAST_VALUE`

## 1. Reaching into the previous row

**Month-over-month, the way every dashboard does it**

```sql
WITH monthly AS (
    SELECT   strftime('%Y-%m', o.order_date)                             AS month,
             ROUND(SUM(i.quantity * i.unit_price * (1 - i.discount)), 2) AS revenue
    FROM     orders AS o
    JOIN     order_items AS i ON i.order_id = o.order_id
    WHERE    o.status = 'completed'
    GROUP BY strftime('%Y-%m', o.order_date)
)
SELECT month,
       revenue,
       LAG(revenue)  OVER (ORDER BY month) AS prev_month,
       LEAD(revenue) OVER (ORDER BY month) AS next_month,
       ROUND(revenue - LAG(revenue) OVER (ORDER BY month), 2) AS change,
       ROUND(100.0 * (revenue - LAG(revenue) OVER (ORDER BY month))
             / LAG(revenue) OVER (ORDER BY month), 1)         AS growth_pct
FROM   monthly
ORDER  BY month;
```

<sub><b>Result</b></sub>

```text
┌─────────┬──────────┬────────────┬────────────┬──────────┬────────────┐
│ month   │ revenue  │ prev_month │ next_month │ change   │ growth_pct │
├─────────┼──────────┼────────────┼────────────┼──────────┼────────────┤
│ 2024-01 │  33791.1 │       NULL │    60809.7 │     NULL │       NULL │
│ 2024-02 │  60809.7 │    33791.1 │    47267.9 │  27018.6 │         80 │
│ 2024-03 │  47267.9 │    60809.7 │   72898.05 │ -13541.8 │      -22.3 │
│ 2024-04 │ 72898.05 │    47267.9 │   37211.65 │ 25630.15 │       54.2 │
│ 2024-05 │ 37211.65 │   72898.05 │      35051 │ -35686.4 │        -49 │
│ 2024-06 │    35051 │   37211.65 │       NULL │ -2160.65 │       -5.8 │
└─────────┴──────────┴────────────┴────────────┴──────────┴────────────┘
(6 rows)
```

<p align="center"><img src="../images/22-lag-lead-and-period-over-period-1.png" alt="LAG shifts the column down one row. The first row has no previous row, so it gets NULL — which is why the first month's " width="723"></p>

<sub>`LAG` shifts the column down one row. The first row has no previous row, so it gets NULL — which is why the first month's growth is blank, correctly.</sub>

| Code | What the database does |
|---|---|
| `LAG(revenue) OVER (ORDER BY month)` | the value of `revenue` in the row before this one, in `month` order. |
| `LEAD(revenue) OVER (ORDER BY month)` | the row after. Useful for "how long until the next event?". |
| `revenue - LAG(revenue) OVER (...)` | the absolute change. Both halves are ordinary expressions, so you can combine them freely. |
| `100.0 * (...) / LAG(...)` | the growth percentage. `100.0` to avoid integer division; the first row is NULL because its denominator is NULL. |

> [!IMPORTANT]
> `LAG` and `LEAD` **require** `ORDER BY` inside `OVER` — "previous" has no meaning without an order. They ignore the frame entirely; they address rows by position.

### Offsets and defaults

**LAG(col, offset, default)**

```sql
WITH monthly AS (
    SELECT   strftime('%Y-%m', order_date) AS month, COUNT(*) AS orders
    FROM     orders GROUP BY strftime('%Y-%m', order_date)
)
SELECT month, orders,
       LAG(orders, 1)      OVER (ORDER BY month) AS one_month_ago,
       LAG(orders, 3)      OVER (ORDER BY month) AS three_months_ago,
       LAG(orders, 1, 0)   OVER (ORDER BY month) AS prev_or_zero,
       LEAD(orders, 1, 0)  OVER (ORDER BY month) AS next_or_zero
FROM   monthly
ORDER  BY month;
```

<sub><b>Result</b></sub>

```text
┌─────────┬────────┬───────────────┬──────────────────┬──────────────┬──────────────┐
│ month   │ orders │ one_month_ago │ three_months_ago │ prev_or_zero │ next_or_zero │
├─────────┼────────┼───────────────┼──────────────────┼──────────────┼──────────────┤
│ 2024-01 │     10 │          NULL │             NULL │            0 │           10 │
│ 2024-02 │     10 │            10 │             NULL │           10 │           10 │
│ 2024-03 │     10 │            10 │             NULL │           10 │           10 │
│ 2024-04 │     10 │            10 │               10 │           10 │           10 │
│ 2024-05 │     10 │            10 │               10 │           10 │           10 │
│ 2024-06 │     10 │            10 │               10 │           10 │            0 │
└─────────┴────────┴───────────────┴──────────────────┴──────────────┴──────────────┘
(6 rows)
```

> [!TIP]
> The third argument replaces the NULL at the edges. With `LAG(revenue, 1, 0)` the first month's *change* becomes its entire revenue, as if the business grew from nothing — and its growth percentage becomes a division by zero. That may be exactly what you want, or it may be a lie. Decide deliberately; do not reach for a default just to remove the NULLs.

## 2. Time between events

Partition by the thing, order by time, and `LAG` gives you the gap. This is the engine behind sessionisation, repeat-purchase analysis and SLA monitoring.

**Days between a customer's consecutive orders**

```sql
WITH customer_orders AS (
    SELECT customer_id, order_id, order_date,
           LAG(order_date) OVER (PARTITION BY customer_id ORDER BY order_date, order_id)
             AS prev_order_date
    FROM   orders
)
SELECT customer_id, order_id, order_date, prev_order_date,
       CAST(JULIANDAY(order_date) - JULIANDAY(prev_order_date) AS INTEGER) AS days_since_last
FROM   customer_orders
WHERE  prev_order_date IS NOT NULL
ORDER  BY customer_id, order_date
LIMIT  8;
```

<sub><b>Result</b></sub>

```text
┌─────────────┬──────────┬────────────┬─────────────────┬─────────────────┐
│ customer_id │ order_id │ order_date │ prev_order_date │ days_since_last │
├─────────────┼──────────┼────────────┼─────────────────┼─────────────────┤
│           2 │     1034 │ 2024-04-14 │ 2024-01-19      │              86 │
│           2 │     1057 │ 2024-06-09 │ 2024-04-14      │              56 │
│           3 │     1022 │ 2024-03-17 │ 2024-02-29      │              17 │
│           3 │     1039 │ 2024-04-05 │ 2024-03-17      │              19 │
│           4 │     1028 │ 2024-03-14 │ 2024-02-07      │              36 │
│           4 │     1055 │ 2024-06-28 │ 2024-03-14      │             106 │
│           5 │     1003 │ 2024-01-25 │ 2024-01-11      │              14 │
│           5 │     1018 │ 2024-02-07 │ 2024-01-25      │              13 │
└─────────────┴──────────┴────────────┴─────────────────┴─────────────────┘
(8 rows)
```

**And the summary statistic that comes from it**

```sql
WITH gaps AS (
    SELECT customer_id,
           JULIANDAY(order_date)
             - JULIANDAY(LAG(order_date) OVER (PARTITION BY customer_id
                                               ORDER BY order_date, order_id)) AS gap_days
    FROM   orders
)
SELECT   COUNT(*)                   AS repeat_intervals,
         ROUND(AVG(gap_days), 1)    AS avg_days_between_orders,
         MIN(gap_days)              AS shortest,
         MAX(gap_days)              AS longest
FROM     gaps
WHERE    gap_days IS NOT NULL;
```

<sub><b>Result</b></sub>

```text
┌──────────────────┬─────────────────────────┬──────────┬─────────┐
│ repeat_intervals │ avg_days_between_orders │ shortest │ longest │
├──────────────────┼─────────────────────────┼──────────┼─────────┤
│               44 │                    34.9 │        0 │     127 │
└──────────────────┴─────────────────────────┴──────────┴─────────┘
(1 row)
```

## 3. FIRST_VALUE, LAST_VALUE and the frame trap

**The single most confusing thing about window functions**

```sql
SELECT name, category, price,
       FIRST_VALUE(price) OVER (PARTITION BY category ORDER BY price DESC) AS first_val,
       LAST_VALUE(price)  OVER (PARTITION BY category ORDER BY price DESC) AS last_default,
       LAST_VALUE(price)  OVER (PARTITION BY category ORDER BY price DESC
                                ROWS BETWEEN UNBOUNDED PRECEDING
                                         AND UNBOUNDED FOLLOWING)          AS last_full
FROM   products
ORDER  BY category, price DESC
LIMIT  8;
```

<sub><b>Result</b></sub>

```text
┌─────────────────────────────┬─────────────┬───────┬───────────┬──────────────┬───────────┐
│ name                        │ category    │ price │ first_val │ last_default │ last_full │
├─────────────────────────────┼─────────────┼───────┼───────────┼──────────────┼───────────┤
│ Deep Learning               │ books       │  1250 │      1250 │         1250 │       399 │
│ Clean Code                  │ books       │   450 │      1250 │          450 │       399 │
│ SQL Puzzles                 │ books       │   399 │      1250 │          399 │       399 │
│ Noise Cancelling Headphones │ electronics │  7999 │      7999 │         7999 │      1899 │
│ Mechanical Keyboard         │ electronics │  4599 │      7999 │         4599 │      1899 │
│ USB-C Hub                   │ electronics │  1899 │      7999 │         1899 │      1899 │
│ Cotton Bedsheet             │ home        │  1799 │      1799 │         1799 │       349 │
│ Desk Lamp                   │ home        │  1299 │      1799 │         1299 │       349 │
└─────────────────────────────┴─────────────┴───────┴───────────┴──────────────┴───────────┘
(8 rows)
```

Compare `last_default` with `price`: they are identical on every row. `first_val` is the dearest product of the category, as expected; `last_full` is the cheapest, which is what people meant `LAST_VALUE` to give them.

> [!WARNING]
> `LAST_VALUE` with the default frame returns **the current row**, every time. The default frame stops at the current row, so the "last" row in it is this one. To mean the last row of the whole partition you must write the frame out: `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`.

<p align="center"><img src="../images/22-lag-lead-and-period-over-period-2.png" alt="At row 2 the default frame is rows 1–2, so LAST_VALUE is row 2 — the current row. FIRST_VALUE is unaffected, because the" width="723"></p>

<sub>At row 2 the default frame is rows 1–2, so `LAST_VALUE` is row 2 — the current row. `FIRST_VALUE` is unaffected, because the frame always starts at the partition's first row.</sub>

> [!TIP]
> Avoid the trap entirely: use `FIRST_VALUE(x) OVER (... ORDER BY y DESC)` instead of `LAST_VALUE(x) OVER (... ORDER BY y)`. Reversing the sort is clearer than writing a frame, and it is what most experienced people do.

**Two FIRST_VALUEs beat one LAST_VALUE**

```sql
SELECT name, category,
       FIRST_VALUE(name) OVER (PARTITION BY category ORDER BY price DESC) AS dearest,
       FIRST_VALUE(name) OVER (PARTITION BY category ORDER BY price ASC)  AS cheapest,
       NTH_VALUE(name, 2) OVER (PARTITION BY category ORDER BY price DESC
                                ROWS BETWEEN UNBOUNDED PRECEDING
                                         AND UNBOUNDED FOLLOWING)         AS second_dearest
FROM   products
WHERE  category IN ('books', 'home', 'toys')
ORDER  BY category, price DESC;
```

<sub><b>Result</b></sub>

```text
┌─────────────────┬──────────┬─────────────────┬───────────────┬────────────────┐
│ name            │ category │ dearest         │ cheapest      │ second_dearest │
├─────────────────┼──────────┼─────────────────┼───────────────┼────────────────┤
│ Deep Learning   │ books    │ Deep Learning   │ SQL Puzzles   │ Clean Code     │
│ Clean Code      │ books    │ Deep Learning   │ SQL Puzzles   │ Clean Code     │
│ SQL Puzzles     │ books    │ Deep Learning   │ SQL Puzzles   │ Clean Code     │
│ Cotton Bedsheet │ home     │ Cotton Bedsheet │ Ceramic Mug   │ Desk Lamp      │
│ Desk Lamp       │ home     │ Cotton Bedsheet │ Ceramic Mug   │ Desk Lamp      │
│ Ceramic Mug     │ home     │ Cotton Bedsheet │ Ceramic Mug   │ Desk Lamp      │
│ Building Blocks │ toys     │ Building Blocks │ Wooden Puzzle │ Wooden Puzzle  │
│ Wooden Puzzle   │ toys     │ Building Blocks │ Wooden Puzzle │ Wooden Puzzle  │
└─────────────────┴──────────┴─────────────────┴───────────────┴────────────────┘
(8 rows)
```

#### ✗ `LAG` without `ORDER BY`

**Wrong**

```sql
LAG(revenue) OVER (PARTITION BY x)
```

**Right**

```sql
LAG(revenue) OVER (PARTITION BY x
                   ORDER BY month)
```

"Previous" is undefined without an order; engines either error or give arbitrary results.

#### ✗ Dividing by a NULL previous value

**Wrong**

```sql
(rev - LAG(rev) OVER (...))
 / LAG(rev) OVER (...)
```

**Right**

```sql
(rev - LAG(rev) OVER (...))
 / NULLIF(LAG(rev) OVER (...), 0)
```

The first row is NULL anyway, but a *zero* previous value is a division-by-zero error on strict engines.

#### ✗ `LAST_VALUE` with the default frame

**Wrong**

```sql
LAST_VALUE(x) OVER (ORDER BY d)
```

**Right**

```sql
FIRST_VALUE(x) OVER (ORDER BY d DESC)
```

The default frame ends at the current row, so `LAST_VALUE` returns the current row's value.

#### ✗ Comparing with the previous row across groups

**Wrong**

```sql
LAG(revenue) OVER (ORDER BY month)
-- on a table of (region, month)
```

**Right**

```sql
LAG(revenue) OVER (PARTITION BY region
                   ORDER BY month)
```

Without the partition, January in one region is compared with December in another.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `EASY` What does `LAG(x) OVER (ORDER BY d)` return for the first row?

**Q2.** `CODE` Write a query showing, per customer, their first and most recent order dates and the number of days between them.

**Q3.** `MEDIUM` Why might `growth_pct` be NULL for the first row but `0` for a later row?

**Q4.** `TRICKY` How would you find customers whose latest order was smaller than their previous one?

### Interview Corner: What interviewers ask

**Q: What do LAG and LEAD do?**

**A:** Return a column's value from a row at a given offset before or after the current row, within the partition and ordering you specify. They take an optional offset and an optional default for the edges, and they ignore the window frame.

**Q: How do you calculate month-over-month growth?**

**A:** Aggregate to one row per month, then `(revenue - LAG(revenue) OVER (ORDER BY month)) / LAG(revenue) OVER (ORDER BY month)`. Guard the denominator with `NULLIF(..., 0)` and remember the first period is correctly NULL. Join to a date spine first if any month might be missing.

**Q: Why does LAST_VALUE often return the current row?**

**A:** Because the default frame is `UNBOUNDED PRECEDING TO CURRENT ROW`. Specify `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`, or use `FIRST_VALUE` with the order reversed.

**Q: How do you measure time between consecutive events per user?**

**A:** `LAG(event_time) OVER (PARTITION BY user_id ORDER BY event_time)` and subtract. That gap is also the basis for sessionisation — a gap over the threshold starts a new session.

### Cheat Sheet: Revise this in 60 seconds

- **`LAG(x, n, default)`** — value n rows back; needs `ORDER BY`
- **`LEAD(x, n, default)`** — value n rows forward
- **Growth** — `(x - LAG(x)) / NULLIF(LAG(x), 0)`
- **Per group** — always `PARTITION BY` the entity
- **Time between events** — `time - LAG(time) OVER (PARTITION BY id ORDER BY time)`
- **First row** — LAG is NULL — that is correct, not a bug
- **`FIRST_VALUE`** — safe with the default frame
- **`LAST_VALUE`** — needs `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`
- **Better** — reverse the `ORDER BY` and use `FIRST_VALUE`

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

NULL — there is no previous row. Supply a third argument (`LAG(x, 1, 0)`) only if zero is genuinely the right assumption.

</details>

<details><summary><b>Q2</b> answer</summary>

```sql
SELECT   customer_id,
         MIN(order_date) AS first_order,
         MAX(order_date) AS last_order,
         CAST(JULIANDAY(MAX(order_date)) - JULIANDAY(MIN(order_date)) AS INTEGER)
           AS days_active
FROM     orders
GROUP BY customer_id
ORDER BY days_active DESC
LIMIT    6;
```

<sub><b>Result</b></sub>

```text
┌─────────────┬─────────────┬────────────┬─────────────┐
│ customer_id │ first_order │ last_order │ days_active │
├─────────────┼─────────────┼────────────┼─────────────┤
│          17 │ 2024-01-04  │ 2024-06-24 │         172 │
│           5 │ 2024-01-11  │ 2024-06-13 │         154 │
│          16 │ 2024-01-06  │ 2024-05-27 │         142 │
│           4 │ 2024-02-07  │ 2024-06-28 │         142 │
│           2 │ 2024-01-19  │ 2024-06-09 │         142 │
│          14 │ 2024-01-08  │ 2024-05-24 │         137 │
└─────────────┴─────────────┴────────────┴─────────────┘
(6 rows)
```

</details>

<details><summary><b>Q3</b> answer</summary>

NULL means there was no previous value to compare with. `0` means there was one and it was identical. Reporting them the same way hides a real distinction — the first period has no growth *defined*, which is different from no growth.

</details>

<details><summary><b>Q4</b> answer</summary>

`LAG(order_value) OVER (PARTITION BY customer_id ORDER BY order_date)` in a CTE, then keep the row where the order is the customer's latest (`ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY order_date DESC) = 1`) and `order_value < prev_value`.

</details>

---

[← 21 Ranking Rows](21-ranking-rows.md) · [Contents](../README.md) · [23 Frames, Running Totals and Moving Averages →](23-frames-running-totals-and-moving-averages.md)
