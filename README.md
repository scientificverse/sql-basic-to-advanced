# SQL Basic to Advanced

**A free, complete SQL course, from "what is a table?" to the window-function and A/B-test questions asked in data interviews.**

45 chapters · 300+ real queries with their real results · 150+ practice questions with answers · 150-problem practice roadmap (includes all of LeetCode's *SQL 50*)

Every query was **run on a real database** to produce the result printed under it. Nothing was typed in by hand, so what you see is what the database actually returns.

<p align="center"><img src="mysql/images/00-how-to-use-this-book-2.png" alt="The shop sample database used in every chapter" width="723"></p>

## Pick your edition

The two editions teach the same 45 chapters. Each one is written for how its own database behaves.

| | Edition | Best for | Read online | Sample data | PDF |
|---|---|---|---|---|---|
| 🐬 | **MySQL 8.4** | LeetCode, most job interviews, web apps | [Contents](mysql/README.md) | [`shop_mysql.sql`](mysql/shop_mysql.sql) | [PDF, 359 pages](pdf/MySQL_Basic_to_Advanced.pdf) |
| 🪶 | **SQLite** | Practising with zero setup (Python includes SQLite) | [Contents](sqlite/README.md) | [`shop.sql`](sqlite/shop.sql) | [PDF, 337 pages](pdf/SQL_Basic_to_Advanced.pdf) |

The MySQL edition covers MySQL's own behaviour: `/` vs `DIV`, case-insensitive collations, `ONLY_FULL_GROUP_BY`, strict mode, `WITH ROLLUP`, `ON DUPLICATE KEY UPDATE`, implicit commits after DDL, and `EXPLAIN ANALYZE`.

## What's inside

| Level | Topics | Chapters |
|---|---|---|
| **0 · Foundations** | tables, keys, data types, `NULL`, your first `SELECT`, the order SQL really runs in | 0.1 – 0.6 |
| **1 · Reading one table** | `SELECT`, `WHERE`, `NULL` logic, `ORDER BY` / `LIMIT`, `CASE` | 1 – 5 |
| **2 · Functions and grouping** | strings, dates, numbers, aggregates, `GROUP BY`, `HAVING` | 6 – 10 |
| **3 · Joining tables** | inner, outer, self and cross joins, set operations, fan-out bugs | 11 – 15 |
| **4 · Subqueries, CTEs and views** | subqueries, `WITH`, recursive CTEs, views | 16 – 19 |
| **5 · Window functions** | `OVER`, ranking, `LAG` / `LEAD`, frames, running totals, interview patterns | 20 – 24 |
| **6 · Building, changing and tuning** | DDL, DML, transactions, indexes and query plans, data modelling, readable SQL, cohorts and RFM, A/B tests, data science interview SQL | 25 – 33 |
| **Appendix** | function reference, dialect table, query templates, 150-problem roadmap, the `shop` database, glossary | A.1 – A.6 |

## Every chapter has the same shape

**Learn** → idea in plain English → a picture of the rows → **real query + real result** → what each line does → common mistakes (wrong vs right) → **practice** → **interview corner** → **cheat sheet** → answer key (hidden until you click).

## Quick start

**SQLite** (no install needed if you have Python):

```bash
python -c "import sqlite3; c = sqlite3.connect('shop.db'); c.executescript(open('sqlite/shop.sql', encoding='utf-8').read())"
sqlite3 shop.db        # or open shop.db in DB Browser for SQLite / VS Code
```

**MySQL 8.x**:

```bash
mysql -u root -p < mysql/shop_mysql.sql
mysql -u root -p shop
```

Then open [chapter 0.1](mysql/chapters/00.1-what-a-database-really-is.md) and work through in order. Try to predict each result before you look at it.

## The sample database

One small online shop is used throughout, so you only learn one dataset: `customers`, `orders`, `order_items`, `products`, `payments`, `reviews`, `events`, `employees`, `ab_assignments` and `monthly_targets`. It has some realistic problems on purpose: missing values, an unpaid order, a customer who never bought anything and a double charge. Handling messy data like this is a big part of real SQL work.

## Contributing

Found a mistake or something unclear? Please [open an issue](../../issues). If this course helped you, a ⭐ helps other learners find it.

## License

[CC BY-NC-SA 4.0](LICENSE). You can share and adapt it for non-commercial use if you give credit and share your version under the same license.
