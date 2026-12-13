# A.6 Interview Checklist and Glossary

<sub>Appendix · Reference · [Contents](../README.md)</sub>

### Before you write anything

1. Restate the question in your own words, and ask about ties, NULLs, time zones and what "distinct" means.
2. Ask for — or write down — the table shapes and keys. Which columns are unique?
3. Say the **grain** of the answer: one row per what?
4. Outline the steps as named CTEs before writing SQL.

### While you write

1. Join along keys; say aloud whether each join is one-to-one or one-to-many.
2. Pre-aggregate before joining a second one-to-many table.
3. Right-table conditions of a `LEFT JOIN` go in `ON`.
4. `100.0 *` and `NULLIF` in every ratio.
5. Half-open date ranges.
6. A unique tiebreaker in every ranking `ORDER BY`.

### After you write

1. Walk a tiny example through it: an empty group, a tie, a NULL.
2. Predict the row count and say it.
3. Mention the index or partition that makes it fast at scale.
4. Offer the alternative you did not choose (`RANK` vs `ROW_NUMBER`, `EXISTS` vs `JOIN`) and why.

### Glossary

| Term | Meaning |
|---|---|
| ACID | atomicity, consistency, isolation, durability — the transaction guarantees |
| Aggregate | a function that folds many rows into one value (`SUM`, `COUNT`) |
| Anti-join | rows of A with no match in B (`LEFT JOIN ... IS NULL`, `NOT EXISTS`) |
| Cardinality | the number of distinct values in a column, or rows in a result |
| Cohort | a group defined by when its members first did something |
| Correlated subquery | a subquery that references the outer row |
| Covering index | an index containing every column a query needs |
| CTE | a named subquery introduced with `WITH` |
| DDL / DML / DQL | statements that define structure / change data / query data |
| Dimension | a descriptive table in a star schema (customer, product, date) |
| Fact | an event table in a star schema, at a declared grain |
| Fan-out | row multiplication caused by joining a one-to-many relationship |
| Foreign key | a column holding another table's primary key |
| Frame | the rows a window function considers for the current row |
| Grain | what one row of a table or result represents |
| Index | a sorted auxiliary structure that makes lookups O(log n) |
| Leakage | information from after the prediction time getting into features |
| Materialise | store a query's result rather than recomputing it |
| Normal form | a design rule removing a kind of redundancy (1NF, 2NF, 3NF) |
| Partition (window) | the independent group of rows a window function runs over |
| Primary key | the unique, non-NULL identity of a row |
| Sargable | a predicate the engine can answer by seeking an index |
| SCD | slowly changing dimension — how a dimension keeps history |
| Self join | a table joined to itself under two aliases |
| Spine | a generated complete list of dates (or keys) to join onto |
| SRM | sample-ratio mismatch — an A/B split that differs from its design |
| Three-valued logic | TRUE, FALSE and UNKNOWN; NULL comparisons give UNKNOWN |
| Window function | a function over related rows that keeps every row |

---

[← A.5 The shop Database](A.5-the-shop-database.md) · [Contents](../README.md)
