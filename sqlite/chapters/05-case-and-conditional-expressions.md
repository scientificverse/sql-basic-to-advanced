# 5 CASE and Conditional Expressions

<sub>Level 1 · Reading One Table · [Contents](../README.md)</sub>

`CASE` is SQL's `if`. It is the tool for turning raw values into business categories, for conditional aggregation, for custom sort orders, and for pivoting rows into columns.

**In this chapter you will learn**

- Both forms of `CASE`, and when each is clearer
- Bucketing continuous values into labels
- Conditional aggregation — counting and summing "only when"
- `CAST`, and the implicit conversions that surprise people

## 1. The two forms of CASE

**Bucketing a number into labels**

```sql
SELECT name,
       price,
       CASE
         WHEN price >= 5000 THEN 'premium'
         WHEN price >= 1000 THEN 'mid-range'
         ELSE                    'budget'
       END AS price_band
FROM   products
ORDER  BY price DESC;
```

<sub><b>Result</b></sub>

```text
┌─────────────────────────────┬───────┬────────────┐
│ name                        │ price │ price_band │
├─────────────────────────────┼───────┼────────────┤
│ Noise Cancelling Headphones │  7999 │ premium    │
│ Mechanical Keyboard         │  4599 │ mid-range  │
│ USB-C Hub                   │  1899 │ mid-range  │
│ Cotton Bedsheet             │  1799 │ mid-range  │
│ Building Blocks             │  1499 │ mid-range  │
│ Desk Lamp                   │  1299 │ mid-range  │
│ Deep Learning               │  1250 │ mid-range  │
│ Yoga Mat                    │  1199 │ mid-range  │
│ Resistance Bands            │   899 │ budget     │
│ Wooden Puzzle               │   699 │ budget     │
│ Water Bottle                │   699 │ budget     │
│ Clean Code                  │   450 │ budget     │
│ SQL Puzzles                 │   399 │ budget     │
│ Ceramic Mug                 │   349 │ budget     │
└─────────────────────────────┴───────┴────────────┘
(14 rows)
```

> [!IMPORTANT]
> `CASE` stops at the **first** `WHEN` that is TRUE, so order matters: put the narrowest condition first. Writing `WHEN price >= 1000` before `WHEN price >= 5000` would label the 7999-rupee headphones as `mid-range`, because the first test already matched.

> [!WARNING]
> If no `WHEN` matches and there is no `ELSE`, `CASE` returns **NULL**. That silent NULL then spreads through every later calculation. Write an `ELSE` — even `ELSE 'other'` — unless NULL is genuinely what you want.

**Missing ELSE = NULL**

```sql
SELECT status,
       CASE status WHEN 'completed' THEN 'counts as revenue' END AS no_else,
       CASE status WHEN 'completed' THEN 'counts as revenue'
                   ELSE 'excluded' END                          AS with_else
FROM   orders
GROUP  BY status
ORDER  BY status;
```

<sub><b>Result</b></sub>

```text
┌───────────┬───────────────────┬───────────────────┐
│ status    │ no_else           │ with_else         │
├───────────┼───────────────────┼───────────────────┤
│ cancelled │ NULL              │ excluded          │
│ completed │ counts as revenue │ counts as revenue │
│ pending   │ NULL              │ excluded          │
│ returned  │ NULL              │ excluded          │
└───────────┴───────────────────┴───────────────────┘
(4 rows)
```

## 2. Conditional aggregation: the pivot pattern

This is the single most valuable thing `CASE` does. Put a `CASE` **inside** an aggregate and you can count or sum "only the rows where...", several different ways, in one pass over the table.

**Four counts, one scan — the horizontal version of GROUP BY**

```sql
SELECT COUNT(*)                                                 AS all_orders,
       SUM(CASE WHEN status = 'completed' THEN 1 ELSE 0 END)    AS completed,
       SUM(CASE WHEN status = 'pending'   THEN 1 ELSE 0 END)    AS pending,
       SUM(CASE WHEN status = 'cancelled' THEN 1 ELSE 0 END)    AS cancelled,
       SUM(CASE WHEN status = 'returned'  THEN 1 ELSE 0 END)    AS returned
FROM   orders;
```

<sub><b>Result</b></sub>

```text
┌────────────┬───────────┬─────────┬───────────┬──────────┐
│ all_orders │ completed │ pending │ cancelled │ returned │
├────────────┼───────────┼─────────┼───────────┼──────────┤
│         60 │        44 │       8 │         3 │        5 │
└────────────┴───────────┴─────────┴───────────┴──────────┘
(1 row)
```

