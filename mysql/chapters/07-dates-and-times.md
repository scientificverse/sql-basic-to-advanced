# 7 Dates and Times

<sub>Level 2 · Functions and Grouping · [Contents](../README.md)</sub>

Almost every analytical question has a time axis: per day, per month, last 30 days, year on year. Dates are also where silent off-by-one errors live, so this chapter is worth reading twice.

**In this chapter you will learn**

- MySQL's date types, and the ISO format rule
- Extracting parts, truncating to a period, and date arithmetic with `INTERVAL`
- Filtering a date range correctly (the half-open rule)
- Building a complete calendar so that empty days still appear

## 1. What a date really is

MySQL stores `DATE` and `DATETIME` as real date values, written and printed in ISO form. Every date question is one of three operations: **extract** a part, **truncate** to a period, or **add / subtract** an interval.

**DATE() and TIME() take a datetime apart**

```sql
SELECT DATE('2024-03-05 14:30:00')              AS just_the_date,
       TIME('2024-03-05 14:30:00')              AS just_the_time,
       CAST('2024-03-05 14:30:00' AS DATETIME)  AS a_datetime;
```

<sub><b>Result</b></sub>

```text
+---------------+---------------+---------------------+
| just_the_date | just_the_time | a_datetime          |
+---------------+---------------+---------------------+
| 2024-03-05    | 14:30:00      | 2024-03-05 14:30:00 |
+---------------+---------------+---------------------+
1 row in set
```

**Extracting the parts — these return numbers (except DAYNAME)**

```sql
SELECT YEAR('2024-03-05')        AS yr,
       MONTH('2024-03-05')       AS mon,
       DAY('2024-03-05')         AS dy,
       QUARTER('2024-03-05')     AS qtr,
       DAYNAME('2024-03-05')     AS day_name,
       DAYOFWEEK('2024-03-05')   AS dow_1_is_sun,
       WEEKDAY('2024-03-05')     AS wd_0_is_mon,
       DAYOFYEAR('2024-03-05')   AS doy;
```

<sub><b>Result</b></sub>

```text
+------+-----+----+-----+----------+--------------+-------------+-----+
| yr   | mon | dy | qtr | day_name | dow_1_is_sun | wd_0_is_mon | doy |
+------+-----+----+-----+----------+--------------+-------------+-----+
| 2024 |   3 |  5 |   1 | Tuesday  |            3 |           1 |  65 |
+------+-----+----+-----+----------+--------------+-------------+-----+
1 row in set
```

> [!WARNING]
> MySQL has **two** weekday numberings, and they disagree: `DAYOFWEEK` gives 1 for Sunday … 7 for Saturday, while `WEEKDAY` gives 0 for Monday … 6 for Sunday. Every analyst mixes them up once. When in doubt, use `DAYNAME` and read it.

`CURDATE()` gives today's date and `NOW()` the current date and time. They are not printed here on purpose: a query that depends on *today* gives a different answer every day, which is exactly why the reports later in this chapter measure from the latest date in the data instead.

| Task | MySQL | PostgreSQL | SQLite |
|---|---|---|---|
| Today | `CURDATE()` | `CURRENT_DATE` | `DATE('now')` |
| Year of x | `YEAR(x)` | `EXTRACT(YEAR FROM x)` | `strftime('%Y', x)` |
| Month bucket | `DATE_FORMAT(x,'%Y-%m')` | `DATE_TRUNC('month', x)` | `strftime('%Y-%m', x)` |
| Add 7 days | `x + INTERVAL 7 DAY` | `x + INTERVAL '7 days'` | `DATE(x, '+7 days')` |
| Days between | `DATEDIFF(a, b)` | `a - b` | `JULIANDAY(a) - JULIANDAY(b)` |
| Minutes between | `TIMESTAMPDIFF(MINUTE, a, b)` | `EXTRACT(EPOCH FROM b-a)/60` | `(JULIANDAY(b)-JULIANDAY(a))*1440` |

### `DATE_FORMAT`: dates as text

