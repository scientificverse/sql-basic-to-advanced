# 3 Working with NULL

<sub>Level 1 · Reading One Table · [Contents](../README.md)</sub>

Chapter 0.3 explained what NULL *is*. This chapter is the working manual: how to filter it, replace it, sort it, count it, and how to find the NULL that is quietly ruining a report.

**In this chapter you will learn**

- Filtering NULL correctly, including the `NOT IN` trap
- `COALESCE`, `NULLIF`, `IFNULL` — giving NULL a value
- How NULL behaves in aggregates, `GROUP BY`, `ORDER BY` and `DISTINCT`
- A one-query data-quality check for any table

## 1. Finding and filtering NULLs

**Every row in customers with something missing**

```sql
SELECT customer_id, name, email, city, segment
FROM   customers
WHERE  email IS NULL
   OR  city IS NULL
   OR  segment IS NULL
ORDER  BY customer_id;
```

<sub><b>Result</b></sub>

```text
+-------------+--------------+------------------+---------+----------+
| customer_id | name         | email            | city    | segment  |
+-------------+--------------+------------------+---------+----------+
|           4 | Divya Menon  | NULL             | Kochi   | consumer |
|           9 | Ivan Petrov  | ivan@example.com | NULL    | consumer |
|          14 | Nadia Haddad | NULL             | Cairo   | consumer |
|          15 | Omar Yusuf   | omar@example.com | Nairobi | NULL     |
|          20 | Tara Devi    | tara@example.com | Jaipur  | NULL     |
+-------------+--------------+------------------+---------+----------+
5 rows in set
```

Three different stories in one result: no email on file, a city never captured, a segment not yet assigned. The database does not know the difference — which is why a `NOT NULL` constraint plus a sensible default is worth so much (chapter 25).

**The data-quality query — run this on every new table you meet**

```sql
SELECT COUNT(*)                                        AS rows_total,
       SUM(CASE WHEN email   IS NULL THEN 1 ELSE 0 END) AS missing_email,
       SUM(CASE WHEN city    IS NULL THEN 1 ELSE 0 END) AS missing_city,
       SUM(CASE WHEN segment IS NULL THEN 1 ELSE 0 END) AS missing_segment,
       ROUND(100.0 * SUM(CASE WHEN city IS NULL THEN 1 ELSE 0 END) / COUNT(*), 1) AS pct_city_missing
FROM   customers;
```

<sub><b>Result</b></sub>

```text
+------------+---------------+--------------+-----------------+------------------+
| rows_total | missing_email | missing_city | missing_segment | pct_city_missing |
+------------+---------------+--------------+-----------------+------------------+
|         20 |             2 |            1 |               2 |              5.0 |
+------------+---------------+--------------+-----------------+------------------+
1 row in set
```

> [!TIP]
> Memorise that shape. `SUM(CASE WHEN condition THEN 1 ELSE 0 END)` is **conditional counting**, and it is the single most reusable pattern in analytics SQL. Chapter 9 generalises it into pivot tables.

## 2. The complement trap

Here is the bug that breaks reports. Filter a column one way, filter it the opposite way, and the two halves do not add up to the whole.

**The halves do not add up**

```sql
SELECT (SELECT COUNT(*) FROM customers)                          AS total,
       (SELECT COUNT(*) FROM customers WHERE segment = 'consumer')     AS consumer,
       (SELECT COUNT(*) FROM customers WHERE segment <> 'consumer')    AS not_consumer,
       (SELECT COUNT(*) FROM customers WHERE segment = 'consumer')
     + (SELECT COUNT(*) FROM customers WHERE segment <> 'consumer')    AS the_two_halves;
```

<sub><b>Result</b></sub>

```text
+-------+----------+--------------+----------------+
| total | consumer | not_consumer | the_two_halves |
+-------+----------+--------------+----------------+
|    20 |       12 |            6 |             18 |
+-------+----------+--------------+----------------+
1 row in set
```

<p align="center"><img src="../images/03-working-with-null-1.png" alt="The two NULL rows answer UNKNOWN to both questions, so WHERE drops them from both results. They are not missing from the" width="723"></p>

<sub>The two NULL rows answer UNKNOWN to both questions, so `WHERE` drops them from both results. They are not missing from the data; they are missing from the *report*.</sub>

### Three ways to fix it

**1. Say what you mean about NULL**

