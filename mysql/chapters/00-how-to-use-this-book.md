# How to use this book

This book is a complete course in SQL, taught on **MySQL 8.4** — the database behind a huge share of the world's websites and the default dialect of LeetCode's SQL problems. It starts from **zero** — what a table even is — and goes all the way to the queries asked in data analyst, data scientist and Applied Scientist interviews: window functions, recursive CTEs, cohort retention, query plans. Read it **in order**. Every chapter uses what the one before it taught.

Every query in this book was run on a real MySQL 8.4 server while the book was being made, in MySQL's default (strict) configuration, and every grid, error and warning under a query is exactly what that server printed. Where MySQL behaves differently from other databases — and it often does — the book says so.

SQL is not like Python. In Python you tell the computer **how** to do something, step by step. In SQL you describe **what you want**, and the database works out how to get it. That is the one big idea to get used to, and this book keeps coming back to it.

### Every chapter has the same shape

| Part | What you get |
|---|---|
| LEARN | The list of things this chapter teaches. |
| THEORY | The idea in plain English, with an "Imagine this" picture. |
| ROWS | A picture of the actual rows, with the interesting ones coloured. |
| QUERY | A real query. The grid under it is the **real result** — the book ran every query against the sample database while it was being made. |
| CLAUSE BY CLAUSE | What the database does with each line of the query. |
| DRY RUN | A table that follows the rows through each clause, like a detective. |
| COST | Which queries are cheap, which are expensive, and why. |
| COMMON MISTAKES | Wrong query next to right query, with the reason. |
| PRACTICE | Questions from easy to tricky. Answer **without running them** first. |
| INTERVIEW CORNER | Questions real interviewers ask, with model answers. |
| CHEAT SHEET | The whole chapter on one small card for revision. |
| ANSWER KEY | Answers to the practice questions, at the end of the chapter. |

### The picture language (the same in every chapter)

Rows are drawn as boxes. The colour always means the same thing:

<p align="center"><img src="../images/00-how-to-use-this-book-1.png" alt="Dark grey = the column names (the header). Blue = an ordinary row. Orange = the row we are looking at right now. Purple " width="723"></p>

<sub>Dark grey = the column names (the header). Blue = an ordinary row. Orange = the row we are looking at right now. Purple = a row already dealt with. Red = a row the query throws away.</sub>

Where a table name matters, it is drawn as a green box with an arrow into its rows — the same green-name / blue-data language as the Python book in this series.

### The sample database: `shop`

One small online shop is used for the whole book, so you never have to learn a new example. It has ten tables and a few deliberate imperfections — missing values, an unpaid order, a customer who never bought anything, one order that was charged twice — because real data is like that, and half of SQL is dealing with it.

**The order story**

<p align="center"><img src="../images/00-how-to-use-this-book-2.png" alt="PK = primary key (the row's own id). FK = foreign key (a pointer to another table's row). 1 : N means one customer can h" width="723"></p>

<sub>PK = primary key (the row's own id). FK = foreign key (a pointer to another table's row). 1 : N means one customer can have many orders.</sub>

**The rest of the database**

<p align="center"><img src="../images/00-how-to-use-this-book-3.png" alt="reviews, events and ab_assignments all point back at customers. employees points at itself: every employee has a manager" width="723"></p>

<sub>`reviews`, `events` and `ab_assignments` all point back at `customers`. `employees` points at itself: every employee has a manager, who is also an employee. `monthly_targets` stands alone — we will join it on a month string.</sub>

The whole database is one script, `shop_mysql.sql`, saved next to this book; appendix A.5 prints the schema and shows exactly how every row was produced. Every table, row and number in this book comes from it.

**How big is each table?**

```sql
SELECT 'customers' AS table_name, COUNT(*) AS n_rows FROM customers
UNION ALL SELECT 'products',   COUNT(*) FROM products
UNION ALL SELECT 'employees',  COUNT(*) FROM employees
UNION ALL SELECT 'orders',     COUNT(*) FROM orders
UNION ALL SELECT 'order_items',COUNT(*) FROM order_items
UNION ALL SELECT 'payments',   COUNT(*) FROM payments
UNION ALL SELECT 'reviews',    COUNT(*) FROM reviews
UNION ALL SELECT 'events',     COUNT(*) FROM events;
```

<sub><b>Result</b></sub>

```text
+-------------+--------+
| table_name  | n_rows |
+-------------+--------+
| customers   |     20 |
| products    |     14 |
| employees   |     13 |
| orders      |     60 |
| order_items |    138 |
| payments    |     47 |
| reviews     |     44 |
| events      |    621 |
+-------------+--------+
8 rows in set
```

### How to study each chapter

1. Read the THEORY and look at the row pictures until you could draw them yourself.
2. Type every query yourself — don't copy-paste. Check you get the same grid.
3. Cover the result with your hand and **predict it** before you look.
4. Answer the PRACTICE questions on paper first, then check the Answer Key.
5. Read the CHEAT SHEET the next morning. That is your revision.
6. Only move on when the practice questions feel easy.

> [!TIP]
> The fastest way to learn SQL is to break queries on purpose. Remove a `GROUP BY`, join on the wrong column, put a filter in `HAVING` instead of `WHERE` — then look at what changed. Every mistake in this book was a real one someone made first.

---

[Contents](../README.md) · [Study plan →](00-study-plan.md)
