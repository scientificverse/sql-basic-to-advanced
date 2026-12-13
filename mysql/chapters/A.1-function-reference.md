# A.1 Function Reference

<sub>Appendix · Reference · [Contents](../README.md)</sub>

### Text

| Function | Does | Notes |
|---|---|---|
| `CHAR_LENGTH(s)` / `LENGTH(s)` | characters / **bytes** | use `CHAR_LENGTH` for validation |
| `UPPER(s)` `LOWER(s)` | change case | rarely needed to compare: the default collation ignores case |
| `TRIM(s)`, `TRIM(BOTH 'x' FROM s)` | strip spaces / chosen characters | also `LEADING`, `TRAILING` |
| `SUBSTR(s, start, len)` | a piece, start at **1** | position 0 returns `''` |
| `LEFT(s, n)` `RIGHT(s, n)` | first / last n characters |  |
| `INSTR(s, t)` / `LOCATE(t, s)` | position of t (0 if absent) | note the argument order |
| `SUBSTRING_INDEX(s, sep, n)` | before the n-th sep (n &lt; 0: after, from the right) | MySQL's splitter |
| `REPLACE(s, a, b)` | replace all a by b |  |
| `CONCAT(a, b, ...)` | join text; NULL if any argument is NULL | `\|\|` means OR in MySQL |
| `CONCAT_WS(sep, a, b, ...)` | join with a separator, **skipping NULLs** |  |
| `LPAD(s, n, c)` `RPAD` | pad to length n |  |
| `FORMAT(x, 2)` | `1,234.50` — text for display | never for arithmetic |
| `s REGEXP p`, `REGEXP_REPLACE` | regular expressions | MySQL 8 ICU regex |
| `GROUP_CONCAT(x ORDER BY y SEPARATOR ', ')` | join a group's values | cut at 1,024 chars unless `group_concat_max_len` is raised |

### Numbers

| Function | Does | Notes |
|---|---|---|
| `a / b` | division, always decimal | `7 / 2` = 3.5000; scale = dividend's + 4 |
| `a DIV b`, `a % b`, `MOD(a, b)` | integer division, remainder |  |
| `ROUND(x, n)` | round to n places | DECIMAL: half away from zero; DOUBLE: half to even |
| `TRUNCATE(x, n)` | cut to n places | toward zero |
| `CEIL` `FLOOR` `ABS` `SIGN` |  | `FLOOR(-2.5)` = −3 |
| `SQRT` `POWER` `EXP` `LN` `LOG10` | maths | return DOUBLE |
| `CAST(x AS SIGNED / UNSIGNED / DECIMAL(10,2) / CHAR / DATE)` | convert | `AS SIGNED` rounds; bad text → 0 + warning |
| `RAND()`, `CRC32(x)` | random number; a stable hash | never `ORDER BY RAND()` at scale |

### Dates

| Function | Example | Result |
|---|---|---|
| `CURDATE()` `NOW()` | today, now | avoid in reproducible reports |
| `DATE(x)` `TIME(x)` | `DATE('2024-03-05 14:30')` | `2024-03-05` |
| `YEAR` `MONTH` `DAY` `QUARTER` | `MONTH('2024-03-05')` | `3` (a number) |
| `DAYNAME` `DAYOFWEEK` `WEEKDAY` | `DAYOFWEEK('2024-03-05')` | `3` (1 = Sunday); `WEEKDAY` 0 = Monday |
| `DATE_FORMAT(d, fmt)` | `DATE_FORMAT(d, '%Y-%m')` | `2024-03` (text) |
| `d + INTERVAL n unit` | `'2024-01-31' + INTERVAL 1 MONTH` | `2024-02-29` (clamped) |
| `DATEDIFF(a, b)` | `DATEDIFF('2024-03-01','2024-02-01')` | `29` days |
| `TIMESTAMPDIFF(unit, a, b)` | `TIMESTAMPDIFF(MINUTE, t1, t2)` | whole units from a to b |
| `LAST_DAY(d)` | `LAST_DAY('2024-02-10')` | `2024-02-29` |
| `STR_TO_DATE(s, fmt)` | `STR_TO_DATE('05/03/2024','%d/%m/%Y')` | `2024-03-05` |
| `PERIOD_DIFF(p1, p2)` | `PERIOD_DIFF(202403, 202401)` | `2` months |
| format codes | `%Y %m %d %H %i %s %M %W %w %x %v` | `%i` = minutes, `%M` = month name |

### NULL handling and conditionals

| Function | Does |
|---|---|
| `COALESCE(a, b, ...)` | first non-NULL argument |
| `IFNULL(a, b)` | two-argument COALESCE |
| `NULLIF(a, b)` | NULL if a = b, else a — the division guard |
| `IF(cond, a, b)` | inline if |
| `CASE WHEN ... THEN ... ELSE ... END` | if / else if / else |
| `x IS NULL` / `IS NOT NULL` | the only NULL tests |
| `a <=> b` | NULL-safe equality: TRUE when both are NULL |

### Aggregates and window functions

| Function | Kind | Notes |
|---|---|---|
| `COUNT(*)` `COUNT(x)` `COUNT(DISTINCT x)` | aggregate | rows / non-NULL / distinct non-NULL |
| `SUM` `AVG` `MIN` `MAX` | aggregate / window | ignore NULL; `SUM` of nothing is NULL |
| `SUM(condition)` | aggregate | MySQL's conditional count (no `FILTER`) |
| `ANY_VALUE(x)` | aggregate | explicitly *any* value of the group |
| `STDDEV_SAMP` `VAR_SAMP` | aggregate | sample standard deviation / variance |
| `ROW_NUMBER()` `RANK()` `DENSE_RANK()` | window | ties: distinct / gap / no gap; names are reserved |
| `NTILE(n)` `PERCENT_RANK()` `CUME_DIST()` | window | buckets and relative position |
| `LAG(x, n, d)` `LEAD(x, n, d)` | window | need `ORDER BY`; ignore the frame |
| `FIRST_VALUE` `LAST_VALUE` `NTH_VALUE` | window | `LAST_VALUE` needs a full frame |
| `GROUPING(col)` | with `WITH ROLLUP` | 1 on a subtotal row |

---

[← 33 SQL for Data Science and Applied Science Interviews](33-sql-for-data-science-and-applied-science-interviews.md) · [Contents](../README.md) · [A.2 Dialect Translation Table →](A.2-dialect-translation-table.md)
