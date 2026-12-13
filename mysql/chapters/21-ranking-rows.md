# 21 Ranking Rows

<sub>Level 5 · Window Functions · [Contents](../README.md)</sub>

"Top 3 per category", "the second highest salary", "deciles of spend" — all ranking questions, all one line of SQL, and all with a tie-handling decision you must make consciously.

**In this chapter you will learn**

- `ROW_NUMBER`, `RANK`, `DENSE_RANK` — identical until there is a tie
- `NTILE` for quartiles, deciles and percentile buckets
- `PERCENT_RANK` and `CUME_DIST`
- The second-highest-salary question, three ways

## 1. Three ranking functions, one difference

**Watch rows 6 and 7 — two people earn exactly 160,000**

```sql
SELECT name, dept, salary,
       ROW_NUMBER() OVER (ORDER BY salary DESC) AS row_num,
       RANK()       OVER (ORDER BY salary DESC) AS rnk,
       DENSE_RANK() OVER (ORDER BY salary DESC) AS dense_rnk
FROM   employees
ORDER  BY salary DESC;
```

<sub><b>Result</b></sub>

```text
+---------------+-------------+--------+---------+-----+-----------+
| name          | dept        | salary | row_num | rnk | dense_rnk |
+---------------+-------------+--------+---------+-----+-----------+
| Vikram Desai  | Executive   | 420000 |       1 |   1 |         1 |
| Sandra Fox    | Engineering | 300000 |       2 |   2 |         2 |
| Rahul Verma   | Sales       | 290000 |       3 |   3 |         3 |
| Mei Lin       | Engineering | 210000 |       4 |   4 |         4 |
| Tom Becker    | Engineering | 205000 |       5 |   5 |         5 |
| Elif Demir    | Sales       | 180000 |       6 |   6 |         6 |
| Anika Roy     | Engineering | 160000 |       7 |   7 |         7 |
| Ben Adeyemi   | Engineering | 160000 |       8 |   7 |         7 |
| Carla Gomez   | Engineering | 140000 |       9 |   9 |         8 |
| Deepak Menon  | Engineering | 135000 |      10 |  10 |         9 |
| Frank Mueller | Sales       | 120000 |      11 |  11 |        10 |
| Grace Mwangi  | Sales       | 118000 |      12 |  12 |        11 |
| Hiro Tanaka   | Sales       |  95000 |      13 |  13 |        12 |
+---------------+-------------+--------+---------+-----+-----------+
13 rows in set
```

> [!WARNING]
> Why `rnk` and not `rank`? In MySQL 8 the window-function names — `RANK`, `ROW_NUMBER`, `DENSE_RANK`, `LAG`, `LEAD` and the rest — are **reserved words**, so `AS rank` is a syntax error (MySQL 5.7 allowed it, so old code breaks on upgrade). Pick another name, or quote it with backticks: ``AS `rank` ``.

**A reserved word as an alias**

```sql
SELECT name, RANK() OVER (ORDER BY salary DESC) AS rank FROM employees;
```

<sub><b>Result</b></sub>

```text
ERROR 1064: You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'rank FROM employees' at line 1
```

<p align="center"><img src="../images/21-ranking-rows-1.png" alt="The tie at 160,000: ROW_NUMBER gives 6 and 7 arbitrarily; RANK gives both 6 and then skips to 8; DENSE_RANK gives both 6" width="723"></p>

<sub>The tie at 160,000: ROW_NUMBER gives 6 and 7 arbitrarily; RANK gives both 6 and then **skips to 8**; DENSE_RANK gives both 6 and continues at 7.</sub>

| Function | On a tie | Next value after a 2-way tie at rank 6 | Use it for |
|---|---|---|---|
| `ROW_NUMBER()` | breaks it arbitrarily | 7 | deduplication, picking exactly one row |
| `RANK()` | same rank, then a gap | 8 | competition ranking — "joint 6th" |
| `DENSE_RANK()` | same rank, no gap | 7 | "how many distinct levels above me?" |

> [!WARNING]
> `ROW_NUMBER` with a non-unique `ORDER BY` is **non-deterministic** — the two tied rows can swap places between runs. If you use it to pick "the one row to keep", always add a tiebreaker: `ORDER BY salary DESC, employee_id`.

**Ranking restarts inside each partition**

```sql
SELECT name, dept, salary,
       ROW_NUMBER() OVER (PARTITION BY dept ORDER BY salary DESC, employee_id) AS rn_in_dept,
       RANK()       OVER (PARTITION BY dept ORDER BY salary DESC)              AS rank_in_dept
FROM   employees
ORDER  BY dept, rn_in_dept;
```

