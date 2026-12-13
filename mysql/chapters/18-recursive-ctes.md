# 18 Recursive CTEs

<sub>Level 4 · Subqueries, CTEs and Views · [Contents](../README.md)</sub>

SQL has no loops — except this one. A recursive CTE walks a hierarchy, generates a series, or follows a chain of rows, and it is the tool for org charts, bills of materials, date spines and graph traversal.

**In this chapter you will learn**

- The three parts of every recursive CTE, and the shape to memorise
- Walking a manager hierarchy up and down, with depth and path
- Generating rows that do not exist: numbers and date spines
- Stopping: termination conditions, depth limits and cycles

## 1. The shape

**The smallest possible example**

```sql
WITH RECURSIVE countdown(n) AS (
    SELECT 5                                 -- anchor
    UNION ALL
    SELECT n - 1 FROM countdown WHERE n > 1  -- step + stop
)
SELECT n FROM countdown;
```

<sub><b>Result</b></sub>

```text
+---+
| n |
+---+
| 5 |
| 4 |
| 3 |
| 2 |
| 1 |
+---+
5 rows in set
```

<p align="center"><img src="../images/18-recursive-ctes-1.png" alt="Each round runs the step on only the rows the previous round added, not on the whole accumulated result. When a round ad" width="723"></p>

<sub>Each round runs the step on **only the rows the previous round added**, not on the whole accumulated result. When a round adds nothing, the recursion ends.</sub>

> [!WARNING]
> Forget the stop condition and the query runs until the engine's recursion limit — or forever. Always write the `WHERE` that ends it **at the same time** as the recursive step, and test with a small `LIMIT` first.

## 2. Walking a hierarchy

**The whole org chart, indented by depth**

```sql
WITH RECURSIVE org(employee_id, name, title, manager_id, depth, path) AS (
    SELECT employee_id, name, title, manager_id, 0,
           CAST(name AS CHAR(500))                 -- room for the path to grow
    FROM   employees
    WHERE  manager_id IS NULL                      -- anchor: the root
    UNION ALL
    SELECT e.employee_id, e.name, e.title, e.manager_id,
           o.depth + 1,
           CONCAT(o.path, ' > ', e.name)
    FROM   employees AS e
    JOIN   org       AS o ON o.employee_id = e.manager_id
)
SELECT depth,
       CONCAT(REPEAT(' ', depth * 2), name) AS org_chart,
       path
FROM   org
ORDER  BY path;
```

<sub><b>Result</b></sub>

```text
+-------+---------------------+---------------------------------------------------------+
| depth | org_chart           | path                                                    |
+-------+---------------------+---------------------------------------------------------+
|     0 | Vikram Desai        | Vikram Desai                                            |
|     1 |   Rahul Verma       | Vikram Desai > Rahul Verma                              |
|     2 |     Elif Demir      | Vikram Desai > Rahul Verma > Elif Demir                 |
|     3 |       Frank Mueller | Vikram Desai > Rahul Verma > Elif Demir > Frank Mueller |
|     3 |       Grace Mwangi  | Vikram Desai > Rahul Verma > Elif Demir > Grace Mwangi  |
|     3 |       Hiro Tanaka   | Vikram Desai > Rahul Verma > Elif Demir > Hiro Tanaka   |
|     1 |   Sandra Fox        | Vikram Desai > Sandra Fox                               |
|     2 |     Mei Lin         | Vikram Desai > Sandra Fox > Mei Lin                     |
|     3 |       Anika Roy     | Vikram Desai > Sandra Fox > Mei Lin > Anika Roy         |
|     3 |       Ben Adeyemi   | Vikram Desai > Sandra Fox > Mei Lin > Ben Adeyemi       |
|     2 |     Tom Becker      | Vikram Desai > Sandra Fox > Tom Becker                  |
|     3 |       Carla Gomez   | Vikram Desai > Sandra Fox > Tom Becker > Carla Gomez    |
|     3 |       Deepak Menon  | Vikram Desai > Sandra Fox > Tom Becker > Deepak Menon   |
+-------+---------------------+---------------------------------------------------------+
13 rows in set
```

| Code | What MySQL does |
|---|---|
| `WHERE manager_id IS NULL` | the anchor finds the root — the one employee with no manager. |
| `depth, path` | carried along and extended each round. `depth` gives the indentation; `path` gives a sortable string that keeps each subtree together. |
| `JOIN org AS o ON o.employee_id = e.manager_id` | the step: find everyone whose manager is in the rows we already have. |
| `ORDER BY path` | sorting by the text path is what produces a proper tree ordering. |
| `CAST(name AS CHAR(500))` | a MySQL necessity, explained next. |

