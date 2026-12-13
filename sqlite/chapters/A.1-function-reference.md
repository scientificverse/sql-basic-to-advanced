# A.1 Function Reference

<sub>Appendix · Reference · [Contents](../README.md)</sub>

### Text

| Function | Does | Notes |
|---|---|---|
| `LENGTH(s)` | character count | MySQL `CHAR_LENGTH` for characters, `LENGTH` for bytes |
| `UPPER(s)` `LOWER(s)` | change case |  |
| `TRIM(s)` `LTRIM` `RTRIM` | strip spaces (or given chars) | `TRIM(s, 'x')` in SQLite |
| `SUBSTR(s, start, len)` | a piece, start at **1** | Postgres/MySQL also `SUBSTRING` |
| `INSTR(s, t)` | position of t (0 if absent) | Postgres `POSITION(t IN s)` |
| `REPLACE(s, a, b)` | replace all a by b |  |
| `a \|\| b` | concatenate | MySQL `CONCAT(a, b)`; NULL poisons `\|\|` |
| `printf(fmt, ...)` | format | Postgres `to_char`/`format`, MySQL `FORMAT` |
| `s LIKE p` | pattern, `%` and `_` | Postgres case-sensitive; `ILIKE` is not |
| `GROUP_CONCAT(s, sep)` | join a group's values | Postgres `STRING_AGG(s, sep)` |

### Numbers

| Function | Does | Notes |
|---|---|---|
| `ROUND(x, n)` | round to n places | negative n rounds to tens, hundreds... |
| `ABS` `SIGN` | absolute value, sign |  |
| `CEIL` `FLOOR` | round up / down | SQLite 3.35+ with math functions |
| `SQRT` `POWER` `EXP` `LN` `LOG10` | maths | SQLite 3.35+ with math functions |
| `x % y` | remainder | Postgres/MySQL also `MOD(x, y)` |
| `CAST(x AS INTEGER)` | convert; truncates | Postgres `x::int` |
| `RANDOM()` | random number | MySQL `RAND()`; never `ORDER BY` it at scale |

### Dates (SQLite)

| Function | Example | Result |
|---|---|---|
| `DATE(x, modifiers...)` | `DATE('2024-01-31', '+1 day')` | `2024-02-01` |
| `DATETIME(x, ...)` | `DATETIME('2024-03-05 10:00', '+90 minutes')` | `2024-03-05 11:30:00` |
| `strftime(fmt, x)` | `strftime('%Y-%m', '2024-03-05')` | `2024-03` (text!) |
| `JULIANDAY(x)` | `JULIANDAY(b) - JULIANDAY(a)` | days between, as a real |
| modifiers | `'start of month'`, `'+1 month'`, `'-7 days'`, `'weekday 1'` | chain left to right |
| format codes | `%Y %m %d %H %M %S %w %W %j` | year … weekday (0=Sun), week, day of year |

### NULL handling and conditionals

| Function | Does |
|---|---|
| `COALESCE(a, b, ...)` | first non-NULL argument |
| `NULLIF(a, b)` | NULL if a = b, else a — the division guard |
| `IFNULL(a, b)` / `NVL(a, b)` | two-argument COALESCE (SQLite, MySQL / Oracle) |
| `CASE WHEN ... THEN ... ELSE ... END` | if / else if / else |
| `IIF(cond, a, b)` | inline if (SQLite, SQL Server) |
| `x IS NULL` / `IS NOT NULL` | the only NULL tests |
| `a IS NOT DISTINCT FROM b` | NULL-safe equality (Postgres; SQLite: `a IS b`) |

### Aggregates and window functions

| Function | Kind | Notes |
|---|---|---|
| `COUNT(*)` `COUNT(x)` `COUNT(DISTINCT x)` | aggregate | rows / non-NULL / distinct non-NULL |
| `SUM` `AVG` `MIN` `MAX` | aggregate / window | ignore NULL; `SUM` of nothing is NULL |
| `... FILTER (WHERE cond)` | modifier | Postgres, SQLite; MySQL: use CASE |
| `ROW_NUMBER()` `RANK()` `DENSE_RANK()` | window | ties: distinct / gap / no gap |
| `NTILE(n)` `PERCENT_RANK()` `CUME_DIST()` | window | buckets and relative position |
| `LAG(x, n, d)` `LEAD(x, n, d)` | window | need `ORDER BY`; ignore the frame |
| `FIRST_VALUE` `LAST_VALUE` `NTH_VALUE` | window | `LAST_VALUE` needs a full frame |
| `PERCENTILE_CONT(p) WITHIN GROUP (ORDER BY x)` | ordered-set aggregate | Postgres, Snowflake, SQL Server; not SQLite/MySQL |

---

[← 33 SQL for Data Science and Applied Science Interviews](33-sql-for-data-science-and-applied-science-interviews.md) · [Contents](../README.md) · [A.2 Dialect Translation Table →](A.2-dialect-translation-table.md)
