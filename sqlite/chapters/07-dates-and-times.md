# 7 Dates and Times

<sub>Level 2 · Functions and Grouping · [Contents](../README.md)</sub>

Almost every analytical question has a time axis: per day, per month, last 30 days, year on year. Dates are also where silent off-by-one errors live, so this chapter is worth reading twice.

**In this chapter you will learn**

- How dates are actually stored, and the ISO format rule
- Extracting parts, truncating to a period, and date arithmetic
- Filtering a date range correctly (the half-open rule)
- Building a complete calendar so that empty days still appear

## 1. What a date really is

SQLite stores dates as ISO text. PostgreSQL has real `DATE` and `TIMESTAMP` types. Either way, the operations are the same three: **extract** a part, **truncate** to a period, **add or subtract** an interval.

**Dates and timestamps are ISO text**

```sql
SELECT DATE('2024-03-05')                   AS a_date,
       DATETIME('2024-03-05 14:30:00')      AS a_timestamp,
       DATE('2024-03-05 14:30:00')          AS just_the_date,
       TIME('2024-03-05 14:30:00')          AS just_the_time;
```

<sub><b>Result</b></sub>

```text
┌────────────┬─────────────────────┬───────────────┬───────────────┐
│ a_date     │ a_timestamp         │ just_the_date │ just_the_time │
├────────────┼─────────────────────┼───────────────┼───────────────┤
│ 2024-03-05 │ 2024-03-05 14:30:00 │ 2024-03-05    │ 14:30:00      │
└────────────┴─────────────────────┴───────────────┴───────────────┘
(1 row)
```

**Extracting the parts with strftime (weekday: 0 = Sunday)**

```sql
SELECT strftime('%Y', '2024-03-05')         AS year,
       strftime('%m', '2024-03-05')         AS month,
       strftime('%d', '2024-03-05')         AS day,
       strftime('%Y-%m', '2024-03-05')      AS year_month,
       strftime('%W', '2024-03-05')         AS week,
       strftime('%w', '2024-03-05')         AS weekday,
       strftime('%j', '2024-03-05')         AS day_of_year;
```

<sub><b>Result</b></sub>

```text
┌──────┬───────┬─────┬────────────┬──────┬─────────┬─────────────┐
│ year │ month │ day │ year_month │ week │ weekday │ day_of_year │
├──────┼───────┼─────┼────────────┼──────┼─────────┼─────────────┤
│ 2024 │    03 │  05 │ 2024-03    │   10 │       2 │         065 │
└──────┴───────┴─────┴────────────┴──────┴─────────┴─────────────┘
(1 row)
```

`DATE('now')` gives today's date. It is not printed here on purpose: a query that depends on *today* gives a different answer every day, which is exactly why the reports later in this chapter measure from the latest date in the data instead.

| Task | SQLite | PostgreSQL | MySQL |
|---|---|---|---|
| Today | `DATE('now')` | `CURRENT_DATE` | `CURDATE()` |
| Year of x | `strftime('%Y', x)` | `EXTRACT(YEAR FROM x)` | `YEAR(x)` |
| Month bucket | `strftime('%Y-%m', x)` | `DATE_TRUNC('month', x)` | `DATE_FORMAT(x,'%Y-%m')` |
| Add 7 days | `DATE(x, '+7 days')` | `x + INTERVAL '7 days'` | `DATE_ADD(x, INTERVAL 7 DAY)` |
| Days between | `JULIANDAY(a) - JULIANDAY(b)` | `a - b` | `DATEDIFF(a, b)` |

> [!WARNING]
> `strftime` returns **text**, always. `strftime('%m', d)` gives `'03'`, not `3`, so `strftime('%m', d) = 3` is false. Compare with `'03'`, or wrap in `CAST(... AS INTEGER)`.

```sql
SELECT strftime('%m', '2024-03-05')                    AS as_text,
       strftime('%m', '2024-03-05') = '3'              AS compared_to_3,
       strftime('%m', '2024-03-05') = '03'             AS compared_to_03,
       CAST(strftime('%m', '2024-03-05') AS INTEGER)=3 AS cast_first;
```

<sub><b>Result</b></sub>

```text
┌─────────┬───────────────┬────────────────┬────────────┐
│ as_text │ compared_to_3 │ compared_to_03 │ cast_first │
├─────────┼───────────────┼────────────────┼────────────┤
│      03 │             0 │              1 │          1 │
└─────────┴───────────────┴────────────────┴────────────┘
(1 row)
```

## 2. Truncating: the heart of every time series