> [!WARNING]
> **In MySQL the anchor fixes each column's type and width.** The recursive rows must fit into whatever the anchor produced. Start a path from a `VARCHAR(40)` column and the first path longer than 40 characters stops the query with *Data too long* — in strict mode. Always `CAST` a growing column in the anchor to something roomy.

**The same idea without the CAST — a path of job titles outgrows 40 characters**

```sql
WITH RECURSIVE chain(employee_id, path) AS (
    SELECT employee_id, title                       -- title is VARCHAR(40)
    FROM   employees WHERE manager_id IS NULL
    UNION ALL
    SELECT e.employee_id, CONCAT(c.path, ' > ', e.title)
    FROM   employees AS e JOIN chain AS c ON c.employee_id = e.manager_id
)
SELECT * FROM chain;
```

<sub><b>Result</b></sub>

```text
ERROR 1406: Data too long for column 'path' at row 1
```

**Everyone under one manager, at any depth**

```sql
WITH RECURSIVE team(employee_id, name, depth) AS (
    SELECT employee_id, name, 0 FROM employees WHERE name = 'Sandra Fox'
    UNION ALL
    SELECT e.employee_id, e.name, t.depth + 1
    FROM   employees AS e JOIN team AS t ON t.employee_id = e.manager_id
)
SELECT depth, name FROM team ORDER BY depth, name;
```

<sub><b>Result</b></sub>

```text
+-------+--------------+
| depth | name         |
+-------+--------------+
|     0 | Sandra Fox   |
|     1 | Mei Lin      |
|     1 | Tom Becker   |
|     2 | Anika Roy    |
|     2 | Ben Adeyemi  |
|     2 | Carla Gomez  |
|     2 | Deepak Menon |
+-------+--------------+
7 rows in set
```

**And upwards: the management chain above one person**

```sql
WITH RECURSIVE chain(employee_id, name, manager_id, level) AS (
    SELECT employee_id, name, manager_id, 0 FROM employees WHERE name = 'Deepak Menon'
    UNION ALL
    SELECT m.employee_id, m.name, m.manager_id, c.level + 1
    FROM   employees AS m JOIN chain AS c ON m.employee_id = c.manager_id
)
SELECT level, name FROM chain ORDER BY level;
```

<sub><b>Result</b></sub>

```text
+-------+--------------+
| level | name         |
+-------+--------------+
|     0 | Deepak Menon |
|     1 | Tom Becker   |
|     2 | Sandra Fox   |
|     3 | Vikram Desai |
+-------+--------------+
4 rows in set
```

> [!IMPORTANT]
> Down the tree, join `child.manager_id = parent_in_cte.employee_id`. Up the tree, join `parent.employee_id = child_in_cte.manager_id`. Same CTE shape; the direction is entirely in which side of the `ON` the CTE sits.

## 3. Generating rows out of nothing

The second great use of recursion: making a table that does not exist. Chapter 7's date spine is the everyday example.

**Every day in June, including the quiet ones**

```sql
WITH RECURSIVE days(d) AS (
    SELECT DATE('2024-06-01')
    UNION ALL
    SELECT d + INTERVAL 1 DAY FROM days WHERE d < '2024-06-30'
)
SELECT   days.d                       AS day,
         COUNT(o.order_id)            AS orders,
         COALESCE(SUM((SELECT SUM(quantity * unit_price * (1 - discount))
                       FROM order_items i WHERE i.order_id = o.order_id)), 0) AS revenue
FROM     days
LEFT JOIN orders AS o ON o.order_date = days.d
GROUP BY days.d
ORDER BY days.d
LIMIT    10;
```

<sub><b>Result</b></sub>

```text
+------------+--------+-----------+
| day        | orders | revenue   |
+------------+--------+-----------+
| 2024-06-01 |      0 |    0.0000 |
| 2024-06-02 |      0 |    0.0000 |
| 2024-06-03 |      0 |    0.0000 |
| 2024-06-04 |      0 |    0.0000 |
| 2024-06-05 |      0 |    0.0000 |
| 2024-06-06 |      1 | 6147.3000 |
| 2024-06-07 |      0 |    0.0000 |
| 2024-06-08 |      0 |    0.0000 |
| 2024-06-09 |      1 | 4496.0000 |
| 2024-06-10 |      0 |    0.0000 |
+------------+--------+-----------+
10 rows in set
```