<sub><b>Result</b></sub>

```text
+---------------+-------------+--------+------------+--------------+
| name          | dept        | salary | rn_in_dept | rank_in_dept |
+---------------+-------------+--------+------------+--------------+
| Sandra Fox    | Engineering | 300000 |          1 |            1 |
| Mei Lin       | Engineering | 210000 |          2 |            2 |
| Tom Becker    | Engineering | 205000 |          3 |            3 |
| Anika Roy     | Engineering | 160000 |          4 |            4 |
| Ben Adeyemi   | Engineering | 160000 |          5 |            4 |
| Carla Gomez   | Engineering | 140000 |          6 |            6 |
| Deepak Menon  | Engineering | 135000 |          7 |            7 |
| Vikram Desai  | Executive   | 420000 |          1 |            1 |
| Rahul Verma   | Sales       | 290000 |          1 |            1 |
| Elif Demir    | Sales       | 180000 |          2 |            2 |
| Frank Mueller | Sales       | 120000 |          3 |            3 |
| Grace Mwangi  | Sales       | 118000 |          4 |            4 |
| Hiro Tanaka   | Sales       |  95000 |          5 |            5 |
+---------------+-------------+--------+------------+--------------+
13 rows in set
```

<p align="center"><img src="../images/21-ranking-rows-2.png" alt="PARTITION BY dept makes the ranking start again at 1 in each department." width="723"></p>

<sub>`PARTITION BY dept` makes the ranking start again at 1 in each department.</sub>

## 2. The classic: Nth highest

"Find the second-highest salary" is probably the most-asked SQL interview question. There are three good answers and the differences are the point.

**1. DENSE_RANK — handles ties the way most people mean**

```sql
WITH r AS (
    SELECT name, salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM   employees
)
SELECT name, salary FROM r WHERE rnk = 2;
```

<sub><b>Result</b></sub>

```text
+------------+--------+
| name       | salary |
+------------+--------+
| Sandra Fox | 300000 |
+------------+--------+
1 row in set
```

**2. DISTINCT + OFFSET — no window functions needed**

```sql
SELECT DISTINCT salary
FROM   employees
ORDER  BY salary DESC
LIMIT  1 OFFSET 1;
```

<sub><b>Result</b></sub>

```text
+--------+
| salary |
+--------+
| 300000 |
+--------+
1 row in set
```

**3. The subquery answer — works on any engine, however old**

```sql
SELECT MAX(salary) AS second_highest
FROM   employees
WHERE  salary < (SELECT MAX(salary) FROM employees);
```

<sub><b>Result</b></sub>

```text
+----------------+
| second_highest |
+----------------+
|         300000 |
+----------------+
1 row in set
```

> [!IMPORTANT]
> Say which tie rule you want *before* you write it. If three people share the top salary, is the "second highest" the next distinct amount (`DENSE_RANK`), or the 4th person (`ROW_NUMBER`)? The question is usually ambiguous — asking is a better answer than guessing.

## 3. NTILE, PERCENT_RANK and CUME_DIST

**Bucketing and relative position**

```sql
SELECT name, salary,
       NTILE(4)     OVER (ORDER BY salary DESC) AS quartile,
       ROUND(PERCENT_RANK() OVER (ORDER BY salary), 3) AS pct_rank,
       ROUND(CUME_DIST()    OVER (ORDER BY salary), 3) AS cume
FROM   employees
ORDER  BY salary DESC;
```

<sub><b>Result</b></sub>

```text
+---------------+--------+----------+----------+-------+
| name          | salary | quartile | pct_rank | cume  |
+---------------+--------+----------+----------+-------+
| Vikram Desai  | 420000 |        1 |      1.0 |   1.0 |
| Sandra Fox    | 300000 |        1 |    0.917 | 0.923 |
| Rahul Verma   | 290000 |        1 |    0.833 | 0.846 |
| Mei Lin       | 210000 |        1 |     0.75 | 0.769 |
| Tom Becker    | 205000 |        2 |    0.667 | 0.692 |
| Elif Demir    | 180000 |        2 |    0.583 | 0.615 |
| Anika Roy     | 160000 |        2 |    0.417 | 0.538 |
| Ben Adeyemi   | 160000 |        3 |    0.417 | 0.538 |
| Carla Gomez   | 140000 |        3 |    0.333 | 0.385 |
| Deepak Menon  | 135000 |        3 |     0.25 | 0.308 |
| Frank Mueller | 120000 |        4 |    0.167 | 0.231 |
| Grace Mwangi  | 118000 |        4 |    0.083 | 0.154 |
| Hiro Tanaka   |  95000 |        4 |      0.0 | 0.077 |
+---------------+--------+----------+----------+-------+
13 rows in set
```

