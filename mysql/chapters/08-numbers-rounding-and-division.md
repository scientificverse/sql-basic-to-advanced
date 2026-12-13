# 8 Numbers, Rounding and Division

<sub>Level 2 · Functions and Grouping · [Contents](../README.md)</sub>

Short chapter, large consequences. MySQL divides differently from almost every other database, money in a float drifts, and a rounding rule you did not choose is still a rounding rule you shipped.

**In this chapter you will learn**

- MySQL's `/` (never truncates) versus `DIV` (always does) — and why other databases differ
- How many decimals a division keeps, and how to get more
- `ROUND`, `TRUNCATE`, `CEIL`, `FLOOR` — and why `DECIMAL` and `DOUBLE` round differently
- Safe division and safe averages

## 1. Division in MySQL

```sql
SELECT 7 / 2      AS slash,
       7 DIV 2    AS div_integer,
       7 % 2      AS remainder,
       -7 DIV 2   AS div_negative,
       -7 % 2     AS mod_negative,
       10 / 4     AS ten_by_four;
```

<sub><b>Result</b></sub>

```text
+--------+-------------+-----------+--------------+--------------+-------------+
| slash  | div_integer | remainder | div_negative | mod_negative | ten_by_four |
+--------+-------------+-----------+--------------+--------------+-------------+
| 3.5000 |           3 |         1 |           -3 |           -1 |      2.5000 |
+--------+-------------+-----------+--------------+--------------+-------------+
1 row in set
```

> [!IMPORTANT]
> In MySQL `/` **always** returns a decimal — `7 / 2` is `3.5000` — and `DIV` is integer division, truncating toward zero. In PostgreSQL, SQL Server and SQLite, `7 / 2` is **3**: dividing two integers there throws the fraction away. So a percentage query that is correct in MySQL can silently show 0% after it is moved to another database. The portable habit is to write `100.0 *`, which is harmless in MySQL and essential everywhere else.

**A share of total — and what integer division would have done**

```sql
SELECT   status,
         COUNT(*)                                                    AS n,
         COUNT(*) / (SELECT COUNT(*) FROM orders)                    AS share,
         COUNT(*) DIV (SELECT COUNT(*) FROM orders)                  AS share_with_div,
         ROUND(100.0 * COUNT(*) / (SELECT COUNT(*) FROM orders), 1)  AS pct
FROM     orders
GROUP BY status
ORDER BY n DESC;
```

<sub><b>Result</b></sub>

```text
+-----------+----+--------+----------------+------+
| status    | n  | share  | share_with_div | pct  |
+-----------+----+--------+----------------+------+
| completed | 44 | 0.7333 |              0 | 73.3 |
| pending   |  8 | 0.1333 |              0 | 13.3 |
| returned  |  5 | 0.0833 |              0 |  8.3 |
| cancelled |  3 | 0.0500 |              0 |  5.0 |
+-----------+----+--------+----------------+------+
4 rows in set
```

`share` is right in MySQL (`44 / 60 = 0.7333`). `share_with_div` shows what the same expression gives in a database that divides integers as integers: **0** for every status. `pct` is correct everywhere.

## 2. How many decimals does a division keep?

MySQL gives the result of `/` the dividend's decimal places **plus four** (the server setting `div_precision_increment`). Usually that is plenty. When you need more, it is a trap:

**Precision comes from the dividend**

```sql
SELECT 1 / 3               AS four_places,
       ROUND(1 / 3, 6)     AS still_four,
       ROUND(1.00 / 3, 6)  AS six_places,
       100 * 1 / 3         AS multiply_first;
```

<sub><b>Result</b></sub>

```text
+-------------+------------+------------+----------------+
| four_places | still_four | six_places | multiply_first |
+-------------+------------+------------+----------------+
|      0.3333 |     0.3333 |   0.333333 |        33.3333 |
+-------------+------------+------------+----------------+
1 row in set
```

`ROUND(1 / 3, 6)` cannot produce digits the division never computed: it gets `0.3333` and rounds that. Giving the dividend more decimals (`1.00 / 3`) — or multiplying **before** dividing, as percentages naturally do — keeps the precision you need.

## 3. Rounding: exact decimals versus doubles

**The same number, two rounding rules**

```sql
SELECT ROUND(2.5)          AS dec_2_5,
       ROUND(3.5)          AS dec_3_5,
       ROUND(-2.5)         AS dec_neg,
       ROUND(2.5E0)        AS dbl_2_5,
       ROUND(3.5E0)        AS dbl_3_5,
       ROUND(1234.5678, 2) AS to_2dp,
       ROUND(1234.5678, -2) AS to_hundreds;
```

<sub><b>Result</b></sub>

```text
+---------+---------+---------+---------+---------+---------+-------------+
| dec_2_5 | dec_3_5 | dec_neg | dbl_2_5 | dbl_3_5 | to_2dp  | to_hundreds |
+---------+---------+---------+---------+---------+---------+-------------+
|       3 |       4 |      -3 |     2.0 |     4.0 | 1234.57 |        1200 |
+---------+---------+---------+---------+---------+---------+-------------+
1 row in set
```

