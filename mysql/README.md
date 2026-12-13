# SQL Basic to Advanced — MySQL 8.4 edition

Every query on these pages was run on a real MySQL 8.4 database to produce the result shown under it. Load the same data from [`shop_mysql.sql`](shop_mysql.sql) and follow along.

Prefer one file? Download the [PDF version](../pdf/MySQL_Basic_to_Advanced.pdf).

## Start here

- [How to use this book](chapters/00-how-to-use-this-book.md)
- [Study plan](chapters/00-study-plan.md)

## Level 0 — Foundations

By the end of this level you can read a schema, say what every key is for, run queries on your own machine, and explain the order in which SQL really does its work. Nothing here is hard; all of it is used on every later page.

- [0.1 What a Database Really Is](chapters/00.1-what-a-database-really-is.md)
- [0.2 Keys and Relationships](chapters/00.2-keys-and-relationships.md)
- [0.3 Data Types and the Value NULL](chapters/00.3-data-types-and-the-value-null.md)
- [0.4 Installing MySQL and Loading the Database](chapters/00.4-installing-mysql-and-loading-the-database.md)
- [0.5 Your First SELECT](chapters/00.5-your-first-select.md)
- [0.6 How the Database Runs Your Query](chapters/00.6-how-the-database-runs-your-query.md)

## Level 1 — Reading One Table

Everything in this level happens inside a single table. That is deliberate: filtering, sorting and conditional logic are where most real bugs live, and they are much easier to see before joins arrive in Level 3.

- [1 SELECT in Depth](chapters/01-select-in-depth.md)
- [2 WHERE: Choosing Rows](chapters/02-where-choosing-rows.md)
- [3 Working with NULL](chapters/03-working-with-null.md)
- [4 ORDER BY, LIMIT and Paging](chapters/04-order-by-limit-and-paging.md)
- [5 CASE and Conditional Expressions](chapters/05-case-and-conditional-expressions.md)

## Level 2 — Functions and Grouping

Level 1 chose rows. This level turns rows into answers: clean the values, bucket them by time, and fold many rows into one number. GROUP BY is the most important clause in analytics SQL, and the most asked about.

- [6 String Functions](chapters/06-string-functions.md)
- [7 Dates and Times](chapters/07-dates-and-times.md)
- [8 Numbers, Rounding and Division](chapters/08-numbers-rounding-and-division.md)
- [9 Aggregates and GROUP BY](chapters/09-aggregates-and-group-by.md)
- [10 HAVING and Advanced Grouping](chapters/10-having-and-advanced-grouping.md)

## Level 3 — Joining Tables

A join puts two tables side by side. The syntax takes an afternoon; knowing what the row count should be takes this whole level. Get that instinct and you will catch the wrong answers that joins produce silently.

- [11 INNER JOIN](chapters/11-inner-join.md)
- [12 LEFT, RIGHT and FULL JOIN](chapters/12-left-right-and-full-join.md)
- [13 Self Joins and CROSS JOIN](chapters/13-self-joins-and-cross-join.md)
- [14 UNION, INTERSECT and EXCEPT](chapters/14-union-intersect-and-except.md)
- [15 Join Pitfalls: Fan-Out and Duplicates](chapters/15-join-pitfalls-fan-out-and-duplicates.md)

## Level 4 — Subqueries, CTEs and Views

Until now every query was one flat statement. This level is about composition: breaking a hard question into named steps you can run and check one at a time. It is the difference between SQL you can write and SQL you can maintain.

- [16 Subqueries](chapters/16-subqueries.md)
- [17 Common Table Expressions](chapters/17-common-table-expressions.md)
- [18 Recursive CTEs](chapters/18-recursive-ctes.md)
- [19 Views and Materialisation](chapters/19-views-and-materialisation.md)

## Level 5 — Window Functions

The level that separates querying a database from analysing one. Window functions answer every compared-with, so-far, since-last-time and top-N-of-each question, and they are the most common topic in data interviews.

- [20 The OVER Clause](chapters/20-the-over-clause.md)
- [21 Ranking Rows](chapters/21-ranking-rows.md)
- [22 LAG, LEAD and Period-over-Period](chapters/22-lag-lead-and-period-over-period.md)
- [23 Frames, Running Totals and Moving Averages](chapters/23-frames-running-totals-and-moving-averages.md)
- [24 Window Patterns Interviewers Ask For](chapters/24-window-patterns-interviewers-ask-for.md)

## Level 6 — Building, Changing and Tuning

Now you own the database: design tables that refuse bad data, change rows safely, make queries fast — then use it all for the analyses data scientists are hired for: cohorts, experiments and features.

- [25 Creating Tables and Constraints](chapters/25-creating-tables-and-constraints.md)
- [26 INSERT, UPDATE, DELETE and UPSERT](chapters/26-insert-update-delete-and-upsert.md)
- [27 Transactions and ACID](chapters/27-transactions-and-acid.md)
- [28 Indexes and the Query Planner](chapters/28-indexes-and-the-query-planner.md)
- [29 Data Modelling: Normal Forms and Star Schemas](chapters/29-data-modelling-normal-forms-and-star-schemas.md)
- [30 Writing SQL People Can Read](chapters/30-writing-sql-people-can-read.md)
- [31 Analytics Patterns: Cohorts, Retention and RFM](chapters/31-analytics-patterns-cohorts-retention-and-rfm.md)
- [32 Analysing A/B Tests in SQL](chapters/32-analysing-a-b-tests-in-sql.md)
- [33 SQL for Data Science and Applied Science Interviews](chapters/33-sql-for-data-science-and-applied-science-interviews.md)

## Appendix — Reference

Everything you will want to look up again: every function used in the book, how each dialect spells it, copy-ready templates for the common patterns, a list of problems to practise on, and the complete sample database.

- [A.1 Function Reference](chapters/A.1-function-reference.md)
- [A.2 Dialect Translation Table](chapters/A.2-dialect-translation-table.md)
- [A.3 Query Template Library](chapters/A.3-query-template-library.md)
- [A.4 Practice Roadmap (150 problems)](chapters/A.4-practice-roadmap-150-problems.md)
- [A.5 The shop Database](chapters/A.5-the-shop-database.md)
- [A.6 Interview Checklist and Glossary](chapters/A.6-interview-checklist-and-glossary.md)
