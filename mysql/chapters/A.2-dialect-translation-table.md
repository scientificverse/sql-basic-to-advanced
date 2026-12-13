# A.2 Dialect Translation Table

<sub>Appendix · Reference · [Contents](../README.md)</sub>

The same idea in six engines. When a query from this book has to run somewhere else, the fix is almost always on this page.

| Task | MySQL 8.4 | PostgreSQL | SQLite |
|---|---|---|---|
| Limit / offset | `LIMIT n OFFSET m` or `LIMIT m, n` | `LIMIT n OFFSET m` | `LIMIT n OFFSET m` |
| Concatenate | `CONCAT(a, b)` | `a \|\| b` | `a \|\| b` |
| Identifier quotes | `` `col` `` | `"col"` | `"col"` |
| Text comparison | case-insensitive (collation) | case-sensitive; `ILIKE` | `=` sensitive, `LIKE` not |
| Integer division | `a DIV b` (`/` keeps decimals) | `a / b` on integers | `a / b` on integers |
| Today | `CURDATE()` | `CURRENT_DATE` | `DATE('now')` |
| Month bucket | `DATE_FORMAT(d, '%Y-%m')` | `DATE_TRUNC('month', d)` | `strftime('%Y-%m', d)` |
| Add days | `d + INTERVAL 7 DAY` | `d + INTERVAL '7 days'` | `DATE(d, '+7 days')` |
| Days between | `DATEDIFF(a, b)` | `a - b` | `JULIANDAY(a) - JULIANDAY(b)` |
| Cast to integer | `CAST(x AS SIGNED)` | `x::int` | `CAST(x AS INTEGER)` |
| Upsert | `ON DUPLICATE KEY UPDATE` | `ON CONFLICT DO UPDATE` | `ON CONFLICT DO UPDATE` |
| Returning | — (`LAST_INSERT_ID()`) | `RETURNING` | `RETURNING` |
| Update from another table | `UPDATE t JOIN s ... SET` | `UPDATE ... FROM` | `UPDATE ... FROM` |
| Full outer join | — (LEFT JOIN ∪ right-only) | yes | 3.39+ |
| Rollup | `WITH ROLLUP` / `ROLLUP()` | `ROLLUP`, `CUBE`, `GROUPING SETS` | — |
| Conditional aggregate | `SUM(cond)`, `CASE` | `FILTER (WHERE ...)` | `FILTER (WHERE ...)` |
| Inline table | `VALUES ROW(1), ROW(2)` | `VALUES (1), (2)` | `VALUES (1), (2)` |
| Series | recursive CTE | `generate_series` | recursive CTE |
| Median | window trick | `PERCENTILE_CONT(0.5)` | window trick |
| String aggregate | `GROUP_CONCAT(x SEPARATOR ',')` | `STRING_AGG(x, ',')` | `GROUP_CONCAT(x, ',')` |
| Auto id | `AUTO_INCREMENT` | `GENERATED ... AS IDENTITY` | `INTEGER PRIMARY KEY` |
| Transactional DDL | **no** — DDL commits | yes | yes |

| Task | BigQuery | Snowflake | SQL Server |
|---|---|---|---|
| Limit | `LIMIT n` | `LIMIT n` | `TOP n` / `OFFSET ... FETCH` |
| Truncate to month | `DATE_TRUNC(d, MONTH)` | `DATE_TRUNC('month', d)` | `DATETRUNC(month, d)` |
| Add days | `DATE_ADD(d, INTERVAL 7 DAY)` | `DATEADD(day, 7, d)` | `DATEADD(day, 7, d)` |
| Days between | `DATE_DIFF(a, b, DAY)` | `DATEDIFF(day, b, a)` | `DATEDIFF(day, b, a)` |
| Safe cast | `SAFE_CAST(x AS INT64)` | `TRY_CAST(x AS INT)` | `TRY_CAST(x AS int)` |
| Safe divide | `SAFE_DIVIDE(a, b)` | `DIV0(a, b)` | `a / NULLIF(b, 0)` |
| Filter a window | `QUALIFY rn = 1` | `QUALIFY rn = 1` | CTE + WHERE |
| Upsert | `MERGE` | `MERGE` | `MERGE` |
| Hash for sampling | `FARM_FINGERPRINT(id)` | `HASH(id)` | `CHECKSUM(id)` |

> [!TIP]
> `QUALIFY` — in BigQuery, Snowflake, Databricks and DuckDB — is to window functions what `HAVING` is to aggregates: it filters on a window result without a CTE. MySQL does not have it, so in MySQL you always use the CTE-and-filter shape from chapter 20.

---

[← A.1 Function Reference](A.1-function-reference.md) · [Contents](../README.md) · [A.3 Query Template Library →](A.3-query-template-library.md)
