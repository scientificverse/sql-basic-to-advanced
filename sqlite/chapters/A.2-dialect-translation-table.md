# A.2 Dialect Translation Table

<sub>Appendix · Reference · [Contents](../README.md)</sub>

The same idea in six engines. When a query from this book fails elsewhere, the fix is almost always on this page.

| Task | SQLite | PostgreSQL | MySQL 8 |
|---|---|---|---|
| Limit / offset | `LIMIT n OFFSET m` | `LIMIT n OFFSET m` | `LIMIT m, n` |
| Concatenate | `a \|\| b` | `a \|\| b` | `CONCAT(a, b)` |
| Identifier quotes | `"col"` | `"col"` | `` `col` `` |
| Case-insensitive LIKE | `LIKE` (ASCII) | `ILIKE` | `LIKE` (collation) |
| Today | `DATE('now')` | `CURRENT_DATE` | `CURDATE()` |
| Truncate to month | `strftime('%Y-%m', d)` | `DATE_TRUNC('month', d)` | `DATE_FORMAT(d, '%Y-%m-01')` |
| Add days | `DATE(d, '+7 days')` | `d + INTERVAL '7 days'` | `DATE_ADD(d, INTERVAL 7 DAY)` |
| Days between | `JULIANDAY(a)-JULIANDAY(b)` | `a - b` | `DATEDIFF(a, b)` |
| Cast | `CAST(x AS INTEGER)` | `x::int` | `CAST(x AS SIGNED)` |
| Upsert | `ON CONFLICT DO UPDATE` | `ON CONFLICT DO UPDATE` | `ON DUPLICATE KEY UPDATE` |
| Returning | `RETURNING` (3.35+) | `RETURNING` | — |
| Full outer join | 3.39+ | yes | emulate with UNION ALL |
| Rollup | — | `GROUP BY ROLLUP(a)` | `GROUP BY a WITH ROLLUP` |
| Series | recursive CTE | `generate_series` | recursive CTE |
| Median | window trick | `PERCENTILE_CONT(0.5)` | window trick |
| String aggregate | `GROUP_CONCAT(x, ',')` | `STRING_AGG(x, ',')` | `GROUP_CONCAT(x)` |
| Boolean | 0 / 1 | `TRUE` / `FALSE` | 0 / 1 |
| Auto id | `INTEGER PRIMARY KEY` | `GENERATED ... AS IDENTITY` | `AUTO_INCREMENT` |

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
| Approx distinct | `APPROX_COUNT_DISTINCT` | `APPROX_COUNT_DISTINCT` | `APPROX_COUNT_DISTINCT` |
| Hash for sampling | `FARM_FINGERPRINT(id)` | `HASH(id)` | `CHECKSUM(id)` |

> [!TIP]
> `QUALIFY` — available in BigQuery, Snowflake, Databricks and DuckDB — is to window functions what `HAVING` is to aggregates: `SELECT ... QUALIFY ROW_NUMBER() OVER (...) = 1` filters without a CTE. It is the single most convenient extension to standard SQL; use it where you have it, and know the CTE form for everywhere else.

---

[← A.1 Function Reference](A.1-function-reference.md) · [Contents](../README.md) · [A.3 Query Template Library →](A.3-query-template-library.md)
