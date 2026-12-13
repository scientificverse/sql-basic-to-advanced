# 23 Frames, Running Totals and Moving Averages

<sub>Level 5 · Window Functions · [Contents](../README.md)</sub>

The frame is the third part of `OVER`, the part everyone skips — and then wonders why their 7-day average is wrong. This chapter makes it explicit.

**In this chapter you will learn**

- `ROWS` versus `RANGE`, and why the default surprises people
- Running totals, running counts and cumulative percentages
- Moving averages over a sliding window
- Centred windows, and comparing a row with the whole partition

## 1. What a frame is

| Written | Covers | Classic use |
|---|---|---|
| `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` | the start up to here | running total |
| `ROWS BETWEEN 6 PRECEDING AND CURRENT ROW` | this row and the 6 before | 7-day moving average |
| `ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING` | three rows, centred | smoothing |
| `ROWS BETWEEN CURRENT ROW AND UNBOUNDED FOLLOWING` | here to the end | remaining total |
| `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` | everything | share of total |

> [!IMPORTANT]
> **`ROWS` counts rows. `RANGE` counts values.** `RANGE` includes every row whose ordering value *ties* with the current row — its peers. With `ORDER BY month` and two rows for the same month, `RANGE` lumps them together and `ROWS` does not. The default when you write `ORDER BY` is `RANGE`, which is why some running totals jump.

**Here they agree — because each date appears once**

```sql
WITH daily AS (
    SELECT order_date, COUNT(*) AS orders
    FROM   orders
    WHERE  order_date >= '2024-01-01' AND order_date < '2024-02-01'
    GROUP  BY order_date
)
SELECT order_date, orders,
       SUM(orders) OVER (ORDER BY order_date)                                    AS default_range,
       SUM(orders) OVER (ORDER BY order_date
                         ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)       AS explicit_rows
FROM   daily
ORDER  BY order_date;
```

<sub><b>Result</b></sub>

```text
+------------+--------+---------------+---------------+
| order_date | orders | default_range | explicit_rows |
+------------+--------+---------------+---------------+
| 2024-01-04 |      1 |             1 |             1 |
| 2024-01-06 |      1 |             2 |             2 |
| 2024-01-08 |      1 |             3 |             3 |
| 2024-01-11 |      1 |             4 |             4 |
| 2024-01-12 |      1 |             5 |             5 |
| 2024-01-19 |      1 |             6 |             6 |
| 2024-01-22 |      1 |             7 |             7 |
| 2024-01-23 |      1 |             8 |             8 |
| 2024-01-24 |      1 |             9 |             9 |
| 2024-01-25 |      1 |            10 |            10 |
+------------+--------+---------------+---------------+
10 rows in set
```

> [!NOTE]
> They differ the moment the ordering column has duplicates. Make a habit of writing `ROWS` explicitly: it is almost always what you meant, it is faster, and it is unambiguous to the next reader.

## 2. Running totals

**Running total, running count, and cumulative share**

```sql
WITH daily AS (
    SELECT   o.order_date,
             ROUND(SUM(i.quantity * i.unit_price * (1 - i.discount)), 2) AS revenue
    FROM     orders AS o
    JOIN     order_items AS i ON i.order_id = o.order_id
    WHERE    o.status = 'completed'
      AND    o.order_date >= '2024-01-01' AND o.order_date < '2024-03-01'
    GROUP BY o.order_date
)
SELECT order_date,
       revenue,
       ROUND(SUM(revenue) OVER (ORDER BY order_date
                                ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW), 2)
         AS running_total,
       COUNT(*) OVER (ORDER BY order_date
                      ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)
         AS days_so_far,
       ROUND(100.0 * SUM(revenue) OVER (ORDER BY order_date
                                        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)
             / SUM(revenue) OVER (), 1) AS pct_of_period
FROM   daily
ORDER  BY order_date
LIMIT  10;
```

<sub><b>Result</b></sub>

```text
+------------+----------+---------------+-------------+---------------+
| order_date | revenue  | running_total | days_so_far | pct_of_period |
+------------+----------+---------------+-------------+---------------+
| 2024-01-04 | 15998.00 |      15998.00 |           1 |          16.9 |
| 2024-01-08 | 10100.35 |      26098.35 |           2 |          27.6 |
| 2024-01-12 |  5256.60 |      31354.95 |           3 |          33.1 |
| 2024-01-24 |  1137.15 |      32492.10 |           4 |          34.3 |
| 2024-01-25 |  1299.00 |      33791.10 |           5 |          35.7 |
| 2024-02-06 |  2375.00 |      36166.10 |           6 |          38.2 |
| 2024-02-07 | 16145.20 |      52311.30 |           7 |          55.3 |
| 2024-02-13 | 21847.00 |      74158.30 |           8 |          78.4 |
| 2024-02-19 |  1199.00 |      75357.30 |           9 |          79.7 |
| 2024-02-25 |  2148.00 |      77505.30 |          10 |          81.9 |
+------------+----------+---------------+-------------+---------------+
10 rows in set
```

