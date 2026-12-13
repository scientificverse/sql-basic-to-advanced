# 8 Numbers, Rounding and Division

<sub>Level 2 · Functions and Grouping · [Contents](../README.md)</sub>

Short chapter, large consequences. Two integers divide to an integer, money in a float drifts, and a rounding rule you did not choose is still a rounding rule you shipped.

**In this chapter you will learn**

- Integer division, and the three ways to avoid it
- `ROUND`, `CEIL`, `FLOOR`, truncation, and the modulo operator
- Why percentages so often come out as 0
- Safe division and safe averages

## 1. The integer division trap

```sql
SELECT 7 / 2           AS int_div,
       7.0 / 2         AS one_side_real,
       7 / 2.0         AS other_side_real,
       CAST(7 AS REAL) / 2 AS with_cast,
       7 % 2           AS remainder,
       -7 / 2          AS negative_truncates_toward_zero;
```

<sub><b>Result</b></sub>

```text
┌─────────┬───────────────┬─────────────────┬───────────┬───────────┬──────────────────────┐
│ int_div │ one_side_real │ other_side_real │ with_cast │ remainder │ negative_truncates_toward_zero │
├─────────┼───────────────┼─────────────────┼───────────┼───────────┼──────────────────────┤
│       3 │           3.5 │             3.5 │       3.5 │         1 │                   -3 │
└─────────┴───────────────┴─────────────────┴───────────┴───────────┴──────────────────────┘
(1 row)
```

> [!IMPORTANT]
> If **both** operands are integers, the result is an integer and the fraction is thrown away — not rounded, truncated. The fix is to make one side a decimal: write `100.0`, not `100`.

**The percentage bug, in one query**

```sql
SELECT   status,
         COUNT(*)                                   AS n,
         COUNT(*) / (SELECT COUNT(*) FROM orders)       AS pct_wrong,
         100 * COUNT(*) / (SELECT COUNT(*) FROM orders) AS pct_integer,
         ROUND(100.0 * COUNT(*) / (SELECT COUNT(*) FROM orders), 1) AS pct_right
FROM     orders
GROUP BY status
ORDER BY n DESC;
```

<sub><b>Result</b></sub>

```text
┌───────────┬────┬───────────┬─────────────┬───────────┐
│ status    │ n  │ pct_wrong │ pct_integer │ pct_right │
├───────────┼────┼───────────┼─────────────┼───────────┤
│ completed │ 44 │         0 │          73 │      73.3 │
│ pending   │  8 │         0 │          13 │      13.3 │
│ returned  │  5 │         0 │           8 │       8.3 │
│ cancelled │  3 │         0 │           5 │         5 │
└───────────┴────┴───────────┴─────────────┴───────────┘
(4 rows)
```

Column `pct_wrong` is 0 for every row — `44 / 60` is 0 in integer arithmetic. `pct_integer` is closer but truncates the decimals. Only `pct_right`, with `100.0`, is correct. If you remember one thing from this chapter, make it the decimal point in `100.0`.

## 2. Rounding: four different answers

```sql
SELECT ROUND(2.5)        AS round_2_5,
       ROUND(3.5)        AS round_3_5,
       ROUND(-2.5)       AS round_neg,
       ROUND(1234.5678, 2) AS to_2dp,
       ROUND(1234.5678, -2) AS to_hundreds,
       CAST(2.99 AS INT) AS cast_truncates,
       ABS(-7)           AS abs_value;
```

<sub><b>Result</b></sub>

```text
┌───────────┬───────────┬───────────┬─────────┬─────────────┬────────────────┬───────────┐
│ round_2_5 │ round_3_5 │ round_neg │ to_2dp  │ to_hundreds │ cast_truncates │ abs_value │
├───────────┼───────────┼───────────┼─────────┼─────────────┼────────────────┼───────────┤
│         3 │         4 │        -3 │ 1234.57 │        1235 │              2 │         7 │
└───────────┴───────────┴───────────┴─────────┴─────────────┴────────────────┴───────────┘
(1 row)
```