| Code | Means | Example for 2024-03-05 14:30:00 |
|---|---|---|
| `%Y` / `%m` / `%d` | year, month, day (zero-padded) | `2024`, `03`, `05` |
| `%H` / `%i` / `%s` | hour, **minute**, second | `14`, `30`, `00` |
| `%M` / `%b` | month **name** / short name | `March`, `Mar` |
| `%W` / `%a` | weekday **name** / short name | `Tuesday`, `Tue` |
| `%w` | weekday number, 0 = Sunday | `2` |
| `%x-W%v` | ISO year and week | `2024-W10` |

> [!WARNING]
> Two codes that bite people moving between databases: in MySQL `%i` is **minutes** and `%M` is the **month name**; in SQLite's `strftime` and in Python, `%M` is minutes. A timestamp formatted with `'%H:%M'` in MySQL prints `14:March`.

**DATE_FORMAT returns text; MONTH returns a number**

```sql
SELECT DATE_FORMAT('2024-03-05', '%m')        AS as_text,
       DATE_FORMAT('2024-03-05', '%m') = '03' AS text_compare,
       DATE_FORMAT('2024-03-05', '%m') = 3    AS text_vs_number,
       MONTH('2024-03-05') = 3                AS number_compare;
```

<sub><b>Result</b></sub>

```text
+---------+--------------+----------------+----------------+
| as_text | text_compare | text_vs_number | number_compare |
+---------+--------------+----------------+----------------+
| 03      |            1 |              1 |              1 |
+---------+--------------+----------------+----------------+
1 row in set
```

All three comparisons are true: when MySQL compares the text `'03'` with the number `3` it silently converts the text to a number. Convenient — but it means a typo like `DATE_FORMAT(d, '%Y-%m') = 2024` also "works" (it compares 2024 with 2024 and ignores the month). Use the numeric functions (`YEAR`, `MONTH`) when you mean numbers.

## 2. Truncating: the heart of every time series

"Revenue per month" means: take each order's date, **truncate** it to its month, and group on that. Truncation is what turns 60 different dates into 6 buckets.

**Orders per month**

```sql
SELECT   DATE_FORMAT(order_date, '%Y-%m') AS month,
         COUNT(*)                         AS orders
FROM     orders
GROUP BY month
ORDER BY month;
```

<sub><b>Result</b></sub>

```text
+---------+--------+
| month   | orders |
+---------+--------+
| 2024-01 |     10 |
| 2024-02 |     10 |
| 2024-03 |     10 |
| 2024-04 |     10 |
| 2024-05 |     10 |
| 2024-06 |     10 |
+---------+--------+
6 rows in set
```

<p align="center"><img src="../images/07-dates-and-times-1.png" alt="Three different January dates become one January key. Everything with the same key lands in the same group — that is all" width="723"></p>

<sub>Three different January dates become one January key. Everything with the same key lands in the same group — that is all `GROUP BY` ever does.</sub>

MySQL lets you `GROUP BY` the alias (`month`), which standard SQL does not; it saves repeating the expression. When you need the bucket as a real **date** (to join a calendar or to keep sorting by date), use `order_date - INTERVAL DAY(order_date) - 1 DAY` for the first of the month, and `LAST_DAY(order_date)` for the last.

**Per ISO week (weeks start on Monday)**

```sql
SELECT   DATE_FORMAT(order_date, '%x-W%v')                     AS iso_week,
         COUNT(*)                                              AS orders,
         MIN(order_date)                                       AS first_order,
         DATE_SUB(MIN(order_date), INTERVAL WEEKDAY(MIN(order_date)) DAY) AS week_monday
FROM     orders
WHERE    order_date >= '2024-01-01' AND order_date < '2024-02-15'
GROUP BY iso_week
ORDER BY iso_week;
```

<sub><b>Result</b></sub>