**A numbers table — useful for splitting strings, filling gaps, generating tests**

```sql
WITH RECURSIVE nums(n) AS (
    SELECT 1 UNION ALL SELECT n + 1 FROM nums WHERE n < 10
)
SELECT   n,
         n * n              AS square,
         CASE WHEN n % 2 = 0 THEN 'even' ELSE 'odd' END AS parity
FROM     nums;
```

<sub><b>Result</b></sub>

```text
+----+--------+--------+
| n  | square | parity |
+----+--------+--------+
|  1 |      1 | odd    |
|  2 |      4 | even   |
|  3 |      9 | odd    |
|  4 |     16 | even   |
|  5 |     25 | odd    |
|  6 |     36 | even   |
|  7 |     49 | odd    |
|  8 |     64 | even   |
|  9 |     81 | odd    |
| 10 |    100 | even   |
+----+--------+--------+
10 rows in set
```

| Task | MySQL | PostgreSQL | SQLite |
|---|---|---|---|
| Numbers 1–10 | `recursive CTE` | `generate_series(1, 10)` | `recursive CTE` |
| Dates in a range | `recursive CTE` | `generate_series(d1, d2, '1 day')` | `recursive CTE` |
| Max recursion | `cte_max_recursion_depth` (1000) | `no built-in limit — add your own` | `SQLITE_MAX_RECURSION` |

**MySQL stops any recursion after 1,000 rounds**

```sql
WITH RECURSIVE nums(n) AS (
    SELECT 1 UNION ALL SELECT n + 1 FROM nums WHERE n < 2000
)
SELECT COUNT(*) AS how_many FROM nums;
```

<sub><b>Result</b></sub>

```text
ERROR 3636: Recursive query aborted after 1001 iterations. Try increasing @@cte_max_recursion_depth to a larger value.
```

A safety net: MySQL aborts a recursive CTE after `cte_max_recursion_depth` rounds (1,000 by default), which catches a forgotten stop condition. For a genuinely long series — three years of daily dates — raise it for your session first: `SET SESSION cte_max_recursion_depth = 5000;`.

> [!TIP]
> PostgreSQL's `generate_series` and BigQuery's `GENERATE_DATE_ARRAY` do this in one call. Learn the recursive form anyway: it is the portable one, and it is the same shape you need for hierarchies where no shortcut exists.

## 4. Cycles and safety

If the data contains a loop — A manages B who manages A — a naive recursive CTE never terminates. Two defences, and you should normally use both:

1. **A depth limit**: `WHERE depth < 20` in the recursive step.
2. **A visited path**: carry the path of ids and refuse to revisit one.

**A recursive CTE that cannot run away**

```sql
WITH RECURSIVE safe(employee_id, name, depth, path) AS (
    SELECT employee_id, name, 0, CAST(CONCAT('/', employee_id, '/') AS CHAR(1000))
    FROM   employees WHERE manager_id IS NULL
    UNION ALL
    SELECT e.employee_id, e.name, s.depth + 1, CONCAT(s.path, e.employee_id, '/')
    FROM   employees AS e
    JOIN   safe      AS s ON s.employee_id = e.manager_id
    WHERE  s.depth < 20                                           -- depth guard
      AND  s.path NOT LIKE CONCAT('%/', e.employee_id, '/%')      -- cycle guard
)
SELECT COUNT(*) AS rows_visited, MAX(depth) AS deepest FROM safe;
```

<sub><b>Result</b></sub>

```text
+--------------+---------+
| rows_visited | deepest |
+--------------+---------+
|           13 |       3 |
+--------------+---------+
1 row in set
```

> [!NOTE]
> `UNION` instead of `UNION ALL` also stops simple cycles, because an already-seen row is discarded as a duplicate — but it costs a de-duplication on every round and it will not help when the rows differ in a carried column such as `depth`.

#### ✗ No stop condition

**Wrong**

```sql
SELECT n + 1 FROM nums
```

**Right**

```sql
SELECT n + 1 FROM nums
WHERE  n < 100
```

Runs until the engine's recursion limit, then errors — or exhausts memory.

#### ✗ Forgetting `RECURSIVE`

**Wrong**

```sql
WITH org AS (
  ... SELECT FROM org ...)
```

**Right**

```sql
WITH RECURSIVE org AS (
  ... SELECT FROM org ...)
```

MySQL answers *Table 'shop.org' doesn't exist*. MySQL, PostgreSQL and SQLite require the keyword; SQL Server and Oracle do not use it at all.

#### ✗ `UNION` where `UNION ALL` was meant (or the reverse)

