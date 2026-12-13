# 13 Self Joins and CROSS JOIN

<sub>Level 3 · Joining Tables · [Contents](../README.md)</sub>

A table can be joined to itself — that is how hierarchies, comparisons between rows, and "pairs of things" questions get answered. `CROSS JOIN` makes every combination on purpose, which is useful far more often than it sounds.

**In this chapter you will learn**

- Self joins: the same table twice, with two aliases
- Walking a manager hierarchy, and comparing a row with its neighbours
- `CROSS JOIN` for every combination, and for building scaffolding
- Triangle joins: pairs without duplicates

## 1. The same table, twice

`employees.manager_id` points at `employees.employee_id`. To show each employee *and* their manager's name you need the table twice — once as the employee, once as the manager.

<p align="center"><img src="../images/13-self-joins-and-cross-join-1.png" alt="A self-referencing foreign key. The CEO's manager_id is NULL — that is the root." width="723"></p>

<sub>A self-referencing foreign key. The CEO's `manager_id` is NULL — that is the root.</sub>

**Employee and manager, from one table**

```sql
SELECT e.employee_id,
       e.name                              AS employee,
       e.title,
       COALESCE(m.name, '— nobody —')      AS manager
FROM   employees AS e
LEFT JOIN employees AS m ON m.employee_id = e.manager_id
ORDER  BY e.employee_id;
```

<sub><b>Result</b></sub>

```text
+-------------+---------------+---------------------+--------------+
| employee_id | employee      | title               | manager      |
+-------------+---------------+---------------------+--------------+
|           1 | Vikram Desai  | CEO                 | — nobody —   |
|           2 | Sandra Fox    | VP Engineering      | Vikram Desai |
|           3 | Rahul Verma   | VP Sales            | Vikram Desai |
|           4 | Mei Lin       | Engineering Manager | Sandra Fox   |
|           5 | Tom Becker    | Engineering Manager | Sandra Fox   |
|           6 | Anika Roy     | Data Scientist      | Mei Lin      |
|           7 | Ben Adeyemi   | Data Scientist      | Mei Lin      |
|           8 | Carla Gomez   | Software Engineer   | Tom Becker   |
|           9 | Deepak Menon  | Software Engineer   | Tom Becker   |
|          10 | Elif Demir    | Sales Manager       | Rahul Verma  |
|          11 | Frank Mueller | Account Executive   | Elif Demir   |
|          12 | Grace Mwangi  | Account Executive   | Elif Demir   |
|          13 | Hiro Tanaka   | Analyst             | Elif Demir   |
+-------------+---------------+---------------------+--------------+
13 rows in set
```

| Code | What MySQL does |
|---|---|
| `FROM employees AS e` | the table in its "employee" role. |
| `LEFT JOIN employees AS m` | **the same table** in its "manager" role. The aliases are what make them two different things. |
| `ON m.employee_id = e.manager_id` | follow the pointer: this employee's `manager_id` is that row's `employee_id`. |
| `LEFT JOIN, not JOIN` | the CEO has no manager. An inner join would delete the CEO. |

> [!IMPORTANT]
> A self join needs **two aliases and a `LEFT JOIN`**. The aliases give the two copies different names; the LEFT keeps the rows at the top (or bottom) of the hierarchy that have no partner.

**Who manages whom**

```sql
SELECT   m.name                      AS manager,
         COUNT(e.employee_id)        AS direct_reports,
         GROUP_CONCAT(e.name ORDER BY e.name SEPARATOR ', ') AS team
FROM     employees AS m
LEFT JOIN employees AS e ON e.manager_id = m.employee_id
GROUP BY m.employee_id, m.name
HAVING   COUNT(e.employee_id) > 0
ORDER BY direct_reports DESC;
```

<sub><b>Result</b></sub>

