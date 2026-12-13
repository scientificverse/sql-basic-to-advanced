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
+-----------------------------+---------+------------+
| name                        | price   | price_band |
+-----------------------------+---------+------------+
| Noise Cancelling Headphones | 7999.00 | premium    |
| Mechanical Keyboard         | 4599.00 | mid-range  |
| USB-C Hub                   | 1899.00 | mid-range  |
| Cotton Bedsheet             | 1799.00 | mid-range  |
| Building Blocks             | 1499.00 | mid-range  |
| Desk Lamp                   | 1299.00 | mid-range  |
| Deep Learning               | 1250.00 | mid-range  |
| Yoga Mat                    | 1199.00 | mid-range  |
| Resistance Bands            |  899.00 | budget     |
| Wooden Puzzle               |  699.00 | budget     |
| Water Bottle                |  699.00 | budget     |
| Clean Code                  |  450.00 | budget     |
| SQL Puzzles                 |  399.00 | budget     |
| Ceramic Mug                 |  349.00 | budget     |
+-----------------------------+---------+------------+
14 rows in set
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
+-----------+-------------------+-------------------+
| status    | no_else           | with_else         |
+-----------+-------------------+-------------------+
| cancelled | NULL              | excluded          |
| completed | counts as revenue | counts as revenue |
| pending   | NULL              | excluded          |
| returned  | NULL              | excluded          |
+-----------+-------------------+-------------------+
4 rows in set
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
+------------+-----------+---------+-----------+----------+
| all_orders | completed | pending | cancelled | returned |
+------------+-----------+---------+-----------+----------+
|         60 |        44 |       8 |         3 |        5 |
+------------+-----------+---------+-----------+----------+
1 row in set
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
+-----------+----+
| status    | n  |
+-----------+----+
| completed | 44 |
| pending   |  8 |
| returned  |  5 |
| cancelled |  3 |
+-----------+----+
4 rows in set
```

Same facts, different shape. The `CASE` version is what you want when the categories are fixed and you need them side by side — a monthly report, a funnel, a confusion matrix. Chapter 9 turns this into full pivot tables.

### Two equivalent styles

| Style | Written | Notes |
|---|---|---|
| `SUM(CASE ... THEN 1 ELSE 0 END)` | counts matching rows | Works everywhere. The safest default. |
| `COUNT(CASE WHEN ... THEN 1 END)` | counts matching rows | No `ELSE`, so non-matches are NULL and `COUNT` skips them. Clever, slightly less obvious. |
| `COUNT(*) FILTER (WHERE ...)` | counts matching rows | The SQL-standard form, in PostgreSQL and SQLite — **not in MySQL**. |

**Three ways to write the same count in MySQL**

```sql
SELECT SUM(CASE WHEN status = 'completed' THEN 1 ELSE 0 END) AS with_sum_case,
       COUNT(CASE WHEN status = 'completed' THEN 1 END)      AS with_count_case,
       SUM(status = 'completed')                             AS mysql_shortcut
FROM   orders;
```

<sub><b>Result</b></sub>

```text
+---------------+-----------------+----------------+
| with_sum_case | with_count_case | mysql_shortcut |
+---------------+-----------------+----------------+
|            44 |              44 |             44 |
+---------------+-----------------+----------------+
1 row in set
```

The third is a MySQL idiom worth recognising: a comparison *is* a number in MySQL (TRUE = 1, FALSE = 0), so `SUM(condition)` counts the rows where it is true. It is short and common in MySQL code, and it does not work in PostgreSQL — use the `CASE` form when portability matters.

**FILTER is standard SQL, but MySQL does not have it**

```sql
SELECT COUNT(*) FILTER (WHERE status = 'completed') AS with_filter FROM orders;
```

<sub><b>Result</b></sub>

```text
ERROR 1064: You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near '(WHERE status = 'completed') AS with_filter FROM orders' at line 1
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
+---------+--------+---------------------+
| channel | orders | completion_rate_pct |
+---------+--------+---------------------+
| mobile  |     26 |                80.8 |
| web     |     33 |                69.7 |
| store   |      1 |                 0.0 |
+---------+--------+---------------------+
3 rows in set
```

## 3. CAST and type conversion

`CAST(value AS type)` converts explicitly. Most engines also convert *implicitly* when they feel they must, and that is where surprises come from.

**Explicit conversion in MySQL**

```sql
SELECT CAST('42' AS SIGNED)       AS text_to_int,
       CAST(3.99 AS SIGNED)       AS cast_rounds,
       TRUNCATE(3.99, 0)          AS truncate_cuts,
       7 / 2                      AS slash_keeps_decimals,
       7 DIV 2                    AS div_is_integer,
       CAST('2024-03-05' AS DATE) AS text_to_date,
       CAST(order_id AS CHAR)     AS number_to_text