<p align="center"><img src="../images/23-frames-running-totals-and-moving-aver-1.png" alt="At row 4 the frame covers rows 1–4. Each row's running total includes itself." width="723"></p>

<sub>At row 4 the frame covers rows 1–4. Each row's running total includes itself.</sub>

Notice `SUM(revenue) OVER ()` in the denominator — no `ORDER BY`, so the frame is the whole partition and it gives the grand total. Two different windows in one `SELECT` is completely normal.

## 3. Moving averages

**A 7-day moving average**

```sql
WITH daily AS (
    SELECT   DATE(event_time) AS day, COUNT(*) AS events
    FROM     events
    GROUP BY DATE(event_time)
)
SELECT day,
       events,
       ROUND(AVG(events) OVER (ORDER BY day
                               ROWS BETWEEN 6 PRECEDING AND CURRENT ROW), 1) AS ma_7day,
       COUNT(*) OVER (ORDER BY day
                      ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)              AS days_in_window
FROM   daily
ORDER  BY day
LIMIT  12;
```

<sub><b>Result</b></sub>

```text
+------------+--------+---------+----------------+
| day        | events | ma_7day | days_in_window |
+------------+--------+---------+----------------+
| 2024-03-01 |      9 |     9.0 |              1 |
| 2024-03-02 |     14 |    11.5 |              2 |
| 2024-03-03 |     11 |    11.3 |              3 |
| 2024-03-04 |     29 |    15.8 |              4 |
| 2024-03-05 |     16 |    15.8 |              5 |
| 2024-03-06 |     14 |    15.5 |              6 |
| 2024-03-07 |     21 |    16.3 |              7 |
| 2024-03-08 |     29 |    19.1 |              7 |
| 2024-03-09 |     17 |    19.6 |              7 |
| 2024-03-10 |     10 |    19.4 |              7 |
| 2024-03-11 |     22 |    18.4 |              7 |
| 2024-03-12 |     12 |    17.9 |              7 |
+------------+--------+---------+----------------+
12 rows in set
```

> [!WARNING]
> Look at `days_in_window`: the first six rows average over fewer than 7 days, so those values are not comparable with the rest. Either hide them (`WHERE days_in_window = 7` in an outer query) or make the partial window visible. Silently plotting them is how a dashboard shows a fake dip at the start of every chart.

### A moving average over calendar days, not rows

`ROWS BETWEEN 6 PRECEDING` counts **rows**. If a day has no events there is no row, and the "7-day" window quietly stretches over more than seven calendar days. MySQL can measure the frame in **time** instead: with a date in `ORDER BY`, `RANGE BETWEEN INTERVAL 6 DAY PRECEDING AND CURRENT ROW` means *every row from the last seven calendar days*, however many rows that is.

**RANGE with an INTERVAL: a true 7-calendar-day window**

```sql
WITH daily AS (
    SELECT DATE(event_time) AS day, COUNT(*) AS events
    FROM   events GROUP BY DATE(event_time)
)
SELECT day, events,
       ROUND(AVG(events) OVER (ORDER BY day
             RANGE BETWEEN INTERVAL 6 DAY PRECEDING AND CURRENT ROW), 1) AS ma_7_calendar_days,
       COUNT(*) OVER (ORDER BY day
             RANGE BETWEEN INTERVAL 6 DAY PRECEDING AND CURRENT ROW)     AS days_with_data
FROM   daily
ORDER  BY day
LIMIT  8;
```

<sub><b>Result</b></sub>

```text
+------------+--------+--------------------+----------------+
| day        | events | ma_7_calendar_days | days_with_data |
+------------+--------+--------------------+----------------+
| 2024-03-01 |      9 |                9.0 |              1 |
| 2024-03-02 |     14 |               11.5 |              2 |
| 2024-03-03 |     11 |               11.3 |              3 |
| 2024-03-04 |     29 |               15.8 |              4 |
| 2024-03-05 |     16 |               15.8 |              5 |
| 2024-03-06 |     14 |               15.5 |              6 |
| 2024-03-07 |     21 |               16.3 |              7 |
| 2024-03-08 |     29 |               19.1 |              7 |
+------------+--------+--------------------+----------------+
8 rows in set
```

> [!NOTE]
> PostgreSQL supports the same `RANGE ... INTERVAL` frames; SQLite and many warehouses do not, and there the fix is a date spine (chapter 18) joined in first. Note that `AVG` still averages only the days that **have** rows — if a missing day should count as zero, you still need the spine.