**Wrong**

```sql
-- UNION ALL on cyclic data
```

**Right**

```sql
-- UNION, or carry a visited path
```

`UNION ALL` is faster and keeps duplicates — correct for trees. On a *graph* with cycles you need `UNION` or an explicit guard.

#### ✗ Anchor and step with different column types

**Wrong**

```sql
SELECT 1
UNION ALL
SELECT 'two' FROM t
```

**Right**

```sql
SELECT 1
UNION ALL
SELECT n + 1 FROM t
```

Both branches must produce the same number of columns with compatible types.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `EASY` What does this produce?

```sql
WITH RECURSIVE t(n) AS (SELECT 1 UNION ALL SELECT n*2 FROM t WHERE n < 100)
SELECT GROUP_CONCAT(n) AS powers FROM t;
```

**Q2.** `CODE` Write a recursive CTE giving every month from 2024-01 to 2024-06 as text.

**Q3.** `MEDIUM` Your org-chart query returns no rows. The data looks fine. What is the most likely cause?

**Q4.** `TRICKY` How do you protect a recursive query against cycles in the data?

### Interview Corner: What interviewers ask

**Q: What is a recursive CTE and when have you used one?**

**A:** A CTE that refers to itself: an anchor query, `UNION ALL`, and a recursive step that joins back to the CTE until it produces no new rows. Typical uses are org charts and other hierarchies, bill-of-materials explosions, date and number series, and following chains of linked rows.

**Q: How do you prevent infinite recursion?**

**A:** A terminating predicate in the recursive step, a depth counter with a maximum, and a visited-path check for graphs that may contain cycles. Some engines also offer a global recursion-depth setting.

**Q: How would you find all descendants of a node?**

**A:** Anchor on that node, then repeatedly join children whose parent id is in the CTE. For ancestors, invert the join condition. Carry `depth` so you can limit or display the level.

**Q: What is a date spine and how do you build one?**

**A:** A generated row per date in a range, used so that periods with no data still appear. `generate_series` in PostgreSQL; a recursive CTE everywhere else; then `LEFT JOIN` the facts.

### Cheat Sheet: Revise this in 60 seconds

- **Shape** — `WITH RECURSIVE t(cols) AS (anchor UNION ALL step) SELECT ...`
- **Anchor** — the starting rows — run it alone to debug
- **Step** — joins back to `t`; works only on the previous round's rows
- **Stop** — a `WHERE` in the step; no rows produced = done
- **Down a tree** — `ON child.parent_id = cte.id`
- **Up a tree** — `ON parent.id = cte.parent_id`
- **Carry** — `depth + 1` and a `path` string for ordering and guards
- **Cycles** — depth limit + path check (or `UNION`)
- **Generate rows** — numbers and date spines; Postgres has `generate_series`

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

`1,2,4,8,16,32,64,128` — doubling until the row *used* in the step is ≥ 100. Note 128 is included: the guard tests the previous value (64 &lt; 100), not the new one. `GROUP_CONCAT` joins the values with commas.

<sub><b>Result</b></sub>

```text
+----------------------+
| powers               |
+----------------------+
| 1,2,4,8,16,32,64,128 |
+----------------------+
1 row in set
```

</details>

<details><summary><b>Q2</b> answer</summary>

```sql
WITH RECURSIVE m(d) AS (
    SELECT DATE('2024-01-01')
    UNION ALL
    SELECT d + INTERVAL 1 MONTH FROM m WHERE d < '2024-06-01'
)
SELECT DATE_FORMAT(d, '%Y-%m') AS month FROM m;
```

<sub><b>Result</b></sub>

```text
+---------+
| month   |
+---------+
| 2024-01 |
| 2024-02 |
| 2024-03 |
| 2024-04 |
| 2024-05 |
| 2024-06 |
+---------+
6 rows in set
```

</details>

<details><summary><b>Q3</b> answer</summary>

The anchor found nothing. `WHERE manager_id IS NULL` matches no row — perhaps the root uses `manager_id = 0` or points at itself. The anchor is where recursive CTEs fail silently; always run it on its own first.

</details>

<details><summary><b>Q4</b> answer</summary>

Carry a path of visited ids and exclude any row already in it, plus a hard depth limit as a backstop. `UNION` instead of `UNION ALL` helps only when the repeated rows are byte-identical.

</details>

---

[← 17 Common Table Expressions](17-common-table-expressions.md) · [Contents](../README.md) · [19 Views and Materialisation →](19-views-and-materialisation.md)