FROM   orders
LIMIT  1;
```

<sub><b>Result</b></sub>

```text
+------------+------------+------------+------------+------------+------------+------------+
| text_to_int | cast_rounds | truncate_cuts | slash_keeps_decimals | div_is_integer | text_to_date | number_to_text |
+------------+------------+------------+------------+------------+------------+------------+
|         42 |          4 |          3 |     3.5000 |          3 | 2024-03-05 | 1035       |
+------------+------------+------------+------------+------------+------------+------------+
1 row in set
```

- MySQL's integer types for `CAST` are `SIGNED` and `UNSIGNED` — `CAST(x AS INTEGER)` and `CAST(x AS INT)` are syntax errors. Text is `CHAR`, not `TEXT`.
- `CAST(3.99 AS SIGNED)` is **4**: MySQL **rounds** when it casts a decimal to an integer. PostgreSQL rounds too; SQLite and SQL Server **truncate** to 3. Use `ROUND` or `TRUNCATE` and say which you mean.
- `7 / 2` is **3.5000** — MySQL's `/` always keeps the decimals. `DIV` is integer division.

**Bad input: no error, a number, and a warning**

```sql
SELECT CAST('abc' AS SIGNED) AS nonsense, CAST('12abc' AS SIGNED) AS half_nonsense;
```

<sub><b>Result</b></sub>

```text
+----------+---------------+
| nonsense | half_nonsense |
+----------+---------------+
|        0 |            12 |
+----------+---------------+
1 row in set
Warning (Code 1292): Truncated incorrect INTEGER value: 'abc'
Warning (Code 1292): Truncated incorrect INTEGER value: '12abc'
```

MySQL does not refuse to convert `'abc'`; it returns 0 and warns, and `'12abc'` becomes 12. In PostgreSQL both are errors. That leniency is convenient and dangerous in equal measure: a cleaning query can turn junk into plausible-looking numbers. Check the warnings, or validate with a pattern first: `WHERE x REGEXP '^[0-9]+$'`.

| Task | MySQL | PostgreSQL | SQLite |
|---|---|---|---|
| Cast to integer | `CAST(x AS SIGNED)` | `CAST(x AS int)` or `x::int` | `CAST(x AS INTEGER)` |
| 3.99 to integer | `4 (rounds)` | `4 (rounds)` | `3 (truncates)` |
| Text to date | `STR_TO_DATE(x, '%d/%m/%Y')` | `x::date` | `date(x)` |
| Bad input | `0 + warning` | `error` | `0` |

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
+-----------------------------+-------------+---------+
| name                        | category    | price   |
+-----------------------------+-------------+---------+
| Noise Cancelling Headphones | electronics | 7999.00 |
| Mechanical Keyboard         | electronics | 4599.00 |
| USB-C Hub                   | electronics | 1899.00 |
| Deep Learning               | books       | 1250.00 |
| Clean Code                  | books       |  450.00 |
| SQL Puzzles                 | books       |  399.00 |
+-----------------------------+-------------+---------+
6 rows in set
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
+----+
| n  |
+----+
| 11 |
+----+
1 row in set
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
Query OK, 5 rows affected

+------------+-----------------------------+-------------+---------+
| product_id | name                        | category    | price   |
+------------+-----------------------------+-------------+---------+
|          1 | Clean Code                  | books       |  472.50 |
|          4 | Noise Cancelling Headphones | electronics | 7999.00 |
|         10 | Wooden Puzzle               | toys        |  768.90 |
+------------+-----------------------------+-------------+---------+
3 rows in set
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

Without `ELSE` the non-matching rows become NULL. For `SUM` that is harmless (NULLs are skipped); inside `CONCAT`, `AVG` or a comparison it quietly changes the answer.

#### ✗ Mixing types in the branches

**Wrong**

```sql
CASE WHEN x THEN 'none'
     ELSE 0 END