For exact values (`DECIMAL` columns and literals like `2.5`) MySQL rounds half **away from zero**: 2.5 → 3, −2.5 → −3. For approximate values (`DOUBLE`, written `2.5E0` or produced by functions such as `SQRT`) it uses the C library's rule, which is round-half-**to-even**: 2.5 → 2, 3.5 → 4. One more reason money belongs in `DECIMAL`.

```sql
SELECT TRUNCATE(2.99, 0)  AS truncate_cuts,
       FLOOR(2.99)        AS floor_down,
       CEIL(2.01)         AS ceil_up,
       TRUNCATE(-2.99, 0) AS truncate_neg,
       FLOOR(-2.99)       AS floor_neg,
       ABS(-7)            AS abs_value;
```

<sub><b>Result</b></sub>

```text
+---------------+------------+---------+--------------+-----------+-----------+
| truncate_cuts | floor_down | ceil_up | truncate_neg | floor_neg | abs_value |
+---------------+------------+---------+--------------+-----------+-----------+
|             2 |          2 |       3 |           -2 |        -3 |         7 |
+---------------+------------+---------+--------------+-----------+-----------+
1 row in set
```

| Want | MySQL | PostgreSQL |
|---|---|---|
| Round half away from zero | `ROUND(x, n)` on DECIMAL | `ROUND(x::numeric, n)` |
| Round down (toward −∞) | `FLOOR(x)` | `FLOOR(x)` |
| Round up (toward +∞) | `CEIL(x)` | `CEIL(x)` |
| Cut off the decimals | `TRUNCATE(x, 0)` | `TRUNC(x)` |
| Integer division | `a DIV b` | `a / b` (on integers) |
| Remainder | `a % b` or `MOD(a, b)` | `a % b` or `MOD(a, b)` |

> [!WARNING]
> `TRUNCATE(x, 0)` and `FLOOR(x)` agree for positive numbers and differ for negative ones: −2.99 truncates to −2 but floors to −3. Refunds and adjustments are negative — test with a negative number before you ship.

## 4. Safe division and safe averages

**AVG, written out so you can see what it ignores**

```sql
SELECT   p.category,
         COUNT(r.review_id)                                         AS reviews,
         ROUND(AVG(r.rating), 2)                                    AS avg_rating,
         ROUND(SUM(r.rating) / NULLIF(COUNT(r.rating), 0), 2)       AS same_thing_by_hand,
         COUNT(*) - COUNT(r.rating)                                 AS unrated
FROM     products p
LEFT JOIN reviews r ON r.product_id = p.product_id
GROUP BY p.category
ORDER BY avg_rating DESC;
```

<sub><b>Result</b></sub>

```text
+-------------+---------+------------+--------------------+---------+
| category    | reviews | avg_rating | same_thing_by_hand | unrated |
+-------------+---------+------------+--------------------+---------+
| electronics |       8 |       4.25 |               4.25 |       1 |
| books       |      14 |       4.00 |               4.00 |       2 |
| sports      |       9 |       3.78 |               3.78 |       1 |
| home        |       7 |       3.43 |               3.43 |       1 |
| toys        |       6 |       3.17 |               3.17 |       0 |
+-------------+---------+------------+--------------------+---------+
5 rows in set
```

- `AVG(rating)` = `SUM(rating) / COUNT(rating)` — the denominator counts only **rated** reviews.
- `NULLIF(COUNT(...), 0)` turns a zero denominator into NULL, so the row shows NULL instead of a division-by-zero warning in MySQL or an error in PostgreSQL.
- No `* 1.0` is needed here because MySQL's `/` never truncates — but add it if the query may ever run on another database.

### Weighted averages

The average of some averages is **not** the overall average. Averaging per-order averages gives every order the same weight, however big it was. When each row has a natural weight, compute `SUM(value * weight) / SUM(weight)`.

**Average price per *line* vs average price per *unit sold***

```sql
SELECT ROUND(AVG(unit_price), 2)                                   AS simple_avg_price,
       ROUND(SUM(unit_price * quantity) / SUM(quantity), 2)        AS weighted_avg_price,
       SUM(quantity)                                               AS units
FROM   order_items;
```

<sub><b>Result</b></sub>

```text
+------------------+--------------------+-------+
| simple_avg_price | weighted_avg_price | units |
+------------------+--------------------+-------+
|          2052.75 |            2031.45 |   195 |
+------------------+--------------------+-------+
1 row in set
```

> [!NOTE]
> Both numbers are correct answers to different questions. Being able to say which question your number answers is most of what separates a good analyst from a fast one.

#### ✗ Assuming every database divides like MySQL

**Wrong**

```sql
SELECT 100 * done / total
FROM   ...;   -- fine in MySQL
```

**Right**

```sql
SELECT ROUND(100.0 * done / total, 1)
FROM   ...;   -- fine everywhere
```

Copied into PostgreSQL or SQL Server, the left query does integer division and small ratios become 0.

#### ✗ Dividing without a guard

**Wrong**

```sql
SELECT revenue / orders
FROM   ...;
```