Compare that with grouping, which gives the same information *vertically*:

```sql
SELECT   status, COUNT(*) AS n
FROM     orders
GROUP BY status
ORDER BY n DESC;
```

<sub><b>Result</b></sub>

```text
┌───────────┬────┐
│ status    │ n  │
├───────────┼────┤
│ completed │ 44 │
│ pending   │  8 │
│ returned  │  5 │
│ cancelled │  3 │
└───────────┴────┘
(4 rows)
```

Same facts, different shape. The `CASE` version is what you want when the categories are fixed and you need them side by side — a monthly report, a funnel, a confusion matrix. Chapter 9 turns this into full pivot tables.

### Two equivalent styles

| Style | Written | Notes |
|---|---|---|
| `SUM(CASE ... THEN 1 ELSE 0 END)` | counts matching rows | Works everywhere. The safest default. |
| `COUNT(CASE WHEN ... THEN 1 END)` | counts matching rows | No `ELSE`, so non-matches are NULL and `COUNT` skips them. Clever, slightly less obvious. |
| `COUNT(*) FILTER (WHERE ...)` | counts matching rows | The standard, cleanest form. PostgreSQL and SQLite 3.30+; not MySQL. |

**Three ways to write the same count**

```sql
SELECT SUM(CASE WHEN status = 'completed' THEN 1 ELSE 0 END) AS with_sum_case,
       COUNT(CASE WHEN status = 'completed' THEN 1 END)      AS with_count_case,
       COUNT(*) FILTER (WHERE status = 'completed')          AS with_filter
FROM   orders;
```

<sub><b>Result</b></sub>

```text
┌───────────────┬─────────────────┬─────────────┐
│ with_sum_case │ with_count_case │ with_filter │
├───────────────┼─────────────────┼─────────────┤
│            44 │              44 │          44 │
└───────────────┴─────────────────┴─────────────┘
(1 row)
```

**A rate per group — count conditionally, divide by the total**

```sql
SELECT   channel,
         COUNT(*)                                                AS orders,
         ROUND(100.0 * SUM(CASE WHEN status = 'completed' THEN 1 ELSE 0 END)
               / COUNT(*), 1)                                    AS completion_rate_pct
FROM     orders
GROUP BY channel
ORDER BY completion_rate_pct DESC;
```

<sub><b>Result</b></sub>

```text
┌─────────┬────────┬─────────────────────┐
│ channel │ orders │ completion_rate_pct │
├─────────┼────────┼─────────────────────┤
│ mobile  │     26 │                80.8 │
│ web     │     33 │                69.7 │
│ store   │      1 │                   0 │
└─────────┴────────┴─────────────────────┘
(3 rows)
```

## 3. CAST and type conversion

`CAST(value AS type)` converts explicitly. Most engines also convert *implicitly* when they feel they must, and that is where surprises come from.

**Explicit conversion — note two traps**

```sql
SELECT CAST('42' AS INTEGER)      AS text_to_int,
       CAST(3.99 AS INTEGER)      AS truncated_not_rounded,
       CAST(7 AS REAL) / 2        AS real_division,
       7 / 2                      AS integer_division,
       CAST('2024-03-05' AS TEXT) AS date_as_text,
       CAST('abc' AS INTEGER)     AS nonsense;
```

<sub><b>Result</b></sub>

```text
┌─────────────┬────────────────┬───────────────┬─────────────────┬──────────────┬──────────┐
│ text_to_int │ truncated_not_rounded │ real_division │ integer_division │ date_as_text │ nonsense │
├─────────────┼────────────────┼───────────────┼─────────────────┼──────────────┼──────────┤
│          42 │              3 │           3.5 │               3 │ 2024-03-05   │        0 │
└─────────────┴────────────────┴───────────────┴─────────────────┴──────────────┴──────────┘
(1 row)
```

- `CAST(3.99 AS INTEGER)` is **3**, not 4. Casting truncates; use `ROUND` to round.
- `7 / 2` is **3** because both sides are integers. One `CAST`, or writing `7.0`, fixes it.
- `CAST('abc' AS INTEGER)` gives 0 in SQLite and an **error** in PostgreSQL. Never rely on a lenient engine; validate first.