<p align="center"><img src="../images/23-frames-running-totals-and-moving-aver-2.png" alt="ROWS BETWEEN 6 PRECEDING AND CURRENT ROW at day 7 covers days 1–7. At day 8 it will cover days 2–8 — the window slides." width="723"></p>

<sub>`ROWS BETWEEN 6 PRECEDING AND CURRENT ROW` at day 7 covers days 1–7. At day 8 it will cover days 2–8 — the window slides.</sub>

### Centred and forward-looking windows

**A centred window, and a "from here to the end" window**

```sql
WITH daily AS (
    SELECT DATE(event_time) AS day, COUNT(*) AS events
    FROM   events GROUP BY DATE(event_time)
)
SELECT day, events,
       ROUND(AVG(events) OVER (ORDER BY day ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING), 1)
         AS smoothed_3,
       SUM(events) OVER (ORDER BY day ROWS BETWEEN CURRENT ROW AND UNBOUNDED FOLLOWING)
         AS events_remaining
FROM   daily
ORDER  BY day
LIMIT  8;
```

<sub><b>Result</b></sub>

```text
+------------+--------+------------+------------------+
| day        | events | smoothed_3 | events_remaining |
+------------+--------+------------+------------------+
| 2024-03-01 |      9 |       11.5 |              621 |
| 2024-03-02 |     14 |       11.3 |              612 |
| 2024-03-03 |     11 |       18.0 |              598 |
| 2024-03-04 |     29 |       18.7 |              587 |
| 2024-03-05 |     16 |       19.7 |              558 |
| 2024-03-06 |     14 |       17.0 |              542 |
| 2024-03-07 |     21 |       21.3 |              528 |
| 2024-03-08 |     29 |       22.3 |              507 |
+------------+--------+------------+------------------+
8 rows in set
```

## 4. Share of total, and rank within partition, together

**Four windows, one pass, no self-joins**

```sql
WITH product_units AS (
    SELECT   p.category, p.name, SUM(i.quantity) AS units
    FROM     order_items AS i
    JOIN     products AS p ON p.product_id = i.product_id
    GROUP BY p.category, p.name
)
SELECT category, name, units,
       SUM(units) OVER (PARTITION BY category)                          AS cat_units,
       ROUND(100.0 * units / SUM(units) OVER (PARTITION BY category), 1) AS pct_cat,
       ROUND(100.0 * units / SUM(units) OVER (), 1)                      AS pct_all,
       ROW_NUMBER() OVER (PARTITION BY category ORDER BY units DESC)     AS rnk
FROM   product_units
ORDER  BY category, rnk
LIMIT  10;
```

<sub><b>Result</b></sub>

```text
+-------------+-----------------------------+-------+-----------+---------+---------+-----+
| category    | name                        | units | cat_units | pct_cat | pct_all | rnk |
+-------------+-----------------------------+-------+-----------+---------+---------+-----+
| books       | Deep Learning               |    21 |        48 |    43.8 |    10.8 |   1 |
| books       | SQL Puzzles                 |    20 |        48 |    41.7 |    10.3 |   2 |
| books       | Clean Code                  |     7 |        48 |    14.6 |     3.6 |   3 |
| electronics | Noise Cancelling Headphones |    17 |        49 |    34.7 |     8.7 |   1 |
| electronics | Mechanical Keyboard         |    17 |        49 |    34.7 |     8.7 |   2 |
| electronics | USB-C Hub                   |    15 |        49 |    30.6 |     7.7 |   3 |
| home        | Cotton Bedsheet             |    26 |        47 |    55.3 |    13.3 |   1 |
| home        | Ceramic Mug                 |    12 |        47 |    25.5 |     6.2 |   2 |
| home        | Desk Lamp                   |     9 |        47 |    19.1 |     4.6 |   3 |
| sports      | Yoga Mat                    |    18 |        31 |    58.1 |     9.2 |   1 |
+-------------+-----------------------------+-------+-----------+---------+---------+-----+
10 rows in set
```

Before window functions, that query needed three subqueries or a self-join per column. This is the practical reason they matter: the same answer, far less code, and one scan of the data instead of four.

#### ✗ Relying on the default frame

**Wrong**

```sql
SUM(x) OVER (ORDER BY d)
```

**Right**

```sql
SUM(x) OVER (ORDER BY d
  ROWS BETWEEN UNBOUNDED PRECEDING
           AND CURRENT ROW)
```

The default is `RANGE`, which includes tied rows. With duplicate dates the running total jumps to include the whole day at once.

#### ✗ A moving average with missing days

**Wrong**

```sql
AVG(x) OVER (ORDER BY day
  ROWS BETWEEN 6 PRECEDING
           AND CURRENT ROW)
```