```

**Right**

```sql
CASE WHEN x THEN '0'
     ELSE CAST(amount AS CHAR) END
```

Every branch of a `CASE` should return the same type. PostgreSQL refuses; MySQL silently converts the whole column to text, which then sorts as text: `'10'` before `'9'`.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `MEDIUM` What does this return for a product priced exactly 1000?

```sql
SELECT CASE WHEN price > 1000 THEN 'high'
            WHEN price < 1000 THEN 'low'
       END AS band
FROM products WHERE price = 1299;
```

**Q2.** `EASY` Rewrite `SUM(CASE WHEN rating >= 4 THEN 1 ELSE 0 END)` using `COUNT`, and with MySQL's shortcut.

**Q3.** `CODE` Write one query returning, per product category: total products, how many cost over 1000, and that as a percentage.

**Q4.** `MEDIUM` What do these return in MySQL?

```sql
SELECT CAST(2.5 AS SIGNED) AS a, TRUNCATE(2.99, 0) AS b, ROUND(2.5) AS c, FLOOR(-2.5) AS d;
```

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
- **MySQL shortcut** — `SUM(condition)` — TRUE is 1; no `FILTER` in MySQL
- **Rate** — `100.0 * SUM(CASE...) / COUNT(*)`
- **CAST in MySQL** — `AS SIGNED` / `CHAR` / `DATE`; `CAST(3.99 AS SIGNED)` = 4 (rounds)
- **All branches** — must return the same type
- **Custom sort** — `ORDER BY CASE col WHEN ... THEN 1 ... END`

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

For a price of exactly 1000 it would be **NULL** — neither branch matches and there is no `ELSE`. (For 1299 it is 'high'.) Boundary values are where missing `ELSE` branches bite.

<sub><b>Result</b></sub>

```text
+------+
| band |
+------+
| high |
+------+
1 row in set
```

</details>

<details><summary><b>Q2</b> answer</summary>

`COUNT(CASE WHEN rating >= 4 THEN 1 END)` — no ELSE, so non-matches are NULL and skipped. `FILTER` does not exist in MySQL; the MySQL shortcut is `SUM(rating >= 4)`. In PostgreSQL you would write `COUNT(*) FILTER (WHERE rating >= 4)`.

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
+-------------+---+-----------+---------------+
| category    | n | expensive | pct_expensive |
+-------------+---+-----------+---------------+
| electronics | 3 |         3 |         100.0 |
| home        | 3 |         2 |          66.7 |
| toys        | 2 |         1 |          50.0 |
| books       | 3 |         1 |          33.3 |
| sports      | 3 |         1 |          33.3 |
+-------------+---+-----------+---------------+
5 rows in set
```

</details>

<details><summary><b>Q4</b> answer</summary>

3, 2, 3 and −3. MySQL's cast rounds half away from zero; `TRUNCATE(x, 0)` cuts the decimals off; `FLOOR` always goes **down**, so −2.5 becomes −3. Decide which one your business rule needs and write it explicitly.

<sub><b>Result</b></sub>

```text
+---+---+---+----+
| a | b | c | d  |
+---+---+---+----+
| 3 | 2 | 3 | -3 |
+---+---+---+----+
1 row in set
```

</details>

---

[← 4 ORDER BY, LIMIT and Paging](04-order-by-limit-and-paging.md) · [Contents](../README.md) · [6 String Functions →](06-string-functions.md)