| Task | SQLite | PostgreSQL | MySQL |
|---|---|---|---|
| Cast | `CAST(x AS INTEGER)` | `CAST(x AS int)` or `x::int` | `CAST(x AS SIGNED)` |
| Text to date | `date(x)` | `x::date` | `STR_TO_DATE(x, '%Y-%m-%d')` |
| Safe cast | `returns 0 / NULL` | `x::int` errors; use a regex check | `errors or warns` |

> [!TIP]
> In BigQuery and Snowflake there is a `SAFE_CAST` / `TRY_CAST` that returns NULL instead of failing on bad input. On a messy raw table that is exactly what you want — cast safely, then count how many rows became NULL to measure how dirty the column is.

## 4. CASE everywhere else

### In ORDER BY — a business order

```sql
SELECT name, category, price
FROM   products
ORDER  BY CASE category WHEN 'electronics' THEN 1
                        WHEN 'books'       THEN 2
                        ELSE                    3 END,
          price DESC
LIMIT  6;
```

<sub><b>Result</b></sub>

```text
┌─────────────────────────────┬─────────────┬───────┐
│ name                        │ category    │ price │
├─────────────────────────────┼─────────────┼───────┤
│ Noise Cancelling Headphones │ electronics │  7999 │
│ Mechanical Keyboard         │ electronics │  4599 │
│ USB-C Hub                   │ electronics │  1899 │
│ Deep Learning               │ books       │  1250 │
│ Clean Code                  │ books       │   450 │
│ SQL Puzzles                 │ books       │   399 │
└─────────────────────────────┴─────────────┴───────┘
(6 rows)
```

### In WHERE — but usually there is a simpler way

**Different rule per category**

```sql
SELECT COUNT(*) AS n
FROM   products
WHERE  CASE WHEN category = 'books' THEN price < 500
            ELSE price < 2000 END;
```

<sub><b>Result</b></sub>

```text
┌────┐
│ n  │
├────┤
│ 11 │
└────┘
(1 row)
```

Legal, and occasionally the clearest thing to write — but `WHERE (category = 'books' AND price < 500) OR (category <> 'books' AND price < 2000)` says the same and can use an index.

### In UPDATE — change different rows differently (chapter 26)

**One statement, three different rules (rolled back after the example)**

```sql
UPDATE products
SET    price = CASE category
                 WHEN 'books' THEN price * 1.05
                 WHEN 'toys'  THEN price * 1.10
                 ELSE price
               END;
SELECT product_id, name, category, price FROM products WHERE product_id IN (1, 10, 4);
```

<sub><b>Result</b></sub>

```text
-- 14 rows affected

┌────────────┬─────────────────────────────┬─────────────┬───────┐
│ product_id │ name                        │ category    │ price │
├────────────┼─────────────────────────────┼─────────────┼───────┤
│          1 │ Clean Code                  │ books       │ 472.5 │
│          4 │ Noise Cancelling Headphones │ electronics │  7999 │
│         10 │ Wooden Puzzle               │ toys        │ 768.9 │
└────────────┴─────────────────────────────┴─────────────┴───────┘
(3 rows)
```

#### ✗ Overlapping conditions in the wrong order

**Wrong**

```sql
CASE
  WHEN price >= 1000 THEN 'mid'
  WHEN price >= 5000 THEN 'premium'
END
```

**Right**

```sql
CASE
  WHEN price >= 5000 THEN 'premium'
  WHEN price >= 1000 THEN 'mid'
END
```

`CASE` takes the first match, so in the left version nothing is ever 'premium'. Order narrow-to-wide.

#### ✗ Forgetting ELSE

**Wrong**

```sql
CASE WHEN status = 'completed'
     THEN amount END
```

**Right**

```sql
CASE WHEN status = 'completed'
     THEN amount ELSE 0 END
```

Without `ELSE` the non-matching rows become NULL. For `SUM` that is harmless (NULLs are skipped); inside `||`, `AVG` or a comparison it quietly changes the answer.

#### ✗ Mixing types in the branches

**Wrong**

```sql
CASE WHEN x THEN 'none'
     ELSE 0 END
```

**Right**

```sql
CASE WHEN x THEN '0'
     ELSE CAST(amount AS TEXT) END
```

Every branch of a `CASE` must return the same type. Strict engines refuse; SQLite returns a mixed-type column that then sorts and compares strangely.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `MEDIUM` What does this return for a product priced exactly 1000?

```sql
SELECT CASE WHEN price > 1000 THEN 'high'
            WHEN price < 1000 THEN 'low'
       END AS band
FROM products WHERE price = 1299;
```