| Want | SQLite | PostgreSQL / standard |
|---|---|---|
| Round half away from zero | `ROUND(x, n)` | `ROUND(x::numeric, n)` |
| Round down (floor) | `CAST(x AS INT)` for x ≥ 0 | `FLOOR(x)` |
| Round up (ceiling) | `-CAST(-x AS INT)` | `CEIL(x)` |
| Truncate toward zero | `CAST(x AS INT)` | `TRUNC(x)` |
| Remainder | `x % y` | `MOD(x, y)` or `x % y` |

> [!WARNING]
> Floating-point `ROUND` is not exact. `ROUND(2.675, 2)` is 2.67 in many engines, because 2.675 cannot be represented exactly in binary. For money, use `NUMERIC`/`DECIMAL` — it does decimal arithmetic and rounds the way accountants expect.

**Never compare floats with =**

```sql
SELECT 0.1 + 0.2                        AS float_sum,
       0.1 + 0.2 = 0.3                  AS equal_to_point_three,
       ROUND(0.1 + 0.2, 10)             AS rounded_sum,
       ABS((0.1 + 0.2) - 0.3) < 1e-9    AS compare_with_tolerance;
```

<sub><b>Result</b></sub>

```text
┌───────────┬──────────────────────┬─────────────┬────────────────────────┐
│ float_sum │ equal_to_point_three │ rounded_sum │ compare_with_tolerance │
├───────────┼──────────────────────┼─────────────┼────────────────────────┤
│       0.3 │                    0 │         0.3 │                      1 │
└───────────┴──────────────────────┴─────────────┴────────────────────────┘
(1 row)
```

## 3. Safe division and safe averages

**AVG, written out so you can see what it ignores**

```sql
SELECT   p.category,
         COUNT(r.review_id)                                         AS reviews,
         ROUND(AVG(r.rating), 2)                                    AS avg_rating,
         ROUND(SUM(r.rating) * 1.0 / NULLIF(COUNT(r.rating), 0), 2) AS same_thing_by_hand,
         COUNT(*) - COUNT(r.rating)                                 AS unrated
FROM     products p
LEFT JOIN reviews r ON r.product_id = p.product_id
GROUP BY p.category
ORDER BY avg_rating DESC;
```

<sub><b>Result</b></sub>

```text
┌─────────────┬─────────┬────────────┬────────────────────┬─────────┐
│ category    │ reviews │ avg_rating │ same_thing_by_hand │ unrated │
├─────────────┼─────────┼────────────┼────────────────────┼─────────┤
│ electronics │       8 │       4.25 │               4.25 │       1 │
│ books       │      14 │          4 │                  4 │       2 │
│ sports      │       9 │       3.78 │               3.78 │       1 │
│ home        │       7 │       3.43 │               3.43 │       1 │
│ toys        │       6 │       3.17 │               3.17 │       0 │
└─────────────┴─────────┴────────────┴────────────────────┴─────────┘
(5 rows)
```