"Revenue per month" means: take each order's date, **truncate** it to its month, and group on that. Truncation is what turns 60 different dates into 6 buckets.

**Orders per month**

```sql
SELECT   strftime('%Y-%m', order_date) AS month,
         COUNT(*)                      AS orders
FROM     orders
GROUP BY strftime('%Y-%m', order_date)
ORDER BY month;
```

<sub><b>Result</b></sub>

```text
┌─────────┬────────┐
│ month   │ orders │
├─────────┼────────┤
│ 2024-01 │     10 │
│ 2024-02 │     10 │
│ 2024-03 │     10 │
│ 2024-04 │     10 │
│ 2024-05 │     10 │
│ 2024-06 │     10 │
└─────────┴────────┘
(6 rows)
```

<p align="center"><img src="../images/07-dates-and-times-1.png" alt="Three different January dates become one January key. Everything with the same key lands in the same group — that is all" width="723"></p>

<sub>Three different January dates become one January key. Everything with the same key lands in the same group — that is all `GROUP BY` ever does.</sub>

**Per week — same idea, different truncation**

```sql
SELECT   strftime('%Y-W%W', order_date) AS week,
         COUNT(*)                       AS orders,
         MIN(order_date)                AS week_starts
FROM     orders
WHERE    order_date >= '2024-01-01' AND order_date < '2024-02-15'
GROUP BY strftime('%Y-W%W', order_date)
ORDER BY week;
```

<sub><b>Result</b></sub>

```text
┌──────────┬────────┬─────────────┐
│ week     │ orders │ week_starts │
├──────────┼────────┼─────────────┤
│ 2024-W01 │      2 │ 2024-01-04  │
│ 2024-W02 │      3 │ 2024-01-08  │
│ 2024-W03 │      1 │ 2024-01-19  │
│ 2024-W04 │      4 │ 2024-01-22  │
│ 2024-W06 │      3 │ 2024-02-06  │
│ 2024-W07 │      1 │ 2024-02-13  │
└──────────┴────────┴─────────────┘
(6 rows)
```

> [!TIP]
> Always put the *year* in the bucket key. Grouping by `strftime('%m', d)` alone merges March 2023 with March 2024 — a mistake that looks like a seasonal insight until someone checks.

## 3. Date arithmetic and filtering

**SQLite date modifiers chain left to right**

```sql
SELECT order_date,
       DATE(order_date, '+7 days')    AS a_week_later,
       DATE(order_date, '-1 month')   AS a_month_earlier,
       DATE(order_date, 'start of month') AS first_of_month,
       DATE(order_date, 'start of month', '+1 month', '-1 day') AS last_of_month,
       JULIANDAY('2024-07-01') - JULIANDAY(order_date) AS days_until_july
FROM   orders
ORDER  BY order_date
LIMIT  4;
```

<sub><b>Result</b></sub>

```text
┌────────────┬──────────────┬──────────────┬───────────────┬───────────────┬───────────────┐
│ order_date │ a_week_later │ a_month_earlier │ first_of_month │ last_of_month │ days_until_july │
├────────────┼──────────────┼──────────────┼───────────────┼───────────────┼───────────────┤
│ 2024-01-04 │ 2024-01-11   │ 2023-12-04   │ 2024-01-01    │ 2024-01-31    │           179 │
│ 2024-01-06 │ 2024-01-13   │ 2023-12-06   │ 2024-01-01    │ 2024-01-31    │           177 │
│ 2024-01-08 │ 2024-01-15   │ 2023-12-08   │ 2024-01-01    │ 2024-01-31    │           175 │
│ 2024-01-11 │ 2024-01-18   │ 2023-12-11   │ 2024-01-01    │ 2024-01-31    │           172 │
└────────────┴──────────────┴──────────────┴───────────────┴───────────────┴───────────────┘
(4 rows)
```

> [!IMPORTANT]
> **The half-open rule.** A date filter should be `>= start AND < next_start`. It is right for dates and for timestamps, it needs no `23:59:59`, it survives a column changing type, and it stays index-friendly. Write it that way every single time.

```sql
SELECT COUNT(*) AS march_events_halfopen
FROM   events
WHERE  event_time >= '2024-03-01'
  AND  event_time <  '2024-04-01';
```

<sub><b>Result</b></sub>

```text
┌───────────────────────┐
│ march_events_halfopen │
├───────────────────────┤
│                   621 │
└───────────────────────┘
(1 row)
```

**The same question with BETWEEN — and it loses a day**

```sql
SELECT COUNT(*) AS march_events_between_bug
FROM   events
WHERE  event_time BETWEEN '2024-03-01' AND '2024-03-31';
```