```text
+----------+--------+-------------+-------------+
| iso_week | orders | first_order | week_monday |
+----------+--------+-------------+-------------+
| 2024-W01 |      2 | 2024-01-04  | 2024-01-01  |
| 2024-W02 |      3 | 2024-01-08  | 2024-01-08  |
| 2024-W03 |      1 | 2024-01-19  | 2024-01-15  |
| 2024-W04 |      4 | 2024-01-22  | 2024-01-22  |
| 2024-W06 |      3 | 2024-02-06  | 2024-02-05  |
| 2024-W07 |      1 | 2024-02-13  | 2024-02-12  |
+----------+--------+-------------+-------------+
6 rows in set
```

> [!TIP]
> Always put the *year* in the bucket key. Grouping by `MONTH(d)` alone merges March 2023 with March 2024 — a mistake that looks like a seasonal insight until someone checks.

## 3. Date arithmetic and filtering

**INTERVAL arithmetic, LAST_DAY and DATEDIFF**

```sql
SELECT order_date,
       order_date + INTERVAL 7 DAY                          AS a_week_later,
       order_date - INTERVAL 1 MONTH                        AS a_month_earlier,
       order_date - INTERVAL DAY(order_date) - 1 DAY        AS first_of_month,
       LAST_DAY(order_date)                                 AS last_of_month,
       DATEDIFF('2024-07-01', order_date)                   AS days_until_july
FROM   orders
ORDER  BY order_date
LIMIT  4;
```

<sub><b>Result</b></sub>

```text
+------------+--------------+--------------+---------------+---------------+---------------+
| order_date | a_week_later | a_month_earlier | first_of_month | last_of_month | days_until_july |
+------------+--------------+--------------+---------------+---------------+---------------+
| 2024-01-04 | 2024-01-11   | 2023-12-04   | 2024-01-01    | 2024-01-31    |           179 |
| 2024-01-06 | 2024-01-13   | 2023-12-06   | 2024-01-01    | 2024-01-31    |           177 |
| 2024-01-08 | 2024-01-15   | 2023-12-08   | 2024-01-01    | 2024-01-31    |           175 |
| 2024-01-11 | 2024-01-18   | 2023-12-11   | 2024-01-01    | 2024-01-31    |           172 |
+------------+--------------+--------------+---------------+---------------+---------------+
4 rows in set
```

**Month arithmetic clamps to the end of the month — and drifts**

```sql
SELECT DATE_ADD('2024-01-31', INTERVAL 1 MONTH)                          AS jan31_plus_1m,
       DATE_ADD(DATE_ADD('2024-01-31', INTERVAL 1 MONTH), INTERVAL 1 MONTH) AS plus_1m_twice,
       DATE_ADD('2024-01-31', INTERVAL 2 MONTH)                          AS plus_2m_once;
```

<sub><b>Result</b></sub>

```text
+---------------+---------------+--------------+
| jan31_plus_1m | plus_1m_twice | plus_2m_once |
+---------------+---------------+--------------+
| 2024-02-29    | 2024-03-29    | 2024-03-31   |
+---------------+---------------+--------------+
1 row in set
```

MySQL never invents a 31st of February: it clamps to the last real day. But do it twice and you land on March **29**, while adding two months at once gives March **31**. Month arithmetic is genuinely ambiguous at month ends, and every engine resolves it differently — another reason to measure "the last 30 days" rather than "the last month" when precision matters.

> [!IMPORTANT]
> **The half-open rule.** A date filter should be `>= start AND < next_start`. It is right for `DATE` and for `DATETIME`, it needs no `23:59:59`, it survives a column changing type, and it stays index-friendly. Write it that way every single time.

```sql
SELECT COUNT(*) AS march_events_halfopen
FROM   events
WHERE  event_time >= '2024-03-01'
  AND  event_time <  '2024-04-01';
```

<sub><b>Result</b></sub>

```text
+-----------------------+
| march_events_halfopen |
+-----------------------+
|                   621 |
+-----------------------+
1 row in set
```

**The same question with BETWEEN — and it loses a day**

```sql
SELECT COUNT(*) AS march_events_between_bug
FROM   events
WHERE  event_time BETWEEN '2024-03-01' AND '2024-03-31';
```