| Function | Gives | Range |
|---|---|---|
| `NTILE(n)` | which of n equal-sized buckets this row falls in | 1 … n |
| `PERCENT_RANK()` | `(rank - 1) / (total_rows - 1)` — the share strictly below | 0 … 1 |
| `CUME_DIST()` | share of rows at or below this one | > 0 … 1 |

> [!NOTE]
> `NTILE` splits by **row count**, not by value. With 13 employees and `NTILE(4)` the buckets are 4, 3, 3, 3 — and two people on identical salaries can land in different quartiles. When the boundaries must follow the values, compute the cut points yourself with `PERCENT_RANK` or a percentile function.

**A common mistake: NTILE in the same query as GROUP BY**

```sql
SELECT   NTILE(3) OVER (ORDER BY revenue DESC) AS tier,
         COUNT(*)            AS customers,
         ROUND(MIN(revenue)) AS min_revenue,
         ROUND(MAX(revenue)) AS max_revenue
FROM    (SELECT   o.customer_id,
                  SUM(i.quantity * i.unit_price * (1 - i.discount)) AS revenue
         FROM     orders AS o
         JOIN     order_items AS i ON i.order_id = o.order_id
         WHERE    o.status = 'completed'
         GROUP BY o.customer_id) AS t
GROUP BY tier
ORDER BY tier;
```

<sub><b>Result</b></sub>

```text
ERROR 1056: Can't group on 'tier'
```

The window runs *after* grouping, so `NTILE` here would be ranking the already-grouped rows — and `revenue` is no longer available in the way you want. Compute the window first, then group:

**Aggregate → window → aggregate, as three named steps**

```sql
WITH per_customer AS (
    SELECT   o.customer_id,
             SUM(i.quantity * i.unit_price * (1 - i.discount)) AS revenue
    FROM     orders AS o
    JOIN     order_items AS i ON i.order_id = o.order_id
    WHERE    o.status = 'completed'
    GROUP BY o.customer_id
),
tiered AS (
    SELECT customer_id, revenue,
           NTILE(3) OVER (ORDER BY revenue DESC) AS tier
    FROM   per_customer
)
SELECT   tier,
         COUNT(*)                     AS customers,
         ROUND(MIN(revenue), 2)       AS min_revenue,
         ROUND(MAX(revenue), 2)       AS max_revenue
FROM     tiered
GROUP BY tier
ORDER BY tier;
```

<sub><b>Result</b></sub>

```text
+------+-----------+-------------+-------------+
| tier | customers | min_revenue | max_revenue |
+------+-----------+-------------+-------------+
|    1 |         6 |    21631.80 |    42361.70 |
|    2 |         5 |    15036.30 |    19011.20 |
|    3 |         5 |     2599.10 |    10237.10 |
+------+-----------+-------------+-------------+
3 rows in set
```

#### ✗ `ROW_NUMBER` with no tiebreaker

**Wrong**

```sql
ROW_NUMBER() OVER
  (PARTITION BY customer_id
   ORDER BY order_date)
```

**Right**

```sql
ROW_NUMBER() OVER
  (PARTITION BY customer_id
   ORDER BY order_date, order_id)
```

Two orders on the same date can swap between runs, so "the first order" is not stable — and neither is any deduplication built on it.

#### ✗ Using `RANK` where `ROW_NUMBER` was meant

**Wrong**

```sql
WHERE rank = 1   -- to pick one row
```

**Right**

```sql
WHERE rn = 1     -- ROW_NUMBER
```

`RANK() = 1` returns *every* row tied at the top. If you need exactly one row per group, `ROW_NUMBER` is the only one that guarantees it.

#### ✗ Expecting NTILE buckets to be equal in value

**Wrong**

```sql
NTILE(4) OVER (ORDER BY spend)
-- 'top 25% of spend'
```

**Right**

```sql
-- compute the 75th percentile
-- and compare against it
```

`NTILE` makes equal-sized **groups of rows**, not equal shares of the measure. The top quartile by row count may be 80% of the revenue.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `EASY` Three people earn 100, 100 and 90. What does each function give the person on 90?