<sub><b>Result</b></sub>

```text
┌──────────────────────────┐
│ march_events_between_bug │
├──────────────────────────┤
│                      580 │
└──────────────────────────┘
(1 row)
```

`events.event_time` has a time part, so `BETWEEN ... AND '2024-03-31'` stops at midnight and throws away everything that happened *during* the 31st. The two counts differ, and nothing warns you.

### Relative ranges

**"Last 90 days" measured from the latest data, not from today**

```sql
SELECT COUNT(*) AS orders_in_last_90_days_of_data
FROM   orders
WHERE  order_date >= DATE((SELECT MAX(order_date) FROM orders), '-90 days');
```

<sub><b>Result</b></sub>

```text
┌────────────────────────────────┐
│ orders_in_last_90_days_of_data │
├────────────────────────────────┤
│                             31 │
└────────────────────────────────┘
(1 row)
```

> [!NOTE]
> In a book or a test, `DATE('now')` makes results change every day. Measuring from `MAX(order_date)` keeps a report reproducible — and in real dashboards it is often what you want anyway, because data arrives late.

## 4. The missing-days problem

Group by day and you get one row per day **that has data**. Days with no orders simply do not appear — so a chart drawn from that result silently joins Friday to Monday and the line looks healthy when the business was closed.

**Only the days that exist**

```sql
SELECT   order_date, COUNT(*) AS orders
FROM     orders
WHERE    order_date >= '2024-01-01' AND order_date < '2024-01-15'
GROUP BY order_date
ORDER BY order_date;
```

<sub><b>Result</b></sub>

```text
┌────────────┬────────┐
│ order_date │ orders │
├────────────┼────────┤
│ 2024-01-04 │      1 │
│ 2024-01-06 │      1 │
│ 2024-01-08 │      1 │
│ 2024-01-11 │      1 │
│ 2024-01-12 │      1 │
└────────────┴────────┘
(5 rows)
```

The fix is a **date spine**: generate every date in the range, then `LEFT JOIN` the data onto it. Recursive CTEs are chapter 18 and `LEFT JOIN` is chapter 12, so read this as a preview — but note the shape, because you will need it in every reporting job you ever do.

**Every day appears, including the zeros**

```sql
WITH RECURSIVE spine(d) AS (
  SELECT DATE('2024-01-01')
  UNION ALL
  SELECT DATE(d, '+1 day') FROM spine WHERE d < '2024-01-14'
)
SELECT   spine.d                      AS day,
         COUNT(o.order_id)            AS orders
FROM     spine
LEFT JOIN orders o ON o.order_date = spine.d
GROUP BY spine.d
ORDER BY spine.d;
```

<sub><b>Result</b></sub>

```text
┌────────────┬────────┐
│ day        │ orders │
├────────────┼────────┤
│ 2024-01-01 │      0 │
│ 2024-01-02 │      0 │
│ 2024-01-03 │      0 │
│ 2024-01-04 │      1 │
│ 2024-01-05 │      0 │
│ 2024-01-06 │      1 │
│ 2024-01-07 │      0 │
│ 2024-01-08 │      1 │
│ 2024-01-09 │      0 │
│ 2024-01-10 │      0 │
│ 2024-01-11 │      1 │
│ 2024-01-12 │      1 │
│ 2024-01-13 │      0 │
│ 2024-01-14 │      0 │
└────────────┴────────┘
(14 rows)
```

Compare the two results: the second has rows with `0`. Those zeros are data — they are the difference between "no sales" and "no data".

#### ✗ `BETWEEN` on a timestamp column

**Wrong**

```sql
WHERE event_time BETWEEN
  '2024-03-01' AND '2024-03-31'
```

**Right**

```sql
WHERE event_time >= '2024-03-01'
  AND event_time <  '2024-04-01'
```

Loses everything after midnight on the last day.

#### ✗ Grouping by month without the year

**Wrong**

```sql
GROUP BY strftime('%m', order_date)
```

**Right**

```sql
GROUP BY strftime('%Y-%m', order_date)
```

Merges the same month from different years into one bucket.

#### ✗ Comparing a `strftime` result to a number

**Wrong**

```sql
WHERE strftime('%m', d) = 3
```

**Right**

```sql
WHERE strftime('%m', d) = '03'
```

`strftime` returns zero-padded text. The numeric comparison is simply never true.

#### ✗ Storing dates as `'05/03/2024'`

**Wrong**

```sql
signup_date = '05/03/2024'
```

**Right**

```sql
signup_date = '2024-03-05'
```