**Right**

```sql
SELECT revenue / NULLIF(orders, 0)
FROM   ...;
```

In a MySQL `SELECT` a zero gives NULL plus a warning; in an `UPDATE` under strict mode it is an error, and in PostgreSQL it always is.

#### ✗ Money in a float

**Wrong**

```sql
price DOUBLE
```

**Right**

```sql
price DECIMAL(12,2)
```

Binary floating point cannot represent 0.1 exactly, and rounds 2.5 to 2. Totals drift by paise, and reconciliation against an accounting system fails.

#### ✗ Averaging averages

**Wrong**

```sql
AVG(order_avg_price)
```

**Right**

```sql
SUM(price * qty) / SUM(qty)
```

Unweighted averages of averages give a small order the same influence as a huge one.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `EASY` What do these return in MySQL?

```sql
SELECT 10 / 4 AS a, 10 % 4 AS b, 10 DIV 4 AS c, ROUND(2 / 3, 6) AS d;
```

**Q2.** `MEDIUM` A query that showed a 73.3% completion rate in MySQL shows 0% after being moved to PostgreSQL. The expression was `100 * completed / total`. What happened?

**Q3.** `CODE` Write a query showing, per order channel, the completion rate as a percentage with one decimal, safe against a channel with zero orders.

**Q4.** `MEDIUM` Why is `WHERE price * 1.18 > 5000` slower than `WHERE price > 5000 / 1.18`?

### Interview Corner: What interviewers ask

**Q: What is the difference between `/` and `DIV` in MySQL?**

**A:** `/` always returns an exact decimal (or a double for float inputs), with the dividend's scale plus `div_precision_increment` (4) decimal places. `DIV` is integer division truncating toward zero. Most other databases make `/` on two integers an integer division — the most common porting bug in analytics SQL.

**Q: How do you avoid division by zero?**

**A:** `NULLIF(denominator, 0)` — the row becomes NULL instead of a warning or an error. `CASE WHEN d = 0 THEN NULL ELSE n / d END` is the explicit equivalent.

**Q: What type should money be?**

**A:** `DECIMAL` with a fixed scale, or integer minor units (paise, cents). Never `FLOAT`/`DOUBLE`: binary floating point cannot represent most decimal fractions exactly, so sums drift and rounding follows a different rule.

**Q: When is `AVG(x)` the wrong statistic?**

**A:** When the rows have different weights (use a weighted average), when the distribution is skewed or has outliers (use the median — chapter 24), or when NULLs are meaningful and should count as zero rather than be skipped.

### Cheat Sheet: Revise this in 60 seconds

- **`/` in MySQL** — always decimal: `7 / 2` = 3.5000
- **`DIV`** — integer division: `7 DIV 2` = 3; `%` / `MOD` = remainder
- **Other databases** — `7 / 2` = 3 — write `100.0 *` for portability
- **Precision** — dividend's decimals + 4; use `1.00 / 3` for more
- **ROUND** — DECIMAL: half away from zero; DOUBLE: half to even
- **Cut / floor / ceil** — `TRUNCATE(x, 0)`, `FLOOR`, `CEIL` — differ for negatives
- **Safe divide** — `a / NULLIF(b, 0)`
- **AVG ignores NULL** — denominator = count of non-NULL values
- **Weighted average** — `SUM(v * w) / SUM(w)` — not `AVG(avg)`

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

`2.5000`, `2`, `2` and `0.6667`. `d` is the trap: the division only kept four decimals (`0.6667`), so rounding to six cannot add any. Write `ROUND(2.00 / 3, 6)` to get `0.666667`.

<sub><b>Result</b></sub>

```text
+--------+---+---+--------+
| a      | b | c | d      |
+--------+---+---+--------+
| 2.5000 | 2 | 2 | 0.6667 |
+--------+---+---+--------+
1 row in set
```

</details>

<details><summary><b>Q2</b> answer</summary>

PostgreSQL divides two integers as integers, so `completed / total` (evaluated as `(100 * completed) / total` — still integers) truncates. Write `100.0 * completed / total`; it is correct in both.

</details>

<details><summary><b>Q3</b> answer</summary>

```sql
SELECT   channel,
         COUNT(*) AS orders,
         ROUND(100.0 * SUM(status = 'completed')
               / NULLIF(COUNT(*), 0), 1) AS completion_pct
FROM     orders
GROUP BY channel
ORDER BY completion_pct DESC;
```

<sub><b>Result</b></sub>

```text
+---------+--------+----------------+
| channel | orders | completion_pct |
+---------+--------+----------------+
| mobile  |     26 |           80.8 |
| web     |     33 |           69.7 |
| store   |      1 |            0.0 |
+---------+--------+----------------+
3 rows in set
```

</details>

<details><summary><b>Q4</b> answer</summary>

The first computes an expression on the column for every row, so no index on `price` can be used. The second compares the bare column to a constant the engine evaluates once.

</details>

---

[← 7 Dates and Times](07-dates-and-times.md) · [Contents](../README.md) · [9 Aggregates and GROUP BY →](09-aggregates-and-group-by.md)