```text
+--------------+----------------+------------------------------------------+
| manager      | direct_reports | team                                     |
+--------------+----------------+------------------------------------------+
| Elif Demir   |              3 | Frank Mueller, Grace Mwangi, Hiro Tanaka |
| Vikram Desai |              2 | Rahul Verma, Sandra Fox                  |
| Sandra Fox   |              2 | Mei Lin, Tom Becker                      |
| Mei Lin      |              2 | Anika Roy, Ben Adeyemi                   |
| Tom Becker   |              2 | Carla Gomez, Deepak Menon                |
| Rahul Verma  |              1 | Elif Demir                               |
+--------------+----------------+------------------------------------------+
6 rows in set
```

> [!NOTE]
> A self join reaches exactly **one level**. For "everyone under the VP of Engineering, at any depth" you need recursion — chapter 18.

## 2. Comparing a row with other rows

Before window functions existed, a self join was how you compared a row with its neighbours. It is still the clearest way to express "every pair where...".

**Everyone in Carla's department who earns more than her**

```sql
SELECT a.name AS employee, a.salary,
       b.name AS earns_more, b.salary AS their_salary
FROM   employees AS a
JOIN   employees AS b ON b.dept = a.dept AND b.salary > a.salary
WHERE  a.name = 'Carla Gomez'
ORDER  BY b.salary;
```

<sub><b>Result</b></sub>

```text
+-------------+--------+-------------+--------------+
| employee    | salary | earns_more  | their_salary |
+-------------+--------+-------------+--------------+
| Carla Gomez | 140000 | Anika Roy   |       160000 |
| Carla Gomez | 140000 | Ben Adeyemi |       160000 |
| Carla Gomez | 140000 | Tom Becker  |       205000 |
| Carla Gomez | 140000 | Mei Lin     |       210000 |
| Carla Gomez | 140000 | Sandra Fox  |       300000 |
+-------------+--------+-------------+--------------+
5 rows in set
```

**Ranking without window functions: count how many beat you, add one**

```sql
SELECT   a.employee_id, a.name, a.dept, a.salary,
         COUNT(b.employee_id) + 1 AS rank_in_dept
FROM     employees AS a
LEFT JOIN employees AS b ON b.dept = a.dept AND b.salary > a.salary
GROUP BY a.employee_id, a.name, a.dept, a.salary
ORDER BY a.dept, rank_in_dept;
```

<sub><b>Result</b></sub>

```text
+-------------+---------------+-------------+--------+--------------+
| employee_id | name          | dept        | salary | rank_in_dept |
+-------------+---------------+-------------+--------+--------------+
|           2 | Sandra Fox    | Engineering | 300000 |            1 |
|           4 | Mei Lin       | Engineering | 210000 |            2 |
|           5 | Tom Becker    | Engineering | 205000 |            3 |
|           6 | Anika Roy     | Engineering | 160000 |            4 |
|           7 | Ben Adeyemi   | Engineering | 160000 |            4 |
|           8 | Carla Gomez   | Engineering | 140000 |            6 |
|           9 | Deepak Menon  | Engineering | 135000 |            7 |
|           1 | Vikram Desai  | Executive   | 420000 |            1 |
|           3 | Rahul Verma   | Sales       | 290000 |            1 |
|          10 | Elif Demir    | Sales       | 180000 |            2 |
|          11 | Frank Mueller | Sales       | 120000 |            3 |
|          12 | Grace Mwangi  | Sales       | 118000 |            4 |
|          13 | Hiro Tanaka   | Sales       |  95000 |            5 |
+-------------+---------------+-------------+--------+--------------+
13 rows in set
```

> [!TIP]
> That query is worth understanding even though chapter 21 replaces it with one line of `RANK()`. It is O(n²) — every row compared with every other row in its department — which is exactly why window functions were added to the standard.

## 3. CROSS JOIN: every combination

A cross join (Cartesian product) pairs **every** left row with **every** right row. `m` rows × `n` rows = `m × n` rows. Done by accident it is a disaster; done on purpose it is scaffolding.

**14 products × 20 customers**

```sql
SELECT COUNT(*) AS every_combination
FROM   products CROSS JOIN customers;
```

<sub><b>Result</b></sub>

```text
+-------------------+
| every_combination |
+-------------------+
|               280 |
+-------------------+
1 row in set
```

### The useful case: building a complete grid

Chapter 7's missing-days problem, generalised. If you want *every month × every category* in a report — including the empty cells — you cross join the two dimension lists and `LEFT JOIN` the facts onto them.