Ambiguous (March 5th or May 3rd?), sorts wrongly as text, and no date function will parse it.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `TRICKY` What does this return?

```sql
SELECT DATE('2024-01-31', '+1 month') AS a, DATE('2024-03-31', '-1 month') AS b;
```

**Q2.** `CODE` Write a query giving the number of orders per weekday name, busiest first.

**Q3.** `MEDIUM` A dashboard shows 0 orders for last Tuesday, but the raw table has 40 rows for that day. The query is `WHERE order_date = '2024-03-05'` and the column is a timestamp. What is wrong?

**Q4.** `EASY` Why does a daily chart need a date spine?

### Interview Corner: What interviewers ask

**Q: How do you filter one month of data correctly?**

**A:** `WHERE d >= '2024-03-01' AND d < '2024-04-01'`. Half-open, so it works for dates and timestamps alike, and it leaves the column bare so an index can be used.

**Q: How do you aggregate by week or month?**

**A:** Truncate the date to the period and group on that: `DATE_TRUNC('month', d)` in PostgreSQL, `strftime('%Y-%m', d)` in SQLite, `DATE_FORMAT` in MySQL. Always include the year in the key.

**Q: What is a date spine and why use one?**

**A:** A generated table of every date in a range, `LEFT JOIN`ed to the data so that periods with no rows still appear with zero. Essential for time series, running totals and retention curves, where a missing row and a zero mean very different things.

**Q: What problems do time zones cause?**

**A:** Store timestamps in UTC and convert only for display. Otherwise 'daily' counts shift by hours between users, daylight saving creates 23- and 25-hour days, and two reports of the same metric never agree. In PostgreSQL use `TIMESTAMPTZ`; never store a local time without its zone.

### Cheat Sheet: Revise this in 60 seconds

- **Store as** — `'YYYY-MM-DD'` / `'YYYY-MM-DD HH:MM:SS'`, UTC
- **Extract** — `strftime('%Y', d)` / `EXTRACT(YEAR FROM d)`
- **Truncate** — `strftime('%Y-%m', d)` / `DATE_TRUNC('month', d)`
- **Add** — `DATE(d, '+7 days')` / `d + INTERVAL '7 days'`
- **Difference** — `JULIANDAY(a) - JULIANDAY(b)` / `a - b`
- **Filter** — `>= start AND < next_start` — never `BETWEEN` on timestamps
- **strftime returns** — **text**, zero-padded — compare to `'03'`
- **Month key** — always include the year
- **Missing days** — build a spine with a recursive CTE + LEFT JOIN

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

`2024-03-02` and `2024-03-02`(!) — SQLite adds one to the month and then normalises February 31st. Month arithmetic is genuinely ambiguous at month ends; every engine handles it differently, which is why 'last 30 days' is safer than 'last month' when precision matters.

<sub><b>Result</b></sub>

```text
┌────────────┬────────────┐
│ a          │ b          │
├────────────┼────────────┤
│ 2024-03-02 │ 2024-03-02 │
└────────────┴────────────┘
(1 row)
```

</details>

<details><summary><b>Q2</b> answer</summary>

```sql
SELECT   CASE strftime('%w', order_date)
           WHEN '0' THEN 'Sunday'   WHEN '1' THEN 'Monday'
           WHEN '2' THEN 'Tuesday'  WHEN '3' THEN 'Wednesday'
           WHEN '4' THEN 'Thursday' WHEN '5' THEN 'Friday'
           ELSE 'Saturday' END AS weekday,
         COUNT(*) AS orders
FROM     orders
GROUP BY strftime('%w', order_date)
ORDER BY orders DESC;
```

<sub><b>Result</b></sub>

```text
┌───────────┬────────┐
│ weekday   │ orders │
├───────────┼────────┤
│ Monday    │     12 │
│ Wednesday │     11 │
│ Friday    │     10 │
│ Thursday  │      9 │
│ Sunday    │      7 │
│ Tuesday   │      6 │
│ Saturday  │      5 │
└───────────┴────────┘
(7 rows)
```

</details>

<details><summary><b>Q3</b> answer</summary>

`order_date` includes a time, so `= '2024-03-05'` only matches rows at exactly midnight. Use the half-open range `>= '2024-03-05' AND < '2024-03-06'`.

</details>

<details><summary><b>Q4</b> answer</summary>

Because `GROUP BY day` only produces rows for days that have data. Missing days are invisible, so the chart interpolates over them and a zero-sales day looks like no day at all.

</details>

---

[← 6 String Functions](06-string-functions.md) · [Contents](../README.md) · [8 Numbers, Rounding and Division →](08-numbers-rounding-and-division.md)