**Q2.** `CODE` Write a query giving the top 2 most expensive products in each category.

**Q3.** `MEDIUM` What is wrong with `SELECT name, RANK() OVER (ORDER BY salary DESC) r FROM employees WHERE r <= 3;`?

**Q4.** `TRICKY` How would you find the 3rd highest *distinct* order value?

### Interview Corner: What interviewers ask

**Q: ROW_NUMBER vs RANK vs DENSE_RANK?**

**A:** Identical with no ties. On a tie: ROW_NUMBER assigns distinct arbitrary numbers, RANK gives the same rank and then skips, DENSE_RANK gives the same rank and does not skip. Pick by what you want ties to mean.

**Q: Find the second-highest salary.**

**A:** `SELECT MAX(salary) FROM employees WHERE salary < (SELECT MAX(salary) FROM employees)`, or `DENSE_RANK() = 2` in a CTE, or `SELECT DISTINCT salary ORDER BY salary DESC LIMIT 1 OFFSET 1`. Mention the tie assumption — that is what the interviewer is listening for.

**Q: How do you get the top N rows per group?**

**A:** `ROW_NUMBER() OVER (PARTITION BY group_col ORDER BY sort_col DESC)` in a CTE, then `WHERE rn <= N` outside. Use `RANK` instead if ties should all be included.

**Q: What does NTILE do and what is its catch?**

**A:** Splits ordered rows into n buckets as equal in **row count** as possible. The catch is that it ignores values: ties can straddle a boundary, and the buckets are not equal shares of the measure.

### Cheat Sheet: Revise this in 60 seconds

- **`ROW_NUMBER()`** — always distinct; needs a tiebreaker to be stable
- **`RANK()`** — ties share a rank, then a gap
- **`DENSE_RANK()`** — ties share a rank, no gap
- **Per group** — `PARTITION BY group ORDER BY measure DESC`
- **Top N per group** — `ROW_NUMBER() ... <= N` in a CTE
- **Nth highest** — `DENSE_RANK() = N`, or `DISTINCT ... LIMIT 1 OFFSET N-1`
- **`NTILE(n)`** — n equal-sized row buckets — not equal value
- **`PERCENT_RANK` / `CUME_DIST`** — relative position, 0 → 1
- **Order** — aggregate → window → aggregate: use separate CTEs

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

`ROW_NUMBER` = 3, `RANK` = 3, `DENSE_RANK` = 2. RANK skips to 3 because two rows occupied positions 1 and 2; DENSE_RANK counts distinct levels.

</details>

<details><summary><b>Q2</b> answer</summary>

The classic top-N-per-group — chapter 24 covers the variations.

```sql
WITH ranked AS (
    SELECT name, category, price,
           ROW_NUMBER() OVER (PARTITION BY category
                              ORDER BY price DESC, product_id) AS rn
    FROM   products
)
SELECT category, name, price
FROM   ranked WHERE rn <= 2
ORDER  BY category, rn;
```

<sub><b>Result</b></sub>

```text
+-------------+-----------------------------+---------+
| category    | name                        | price   |
+-------------+-----------------------------+---------+
| books       | Deep Learning               | 1250.00 |
| books       | Clean Code                  |  450.00 |
| electronics | Noise Cancelling Headphones | 7999.00 |
| electronics | Mechanical Keyboard         | 4599.00 |
| home        | Cotton Bedsheet             | 1799.00 |
| home        | Desk Lamp                   | 1299.00 |
| sports      | Yoga Mat                    | 1199.00 |
| sports      | Resistance Bands            |  899.00 |
| toys        | Building Blocks             | 1499.00 |
| toys        | Wooden Puzzle               |  699.00 |
+-------------+-----------------------------+---------+
10 rows in set
```

</details>

<details><summary><b>Q3</b> answer</summary>

`WHERE` runs before the window function exists. Wrap it in a CTE and filter outside.

</details>

<details><summary><b>Q4</b> answer</summary>

`DENSE_RANK() OVER (ORDER BY value DESC) = 3` in a CTE, or `SELECT DISTINCT value ORDER BY value DESC LIMIT 1 OFFSET 2`. The word *distinct* is what rules out `ROW_NUMBER`.

</details>

---

[← 20 The OVER Clause](20-the-over-clause.md) · [Contents](../README.md) · [22 LAG, LEAD and Period-over-Period →](22-lag-lead-and-period-over-period.md)