**6 months × 5 categories = 30 rows, zeros included**

```sql
WITH months(month) AS (
  SELECT DISTINCT DATE_FORMAT(order_date, '%Y-%m') FROM orders
),
cats(category) AS (
  SELECT DISTINCT category FROM products
)
SELECT   m.month,
         c.category,
         COALESCE(SUM(i.quantity), 0) AS units
FROM     months AS m
CROSS JOIN cats AS c
LEFT JOIN order_items AS i
       ON i.product_id IN (SELECT product_id FROM products p WHERE p.category = c.category)
      AND i.order_id   IN (SELECT order_id FROM orders o
                           WHERE DATE_FORMAT(o.order_date, '%Y-%m') = m.month)
GROUP BY m.month, c.category
ORDER BY m.month, c.category;
```

<sub><b>Result</b></sub>

```text
+---------+-------------+-------+
| month   | category    | units |
+---------+-------------+-------+
| 2024-01 | books       |    12 |
| 2024-01 | electronics |    10 |
| 2024-01 | home        |     5 |
| 2024-01 | sports      |     6 |
| 2024-01 | toys        |     2 |
| 2024-02 | books       |     7 |
| 2024-02 | electronics |    10 |
| 2024-02 | home        |     5 |
| 2024-02 | sports      |     3 |
| 2024-02 | toys        |     1 |
| 2024-03 | books       |    10 |
| 2024-03 | electronics |    10 |
+---------+-------------+-------+
... 18 more rows
30 rows in set
```

Every month-category cell exists, even the ones with no sales. A chart built on this never has a hole in it, and a `0` is visibly different from "no data".

### Triangle joins: pairs without duplicates

Joining a table to itself with `=` gives every ordered pair plus every row paired with itself. Using `<` instead gives each **unordered pair exactly once**.

**Every pair of books, once each — no self-pairs, no mirror images**

```sql
SELECT a.name AS product_a, b.name AS product_b,
       a.price + b.price AS bundle_price
FROM   products AS a
JOIN   products AS b ON b.product_id > a.product_id    -- '>' not '='
WHERE  a.category = 'books' AND b.category = 'books'
ORDER  BY bundle_price;
```

<sub><b>Result</b></sub>

```text
+-------------+---------------+--------------+
| product_a   | product_b     | bundle_price |
+-------------+---------------+--------------+
| Clean Code  | SQL Puzzles   |       849.00 |
| SQL Puzzles | Deep Learning |      1649.00 |
| Clean Code  | Deep Learning |      1700.00 |
+-------------+---------------+--------------+
3 rows in set
```

| Condition | Pairs from n rows | Includes |
|---|---|---|
| `ON 1 = 1` (cross join) | n² | self-pairs and both orders |
| `ON a.id <> b.id` | n(n − 1) | both orders, no self-pairs |
| `ON b.id > a.id` | n(n − 1)/2 | each unordered pair once |

#### ✗ Self join without aliases

**Wrong**

```sql
SELECT name, name
FROM employees
JOIN employees ON ...;
```

**Right**

```sql
SELECT e.name, m.name
FROM employees e
JOIN employees m ON ...;
```

Without two aliases the engine cannot tell the copies apart — and neither can you.

#### ✗ Inner self join on a hierarchy

**Wrong**

```sql
FROM employees e
JOIN employees m
  ON m.employee_id = e.manager_id
```

**Right**

```sql
FROM employees e
LEFT JOIN employees m
  ON m.employee_id = e.manager_id
```

The root row has `manager_id IS NULL` and no partner, so an inner join silently drops the CEO from the org chart.

#### ✗ Accidental cross join

**Wrong**

```sql
FROM orders o, customers c
WHERE o.status = 'completed'
```

**Right**

```sql
FROM orders o
JOIN customers c
  ON c.customer_id = o.customer_id
WHERE o.status = 'completed'
```

The missing join condition multiplies the tables. On two million-row tables that is a trillion rows and a very unhappy database.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `EASY` How many rows?

```sql
SELECT COUNT(*) AS n FROM employees a JOIN employees b ON b.dept = a.dept;
```