**Q2.** `EASY` Rewrite `SUM(CASE WHEN rating >= 4 THEN 1 ELSE 0 END)` using `COUNT` and using `FILTER`.

**Q3.** `CODE` Write one query returning, per product category: total products, how many cost over 1000, and that as a percentage.

**Q4.** `EASY` Why does `CAST(2.99 AS INTEGER)` give 2 while `ROUND(2.99)` gives 3?

### Interview Corner: What interviewers ask

**Q: What is conditional aggregation and when do you use it?**

**A:** Putting a `CASE` inside an aggregate so one pass over the table produces several different counts or sums side by side — status breakdowns, funnel steps, month columns, A/B arms. It is how you pivot rows into columns in plain SQL.

**Q: Difference between `CASE` and `COALESCE`?**

**A:** `COALESCE(a, b)` is shorthand for `CASE WHEN a IS NOT NULL THEN a ELSE b END` — it only ever tests for NULL. `CASE` tests any condition and can return anything.

**Q: Does `CASE` evaluate every branch?**

**A:** No — it short-circuits at the first TRUE `WHEN`, which is why you can safely guard a division: `CASE WHEN n = 0 THEN NULL ELSE total / n END`. (Some planners may still evaluate eagerly in rare cases, so `NULLIF` remains the robust guard.)

**Q: How would you label customers into tiers in SQL?**

**A:** A `CASE` over the metric, ordered narrowest first, with an explicit `ELSE`. If the thresholds are data-driven rather than fixed, use `NTILE` or percentiles from chapter 24 instead of hard-coding them.

### Cheat Sheet: Revise this in 60 seconds

- **Searched CASE** — `CASE WHEN cond THEN v ... ELSE v END`
- **Simple CASE** — `CASE expr WHEN val THEN v ... END` — equality only
- **First match wins** — order conditions narrow → wide
- **No ELSE** — returns NULL — almost always write one
- **Conditional count** — `SUM(CASE WHEN c THEN 1 ELSE 0 END)`
- **Same, standard** — `COUNT(*) FILTER (WHERE c)`
- **Rate** — `100.0 * SUM(CASE...) / COUNT(*)`
- **CAST truncates** — `CAST(3.99 AS INTEGER)` = 3; use `ROUND` to round
- **All branches** — must return the same type
- **Custom sort** — `ORDER BY CASE col WHEN ... THEN 1 ... END`

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

For a price of exactly 1000 it would be **NULL** — neither branch matches and there is no `ELSE`. (For 1299 it is 'high'.) Boundary values are where missing `ELSE` branches bite.

<sub><b>Result</b></sub>

```text
┌──────┐
│ band │
├──────┤
│ high │
└──────┘
(1 row)
```

</details>

<details><summary><b>Q2</b> answer</summary>

`COUNT(CASE WHEN rating >= 4 THEN 1 END)` — no ELSE, so non-matches are NULL and skipped. `COUNT(*) FILTER (WHERE rating >= 4)` — the standard form, available in PostgreSQL and modern SQLite.

</details>

<details><summary><b>Q3</b> answer</summary>

```sql
SELECT   category,
         COUNT(*) AS n,
         SUM(CASE WHEN price > 1000 THEN 1 ELSE 0 END) AS expensive,
         ROUND(100.0 * SUM(CASE WHEN price > 1000 THEN 1 ELSE 0 END)
               / COUNT(*), 1) AS pct_expensive
FROM     products
GROUP BY category
ORDER BY pct_expensive DESC;
```

<sub><b>Result</b></sub>

```text
┌─────────────┬───┬───────────┬───────────────┐
│ category    │ n │ expensive │ pct_expensive │
├─────────────┼───┼───────────┼───────────────┤
│ electronics │ 3 │         3 │           100 │
│ home        │ 3 │         2 │          66.7 │
│ toys        │ 2 │         1 │            50 │
│ sports      │ 3 │         1 │          33.3 │
│ books       │ 3 │         1 │          33.3 │
└─────────────┴───┴───────────┴───────────────┘
(5 rows)
```

</details>

<details><summary><b>Q4</b> answer</summary>

Casting to an integer **truncates** towards zero — it drops the fractional part. `ROUND` applies normal rounding. For money, decide which you need and say it explicitly.

</details>

---

[← 4 ORDER BY, LIMIT and Paging](04-order-by-limit-and-paging.md) · [Contents](../README.md) · [6 String Functions →](06-string-functions.md)