<sub><b>Result</b></sub>

```text
+--------------------------+
| march_events_between_bug |
+--------------------------+
|                      580 |
+--------------------------+
1 row in set
```

`events.event_time` is a `DATETIME`, so `'2024-03-31'` means *midnight at the start of the 31st* and `BETWEEN` throws away everything that happened *during* the 31st. The two counts differ, and nothing warns you.

### Relative ranges

**"Last 90 days" measured from the latest data, not from today**

```sql
SELECT COUNT(*) AS orders_in_last_90_days_of_data
FROM   orders
WHERE  order_date >= (SELECT MAX(order_date) FROM orders) - INTERVAL 90 DAY;
```

<sub><b>Result</b></sub>

```text
+--------------------------------+
| orders_in_last_90_days_of_data |
+--------------------------------+
|                             31 |
+--------------------------------+
1 row in set
```

> [!NOTE]
> In a book or a test, `CURDATE()` makes results change every day. Measuring from `MAX(order_date)` keeps a report reproducible — and in real dashboards it is often what you want anyway, because data arrives late.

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
+------------+--------+
| order_date | orders |
+------------+--------+
| 2024-01-04 |      1 |
| 2024-01-06 |      1 |
| 2024-01-08 |      1 |
| 2024-01-11 |      1 |
| 2024-01-12 |      1 |
+------------+--------+
5 rows in set
```

The fix is a **date spine**: generate every date in the range, then `LEFT JOIN` the data onto it. Recursive CTEs are chapter 18 and `LEFT JOIN` is chapter 12, so read this as a preview — but note the shape, because you will need it in every reporting job you ever do.

**Every day appears, including the zeros**

```sql
WITH RECURSIVE spine(d) AS (
  SELECT DATE('2024-01-01')
  UNION ALL
  SELECT d + INTERVAL 1 DAY FROM spine WHERE d < '2024-01-14'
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
| 2024-01-08 |      1 |
| 2024-01-09 |      0 |
| 2024-01-10 |      0 |
| 2024-01-11 |      1 |
| 2024-01-12 |      1 |
| 2024-01-13 |      0 |
| 2024-01-14 |      0 |
+------------+--------+
14 rows in set
```

Compare the two results: the second has rows with `0`. Those zeros are data — they are the difference between "no sales" and "no data".

#### ✗ `BETWEEN` on a DATETIME column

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
GROUP BY MONTH(order_date)
```

**Right**

```sql
GROUP BY DATE_FORMAT(order_date, '%Y-%m')
```

Merges the same month from different years into one bucket.

#### ✗ `%M` for minutes

**Wrong**

```sql
DATE_FORMAT(t, '%H:%M')
```

**Right**

```sql
DATE_FORMAT(t, '%H:%i')
```

In MySQL `%M` is the month *name*; minutes are `%i`. The wrong one gives `14:March`.

#### ✗ Storing dates as text like `'05/03/2024'`

**Wrong**

```sql
signup VARCHAR(10)
-- '05/03/2024'
```

**Right**

```sql
signup DATE
-- STR_TO_DATE('05/03/2024', '%d/%m/%Y')
```

Ambiguous (March 5th or May 3rd?), sorts wrongly, and no date function understands it. Convert once with `STR_TO_DATE` and store a real `DATE`.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `TRICKY` What does this return?

```sql
SELECT DATE_SUB('2024-03-31', INTERVAL 1 MONTH) AS a,
       DATEDIFF('2024-03-01', '2024-02-01')   AS b;
```

**Q2.** `CODE` Write a query giving the number of orders per weekday name, busiest first.

**Q3.** `MEDIUM` A dashboard shows 0 orders for last Tuesday, but the raw table has 40 rows for that day. The query is `WHERE created_at = '2024-03-05'` and the column is a DATETIME. What is wrong?

**Q4.** `EASY` Why does a daily chart need a date spine?

### Interview Corner: What interviewers ask

**Q: How do you filter one month of data correctly?**

**A:** `WHERE d >= '2024-03-01' AND d < '2024-04-01'`. Half-open, so it works for `DATE` and `DATETIME` alike, and it leaves the column bare so an index can be used.

**Q: How do you aggregate by week or month in MySQL?**

**A:** Group on a truncated key: `DATE_FORMAT(d, '%Y-%m')` for months, `DATE_FORMAT(d, '%x-W%v')` or `YEARWEEK(d, 3)` for ISO weeks, or a real date such as `LAST_DAY(d)`. In PostgreSQL it is `DATE_TRUNC`. Always include the year in the key.

**Q: What is a date spine and why use one?**

**A:** A generated table of every date in a range, `LEFT JOIN`ed to the data so that periods with no rows still appear with zero. Essential for time series, running totals and retention curves, where a missing row and a zero mean very different things.

**Q: DATETIME versus TIMESTAMP in MySQL?**

**A:** `DATETIME` stores exactly what you give it, with no time zone. `TIMESTAMP` stores a moment in UTC and converts to and from the session's `time_zone`, and its range ends in 2038. Store UTC, convert only for display, and know which type each column is — otherwise daily counts shift by hours between users and two reports of the same metric never agree.

### Cheat Sheet: Revise this in 60 seconds

- **Types** — `DATE`, `DATETIME`, `TIMESTAMP` (UTC-converting); ISO text in and out
- **Extract** — `YEAR`, `MONTH`, `DAY`, `QUARTER`, `DAYNAME`; `DATE()`, `TIME()`
- **Weekday numbers** — `DAYOFWEEK`: 1 = Sun; `WEEKDAY`: 0 = Mon
- **Month key** — `DATE_FORMAT(d, '%Y-%m')` — always with the year
- **Format codes** — `%i` = minutes, `%M` = month name (not minutes!)
- **Add / subtract** — `d + INTERVAL 7 DAY`, `DATE_SUB(d, INTERVAL 1 MONTH)`
- **Month ends** — `LAST_DAY(d)`; month arithmetic clamps and drifts
- **Difference** — `DATEDIFF(a, b)` days; `TIMESTAMPDIFF(MINUTE, a, b)`
- **Filter** — `>= start AND < next_start` — never `BETWEEN` on DATETIME
- **Missing days** — recursive CTE spine + LEFT JOIN

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

`2024-02-29` (clamped — 2024 is a leap year) and `29` (days in February 2024). `DATEDIFF(later, earlier)` counts days; for other units use `TIMESTAMPDIFF(unit, earlier, later)` — note the arguments are the other way round.

<sub><b>Result</b></sub>

```text
+------------+----+
| a          | b  |
+------------+----+
| 2024-02-29 | 29 |
+------------+----+
1 row in set
```

</details>

<details><summary><b>Q2</b> answer</summary>

```sql
SELECT   DAYNAME(order_date) AS weekday,
         COUNT(*)            AS orders
FROM     orders
GROUP BY weekday
ORDER BY orders DESC, weekday;
```

<sub><b>Result</b></sub>

```text
+-----------+--------+
| weekday   | orders |
+-----------+--------+
| Monday    |     12 |
| Wednesday |     11 |
| Friday    |     10 |
| Thursday  |      9 |
| Sunday    |      7 |
| Tuesday   |      6 |
| Saturday  |      5 |
+-----------+--------+
7 rows in set
```

</details>

<details><summary><b>Q3</b> answer</summary>

`created_at` includes a time, so `= '2024-03-05'` only matches rows at exactly midnight. Use the half-open range `>= '2024-03-05' AND < '2024-03-06'` (or `DATE(created_at) = ...`, which is correct but cannot use an index on `created_at`).

</details>

<details><summary><b>Q4</b> answer</summary>

Because `GROUP BY day` only produces rows for days that have data. Missing days are invisible, so the chart interpolates over them and a zero-sales day looks like no day at all.

</details>

---

[← 6 String Functions](06-string-functions.md) · [Contents](../README.md) · [8 Numbers, Rounding and Division →](08-numbers-rounding-and-division.md)