```sql
SELECT COUNT(*) AS not_consumer_including_unknown
FROM   customers
WHERE  segment <> 'consumer' OR segment IS NULL;
```

<sub><b>Result</b></sub>

```text
+--------------------------------+
| not_consumer_including_unknown |
+--------------------------------+
|                              8 |
+--------------------------------+
1 row in set
```

**2. Replace NULL first, then compare**

```sql
SELECT COUNT(*) AS not_consumer_coalesced
FROM   customers
WHERE  COALESCE(segment, 'unknown') <> 'consumer';
```

<sub><b>Result</b></sub>

```text
+------------------------+
| not_consumer_coalesced |
+------------------------+
|                      8 |
+------------------------+
1 row in set
```

**3. Best: report the unknowns as their own group**

```sql
SELECT   COALESCE(segment, '(not set)') AS segment,
         COUNT(*) AS n
FROM     customers
GROUP BY COALESCE(segment, '(not set)')
ORDER BY n DESC;
```

<sub><b>Result</b></sub>

```text
+-----------+----+
| segment   | n  |
+-----------+----+
| consumer  | 12 |
| business  |  6 |
| (not set) |  2 |
+-----------+----+
3 rows in set
```

> [!IMPORTANT]
> A report that silently drops rows is worse than a report that shows an *unknown* bucket. Make the missing data visible — then someone can go and fix it.

## 3. COALESCE, NULLIF and friends

| Function | Returns | Use it for |
|---|---|---|
| `COALESCE(a, b, c, ...)` | the first argument that is not NULL | defaults, fallbacks, the standard tool |
| `IFNULL(a, b)` | same as `COALESCE` with two arguments | MySQL (and SQLite) — prefer the standard `COALESCE` |
| `NVL(a, b)` | same thing | Oracle |
| `NULLIF(a, b)` | NULL if `a = b`, otherwise `a` | turning a sentinel into NULL; **guarding division by zero** |

```sql
SELECT COALESCE(NULL, NULL, 'third', 'fourth') AS first_non_null,
       COALESCE(city, country, 'unknown')      AS best_location,
       NULLIF(segment, 'consumer')             AS segment_unless_consumer
FROM   customers
WHERE  customer_id IN (1, 9, 15)
ORDER  BY customer_id;
```

<sub><b>Result</b></sub>

```text
+----------------+---------------+-------------------------+
| first_non_null | best_location | segment_unless_consumer |
+----------------+---------------+-------------------------+
| third          | Chennai       | NULL                    |
| third          | Russia        | NULL                    |
| third          | Nairobi       | NULL                    |
+----------------+---------------+-------------------------+
3 rows in set
```

### `NULLIF` as a division-by-zero guard

In a MySQL `SELECT`, dividing by zero returns NULL **with a warning**; in an `INSERT` or `UPDATE` under strict mode it is an **error**, and in PostgreSQL and SQL Server it is always an error. `NULLIF(denominator, 0)` turns the zero into NULL first, so the result is a quiet, deliberate NULL on every engine.

**MySQL answers NULL — and warns**

```sql
SELECT 10 / 0 AS unguarded, 10 / NULLIF(0, 0) AS guarded;
```

<sub><b>Result</b></sub>

```text
+-----------+---------+
| unguarded | guarded |
+-----------+---------+
| NULL      | NULL    |
+-----------+---------+
1 row in set
Warning (Code 1365): Division by 0
```

**The safe-division pattern you will reuse constantly**

```sql
SELECT   category,
         SUM(price) AS revenue_if_one_each,
         COUNT(*)   AS n,
         ROUND(SUM(price) / NULLIF(COUNT(*), 0), 2) AS safe_average
FROM     products
GROUP BY category
ORDER BY category;
```

<sub><b>Result</b></sub>

```text
+-------------+---------------------+---+--------------+
| category    | revenue_if_one_each | n | safe_average |
+-------------+---------------------+---+--------------+
| books       |             2099.00 | 3 |       699.67 |
| electronics |            14497.00 | 3 |      4832.33 |
| home        |             3447.00 | 3 |      1149.00 |
| sports      |             2797.00 | 3 |       932.33 |
| toys        |             2198.00 | 2 |      1099.00 |
+-------------+---------------------+---+--------------+
5 rows in set
```

## 4. NULL in the rest of SQL