**Q2.** `CODE` Write a query listing every employee together with their manager's title (not name), including employees whose manager is unknown.

**Q3.** `MEDIUM` Why use `ON b.id > a.id` rather than `ON b.id <> a.id` when generating pairs?

**Q4.** `EASY` When is a CROSS JOIN the right tool?

### Interview Corner: What interviewers ask

**Q: What is a self join and when do you need one?**

**A:** Joining a table to itself with two aliases. Needed for hierarchies (employee → manager), for comparing rows with other rows of the same table, and for generating pairs. Use `LEFT JOIN` so the root of a hierarchy is not lost.

**Q: Find employees who earn more than their manager.**

**A:** `SELECT e.name FROM employees e JOIN employees m ON m.employee_id = e.manager_id WHERE e.salary > m.salary;` — a classic interview question, and a plain inner self join is right here, because an employee with no manager cannot satisfy the condition anyway.

**Q: What is a Cartesian product and how do you get one by accident?**

**A:** Every row of A paired with every row of B. You get one by omitting the join condition — usually with the comma syntax, or by writing `ON` with a condition that is always true. A row count that is suspiciously close to `m × n` is the symptom.

**Q: How would you build a report with no missing rows?**

**A:** Cross join the dimension lists (dates × categories) to create the full grid, then `LEFT JOIN` the facts and `COALESCE` the measures to zero.

### Cheat Sheet: Revise this in 60 seconds

- **Self join** — same table, two aliases
- **Hierarchy** — `LEFT JOIN t m ON m.id = e.parent_id` — one level only
- **Deeper** — recursive CTE, chapter 18
- **Rank the old way** — `LEFT JOIN` on `b.x > a.x`, then `COUNT(b) + 1`
- **CROSS JOIN** — `m × n` rows; always write the keyword
- **Full grid** — `CROSS JOIN` dimensions + `LEFT JOIN` facts + `COALESCE(..., 0)`
- **All pairs once** — `ON b.id > a.id`
- **Accidental cross** — row count ≈ `m × n` is the symptom

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

The sum of d² over each department's size d — every employee paired with every colleague in the same department, including themselves. Engineering has 7, Sales 5 and Executive 1, so 49 + 25 + 1 = **75**. Self joins grow quadratically; that is their cost.

<sub><b>Result</b></sub>

```text
+----+
| n  |
+----+
| 75 |
+----+
1 row in set
```

</details>

<details><summary><b>Q2</b> answer</summary>

```sql
SELECT   e.name                             AS employee,
         e.title,
         COALESCE(m.title, '(top level)')   AS manager_title
FROM     employees AS e
LEFT JOIN employees AS m ON m.employee_id = e.manager_id
ORDER BY e.employee_id
LIMIT    6;
```

<sub><b>Result</b></sub>

```text
+--------------+---------------------+---------------------+
| employee     | title               | manager_title       |
+--------------+---------------------+---------------------+
| Vikram Desai | CEO                 | (top level)         |
| Sandra Fox   | VP Engineering      | CEO                 |
| Rahul Verma  | VP Sales            | CEO                 |
| Mei Lin      | Engineering Manager | VP Engineering      |
| Tom Becker   | Engineering Manager | VP Engineering      |
| Anika Roy    | Data Scientist      | Engineering Manager |
+--------------+---------------------+---------------------+
6 rows in set
```

</details>

<details><summary><b>Q3</b> answer</summary>

`<>` returns both (A,B) and (B,A) — every pair twice. `>` imposes an order so each unordered pair appears exactly once, halving the rows and removing the duplicates you would otherwise have to deduplicate.

</details>

<details><summary><b>Q4</b> answer</summary>

When you deliberately want every combination: a date × product grid for a complete report, generating test data, or pairing one small dimension against another. Never by accident — always write the words `CROSS JOIN` so the reader knows it was intentional.

</details>

---

[← 12 LEFT, RIGHT and FULL JOIN](12-left-right-and-full-join.md) · [Contents](../README.md) · [14 UNION, INTERSECT and EXCEPT →](14-union-intersect-and-except.md)