**Right**

```sql
-- LEFT JOIN a date spine first,
-- then the same window
```

`ROWS` counts **rows**, not days. If a day has no data there is no row, so "6 preceding rows" may span three weeks. Build the spine first (chapter 18).

#### ✗ Partial windows at the start

**Wrong**

```sql
plot ma_7day from day 1
```

**Right**

```sql
WHERE days_in_window = 7
```

The first rows average over fewer days and are systematically different — a fake trend at the left edge of every chart.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `TRICKY` What is the difference between these two?

```sql
SUM(x) OVER (ORDER BY d ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)
SUM(x) OVER (ORDER BY d RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)
```

**Q2.** `CODE` Write a query giving each customer's orders in date order with a running count of their orders so far.

**Q3.** `MEDIUM` Why would a 7-day moving average over `ROWS BETWEEN 6 PRECEDING AND CURRENT ROW` be wrong for a shop that is closed on Sundays?

**Q4.** `EASY` How do you compute each row's share of its partition total?

### Interview Corner: What interviewers ask

**Q: What is a window frame?**

**A:** The subset of the partition a window function actually looks at for the current row, defined with `ROWS` or `RANGE` (PostgreSQL also has `GROUPS`) between two bounds. It is what makes running totals and moving averages possible.

**Q: ROWS versus RANGE?**

**A:** `ROWS` counts physical rows; `RANGE` works on the ordering *values* and includes all peers tied with the current row. `RANGE` is the default when you write `ORDER BY` in `OVER`, which catches people out whenever the sort key has duplicates.

**Q: How do you write a running total?**

**A:** `SUM(x) OVER (PARTITION BY g ORDER BY d ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)`. Write the frame explicitly.

**Q: How do you write a 7-day moving average correctly?**

**A:** `AVG(x) OVER (ORDER BY day ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)` — after joining to a date spine so every day is present, and excluding the first six partial windows from the chart.

### Cheat Sheet: Revise this in 60 seconds

- **Frame bounds** — `UNBOUNDED PRECEDING`, `n PRECEDING`, `CURRENT ROW`, `n FOLLOWING`, `UNBOUNDED FOLLOWING`
- **Running total** — `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`
- **7-day moving avg** — `ROWS BETWEEN 6 PRECEDING AND CURRENT ROW`
- **Whole partition** — `OVER (PARTITION BY g)` with no `ORDER BY`
- **Share of total** — `100.0 * x / SUM(x) OVER (PARTITION BY g)`
- **Default frame** — `RANGE ... CURRENT ROW` — includes peers. Prefer `ROWS`.
- **`ROWS` counts rows** — so missing days shift the window — use a spine
- **Partial windows** — check the row count; drop or label them

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

Only when `d` has duplicates. `ROWS` includes exactly the rows up to this one; `RANGE` also includes every other row with the same `d`, so all the tied rows show the same total. `RANGE` is the default — specify `ROWS` to avoid the surprise.

</details>

<details><summary><b>Q2</b> answer</summary>

```sql
SELECT customer_id, order_id, order_date,
       COUNT(*) OVER (PARTITION BY customer_id
                      ORDER BY order_date, order_id
                      ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)
         AS order_number
FROM   orders
ORDER  BY customer_id, order_date
LIMIT  8;
```

<sub><b>Result</b></sub>

```text
+-------------+----------+------------+--------------+
| customer_id | order_id | order_date | order_number |
+-------------+----------+------------+--------------+
|           1 |     1035 | 2024-04-24 |            1 |
|           2 |     1009 | 2024-01-19 |            1 |
|           2 |     1034 | 2024-04-14 |            2 |
|           2 |     1057 | 2024-06-09 |            3 |
|           3 |     1016 | 2024-02-29 |            1 |
|           3 |     1022 | 2024-03-17 |            2 |
|           3 |     1039 | 2024-04-05 |            3 |
|           4 |     1019 | 2024-02-07 |            1 |
+-------------+----------+------------+--------------+
8 rows in set
```

</details>

<details><summary><b>Q3</b> answer</summary>

There is no row for Sunday, so the 7 rows span 8 calendar days — and the window drifts further every week. Join to a date spine so every day exists, or use a `RANGE` frame with an interval where the engine supports it.

</details>

<details><summary><b>Q4</b> answer</summary>

`100.0 * x / SUM(x) OVER (PARTITION BY g)`. No `ORDER BY` in the `OVER`, so the frame is the whole partition.

</details>

---

[← 22 LAG, LEAD and Period-over-Period](22-lag-lead-and-period-over-period.md) · [Contents](../README.md) · [24 Window Patterns Interviewers Ask For →](24-window-patterns-interviewers-ask-for.md)