| Clause | What NULL does there |
|---|---|
| `WHERE` | UNKNOWN is dropped, exactly like FALSE. |
| `GROUP BY` | **All NULLs form one group.** Here NULL is treated as equal to NULL. |
| `DISTINCT` | Same — all NULLs collapse to a single row. |
| `ORDER BY` | NULLs sort together, first or last depending on the engine. |
| `SUM`, `AVG`, `MIN`, `MAX` | Ignored. `AVG` divides by the count of *non-NULL* values. |
| `COUNT(*)` | Counts the row anyway. `COUNT(col)` does not. |
| `UNIQUE` constraint | Usually allows many NULLs (two unknowns are not duplicates). |
| Joins | `ON a.x = b.x` never matches NULL to NULL. Hence `LEFT JOIN` (chapter 12). |

> [!NOTE]
> Notice the inconsistency, because interviewers love it: `GROUP BY` and `DISTINCT` treat two NULLs as *the same*, while `=` and `JOIN ... ON` treat them as *not equal*. Both behaviours are in the standard. Grouping asks "is this the same bucket?"; `=` asks "are these two known values equal?".

**GROUP BY puts all the NULL cities in one bucket**

```sql
SELECT   COALESCE(city, '** NULL **') AS city, COUNT(*) AS n
FROM     customers
GROUP BY city
ORDER BY n DESC, city
LIMIT    6;
```

<sub><b>Result</b></sub>

```text
+------------+---+
| city       | n |
+------------+---+
| Chennai    | 3 |
| ** NULL ** | 1 |
| Berlin     | 1 |
| Cairo      | 1 |
| Delhi      | 1 |
| Dubai      | 1 |
+------------+---+
6 rows in set
Warning (Code 1052): Column 'city' in group statement is ambiguous
```

### Sorting NULLs where you want them

| Task | MySQL | PostgreSQL | SQLite |
|---|---|---|---|
| NULLs last | `ORDER BY x IS NULL, x` | `ORDER BY x NULLS LAST` | `ORDER BY x IS NULL, x` |
| NULLs first | `ORDER BY x IS NOT NULL, x` | `ORDER BY x NULLS FIRST` | `ORDER BY x IS NOT NULL, x` |
| Default ASC | `NULLs first` | `NULLs last` | `NULLs first` |

**Portable "NULLs last": sort by the test first**

```sql
SELECT customer_id, name, city
FROM   customers
ORDER  BY city IS NULL,   -- 0 (known) sorts before 1 (NULL)
          city
LIMIT  5;
```

<sub><b>Result</b></sub>

```text
+-------------+--------------+---------+
| customer_id | name         | city    |
+-------------+--------------+---------+
|          12 | Lena Fischer | Berlin  |
|          14 | Nadia Haddad | Cairo   |
|           1 | Anushka Rao  | Chennai |
|           7 | Gopal Iyer   | Chennai |
|          16 | Priya Nair   | Chennai |
+-------------+--------------+---------+
5 rows in set
```

#### ✗ Averaging with NULLs and expecting zeros

**Wrong**

```sql
SELECT AVG(rating)
FROM   reviews;
```

**Right**

```sql
SELECT AVG(rating)              AS rated_avg,
       AVG(COALESCE(rating, 0)) AS null_as_0,
       COUNT(*) - COUNT(rating)  AS unrated
FROM   reviews;
```

`AVG` divides by the number of *rated* reviews. If you meant "unrated counts as zero" you must say so — and you probably did not mean it. Always report the unrated count beside it.

#### ✗ Using `=` to compare two nullable columns

**Wrong**

```sql
WHERE a.city = b.city
```

**Right**

```sql
WHERE a.city = b.city
   OR (a.city IS NULL
   AND b.city IS NULL)
```

Two unknown cities do not match. MySQL has a tidy NULL-safe equals for this: `a.city <=> b.city` is TRUE when both are NULL (PostgreSQL: `IS NOT DISTINCT FROM`).

#### ✗ Letting NULL into a concatenated key

**Wrong**

```sql
SELECT CONCAT(city, '|', segment)
       AS group_key
FROM customers;
```

**Right**

```sql
SELECT CONCAT(COALESCE(city, '~'), '|',
       COALESCE(segment, '~'))
       AS group_key
FROM customers;
```

One NULL makes the whole key NULL, so unrelated rows collapse into a single mystery group.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `EASY` What do these two return on `reviews`?