- `AVG(rating)` = `SUM(rating) / COUNT(rating)` — the denominator counts only **rated** reviews.
- `NULLIF(COUNT(...), 0)` turns a zero denominator into NULL, so the row shows NULL instead of raising a division-by-zero error on a strict engine.
- `* 1.0` forces real division. Without it, `SUM / COUNT` would be integer division again.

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
┌──────────────────┬────────────────────┬───────┐
│ simple_avg_price │ weighted_avg_price │ units │
├──────────────────┼────────────────────┼───────┤
│          2052.75 │            2031.45 │   195 │
└──────────────────┴────────────────────┴───────┘
(1 row)
```

> [!NOTE]
> Both numbers are correct answers to different questions. Being able to say which question your number answers is most of what separates a good analyst from a fast one.

#### ✗ Integer percentage

**Wrong**

```sql
SELECT 100 * done / total
FROM   ...;
```

**Right**

```sql
SELECT ROUND(100.0 * done / total, 1)
FROM   ...;
```

Integer division truncates; small ratios become 0.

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

A group with zero orders crashes the whole query in PostgreSQL and MySQL.

#### ✗ Money in a float

**Wrong**

```sql
price REAL
```

**Right**

```sql
price NUMERIC(12,2)
```

Binary floating point cannot represent 0.1 exactly. Totals drift by paise, and reconciliation against an accounting system then fails.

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

**Q1.** `EASY` What do these return?

```sql
SELECT 10 / 4 AS a, 10 % 4 AS b, 10.0 / 4 AS c, CAST(10 / 4 AS REAL) AS d;
```

**Q2.** `EASY` A report shows a conversion rate of 0% for every channel. The query is `SELECT 100 * purchases / sessions ...`. What is wrong?

**Q3.** `CODE` Write a query showing, per order channel, the completion rate as a percentage with one decimal, safe against a channel with zero orders.

**Q4.** `MEDIUM` Why is `WHERE price * 1.18 > 5000` slower than `WHERE price > 5000 / 1.18`?

### Interview Corner: What interviewers ask

**Q: Why would `SELECT count_a / count_b` return 0?**

**A:** Integer division. Both operands are integers, so the result is truncated. Multiply by `1.0` or cast one side before dividing.

**Q: How do you avoid division by zero?**

**A:** `NULLIF(denominator, 0)` — the row becomes NULL instead of erroring. `CASE WHEN d = 0 THEN NULL ELSE n / d END` is the explicit equivalent.

**Q: What type should money be?**

**A:** `NUMERIC`/`DECIMAL` with a fixed scale, or integer minor units (paise, cents). Never binary floating point: it cannot represent most decimal fractions exactly, so sums drift.

**Q: When is `AVG(x)` the wrong statistic?**

**A:** When the rows have different weights (use a weighted average), when the distribution is skewed or has outliers (use the median — chapter 24), or when NULLs are meaningful and should count as zero rather than be skipped.

### Cheat Sheet: Revise this in 60 seconds

- **Integer division** — `7 / 2` = 3. Use `7.0 / 2` or cast **before** dividing.
- **Percentage** — `ROUND(100.0 * part / NULLIF(total, 0), 1)`
- **Modulo** — `x % y`
- **Round / floor / ceil** — `ROUND(x, n)`, `FLOOR`, `CEIL`; `CAST` truncates
- **Floats** — never compare with `=`; never store money in them
- **Safe divide** — `a / NULLIF(b, 0)`
- **AVG ignores NULL** — denominator = count of non-NULL values
- **Weighted average** — `SUM(v * w) / SUM(w)` — not `AVG(avg)`

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

2, 2, 2.5, and **2.0**. `d` is the trap: the division happens first in integers, so casting afterwards cannot bring back the lost fraction. Cast *before* dividing.

<sub><b>Result</b></sub>

```text
┌───┬───┬─────┬───┐
│ a │ b │ c   │ d │
├───┼───┼─────┼───┤
│ 2 │ 2 │ 2.5 │ 2 │
└───┴───┴─────┴───┘
(1 row)
```

</details>

<details><summary><b>Q2</b> answer</summary>

Integer division — `100 * 38 / 569` is fine, but `purchases / sessions` evaluated first (or any integer pair) truncates to 0. Write `100.0 * purchases / sessions` and round.

</details>

<details><summary><b>Q3</b> answer</summary>

```sql
SELECT   channel,
         COUNT(*) AS orders,
         ROUND(100.0 * SUM(CASE WHEN status = 'completed' THEN 1 ELSE 0 END)
               / NULLIF(COUNT(*), 0), 1) AS completion_pct
FROM     orders
GROUP BY channel
ORDER BY completion_pct DESC;
```

<sub><b>Result</b></sub>

```text
┌─────────┬────────┬────────────────┐
│ channel │ orders │ completion_pct │
├─────────┼────────┼────────────────┤
│ mobile  │     26 │           80.8 │
│ web     │     33 │           69.7 │
│ store   │      1 │              0 │
└─────────┴────────┴────────────────┘
(3 rows)
```

</details>

<details><summary><b>Q4</b> answer</summary>

The first computes an expression on the column for every row, so no index on `price` can be used. The second compares the bare column to a constant the engine evaluates once.

</details>

---

[← 7 Dates and Times](07-dates-and-times.md) · [Contents](../README.md) · [9 Aggregates and GROUP BY →](09-aggregates-and-group-by.md)