```sql
SELECT COUNT(*) AS a, COUNT(rating) AS b, COUNT(DISTINCT rating) AS c FROM reviews;
```

**Q2.** `MEDIUM` Will `SELECT * FROM orders WHERE ship_city NOT IN ('Chennai', 'London')` return the orders with a NULL `ship_city`?

**Q3.** `CODE` Write a query returning, for every column of `orders`, how many rows are NULL in it.

**Q4.** `EASY` `NULLIF(0, 0)` returns what? And `NULLIF(5, 0)`?

### Interview Corner: What interviewers ask

**Q: How do you count NULLs in a column?**

**A:** `COUNT(*) - COUNT(col)`, or `SUM(CASE WHEN col IS NULL THEN 1 ELSE 0 END)`, or `COUNT(*) FILTER (WHERE col IS NULL)` in PostgreSQL (MySQL has no `FILTER`).

**Q: Does `GROUP BY` create a group for NULL?**

**A:** Yes — one group containing all the NULLs. This is inconsistent with `=`, which never matches NULL to NULL, and it is a favourite interview question.

**Q: How do you make sure a report's categories add up to the total?**

**A:** Never rely on a condition and its negation. Either add an explicit `OR col IS NULL` branch, or `COALESCE` the column into a visible 'unknown' bucket and group by that — then the buckets sum to `COUNT(*)` by construction.

**Q: What does `COALESCE` cost?**

**A:** Almost nothing per row, but wrapping an indexed column in it makes the predicate non-sargable. Prefer `col IS NULL OR col <> x` in a `WHERE` on a large indexed column, and keep `COALESCE` for the `SELECT` and `GROUP BY` lists.

### Cheat Sheet: Revise this in 60 seconds

- **Test** — `IS NULL` / `IS NOT NULL` only
- **Default** — `COALESCE(col, fallback)` — first non-NULL wins
- **Safe divide** — `a / NULLIF(b, 0)`
- **Count NULLs** — `COUNT(*) - COUNT(col)`
- **Conditional count** — `SUM(CASE WHEN cond THEN 1 ELSE 0 END)`
- **GROUP BY / DISTINCT** — all NULLs = one group
- **`=` and JOIN ON** — NULL never matches NULL
- **Aggregates** — skip NULL; `AVG` divides by non-NULL count
- **NULLs last** — `ORDER BY x IS NULL, x` (MySQL has no `NULLS LAST`)
- **Halves don't add up?** — a NULL is hiding in your filter

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

`a` = every review row. `b` = only the rated ones — the difference is the number of NULL ratings. `c` = how many different rating values appear, NULL not counted.

<sub><b>Result</b></sub>

```text
+----+----+---+
| a  | b  | c |
+----+----+---+
| 44 | 42 | 5 |
+----+----+---+
1 row in set
```

</details>

<details><summary><b>Q2</b> answer</summary>

No. `NULL NOT IN (...)` is UNKNOWN, so those rows are dropped. Add `OR ship_city IS NULL` if you want them.

</details>

<details><summary><b>Q3</b> answer</summary>

A quick profile of a table you have never seen. The same shape works on any table; chapter 33 turns it into a reusable data-quality check.

```sql
SELECT COUNT(*) AS rows_total,
       COUNT(*) - COUNT(customer_id) AS null_customer_id,
       COUNT(*) - COUNT(order_date)  AS null_order_date,
       COUNT(*) - COUNT(status)      AS null_status,
       COUNT(*) - COUNT(channel)     AS null_channel,
       COUNT(*) - COUNT(ship_city)   AS null_ship_city
FROM   orders;
```

<sub><b>Result</b></sub>

```text
+------------+---------------+---------------+-------------+--------------+----------------+
| rows_total | null_customer_id | null_order_date | null_status | null_channel | null_ship_city |
+------------+---------------+---------------+-------------+--------------+----------------+
|         60 |             0 |             0 |           0 |            0 |              8 |
+------------+---------------+---------------+-------------+--------------+----------------+
1 row in set
```

</details>

<details><summary><b>Q4</b> answer</summary>

NULL, and 5. `NULLIF(a, b)` gives NULL when the two are equal and `a` otherwise — which is why `x / NULLIF(y, 0)` never divides by zero.

</details>

---

[← 2 WHERE: Choosing Rows](02-where-choosing-rows.md) · [Contents](../README.md) · [4 ORDER BY, LIMIT and Paging →](04-order-by-limit-and-paging.md)
