# 6 String Functions

<sub>Level 2 · Functions and Grouping · [Contents](../README.md)</sub>

Real text data is messy: trailing spaces, mixed case, names stuck together, codes buried inside longer codes. These functions are how you clean it in the query instead of in a spreadsheet afterwards.

**In this chapter you will learn**

- Length (characters versus bytes), case, trimming and padding
- Cutting text up: `SUBSTR`, `INSTR`, and MySQL's `SUBSTRING_INDEX`
- How MySQL's collation makes comparisons ignore case — and what it does not ignore
- Why text functions in `WHERE` are a performance problem

## 1. The everyday set

```sql
SELECT name,
       CHAR_LENGTH(name)         AS chars,
       UPPER(name)               AS upper_name,
       LOWER(category)           AS lower_cat,
       SUBSTR(name, 1, 5)        AS first_5,
       RIGHT(name, 4)            AS last_4
FROM   products
ORDER  BY product_id
LIMIT  5;
```

<sub><b>Result</b></sub>

```text
+------------------------+-------+------------------------+-------------+---------+--------+
| name                   | chars | upper_name             | lower_cat   | first_5 | last_4 |
+------------------------+-------+------------------------+-------------+---------+--------+
| Clean Code             |    10 | CLEAN CODE             | books       | Clean   | Code   |
| SQL Puzzles            |    11 | SQL PUZZLES            | books       | SQL P   | zles   |
| Deep Learning          |    13 | DEEP LEARNING          | books       | Deep    | ning   |
| Noise Cancelling Head… |    27 | NOISE CANCELLING HEAD… | electronics | Noise   | ones   |
| Mechanical Keyboard    |    19 | MECHANICAL KEYBOARD    | electronics | Mecha   | oard   |
+------------------------+-------+------------------------+-------------+---------+--------+
5 rows in set
```

| Function | What it does | Example → result |
|---|---|---|
| `CHAR_LENGTH(s)` | number of **characters** | `CHAR_LENGTH('café')` → 4 |
| `LENGTH(s)` | number of **bytes** | `LENGTH('café')` → 5 (é is 2 bytes) |
| `UPPER(s)` / `LOWER(s)` | change case | `UPPER('abc')` → `ABC` |
| `TRIM(s)` | remove spaces from both ends | `TRIM('  x  ')` → `x` |
| `TRIM(BOTH 'x' FROM s)` | remove a chosen character | `TRIM(LEADING '0' FROM '007')` → `7` |
| `SUBSTR(s, start, len)` | a piece; **start is 1, not 0** | `SUBSTR('Chennai',1,4)` → `Chen` |
| `LEFT(s, n)` / `RIGHT(s, n)` | the first / last n characters | `RIGHT('Chennai',3)` → `nai` |
| `INSTR(s, find)` | position of `find`, or 0 | `INSTR('a@b.com','@')` → 2 |
| `SUBSTRING_INDEX(s, sep, n)` | everything before the n-th `sep` | `SUBSTRING_INDEX('a.b.c','.',2)` → `a.b` |
| `REPLACE(s, a, b)` | replace every `a` with `b` | `REPLACE('a-b','-','_')` → `a_b` |
| `CONCAT(a, b, ...)` | join text | `CONCAT('a', 'b')` → `ab` |

**Characters versus bytes**

```sql
SELECT CHAR_LENGTH('café') AS characters,
       LENGTH('café')      AS bytes;
```

<sub><b>Result</b></sub>

```text
+------------+-------+
| characters | bytes |
+------------+-------+
|          4 |     5 |
+------------+-------+
1 row in set
```

For plain English text the two agree. The moment a name contains `é`, `ñ` or Tamil script they do not — so a length *check* ("names must be at most 30 characters") must use `CHAR_LENGTH`. `LENGTH` is the one other databases use for characters, which is exactly why this catches people.

> [!WARNING]
> **SQL strings are 1-indexed.** `SUBSTR(s, 1, 3)` is the first three characters. Every programmer coming from Python writes `SUBSTR(s, 0, 3)` once — and in MySQL position 0 does not exist, so the answer is an **empty string**, with no error.

```sql
SELECT SUBSTR('Chennai', 1, 3) AS one_based,
       SUBSTR('Chennai', 0, 3) AS zero_is_a_trap,
       SUBSTR('Chennai', 4)    AS from_4_to_end,
       SUBSTR('Chennai', -3)   AS negative_from_end;
```

<sub><b>Result</b></sub>

```text
+-----------+----------------+---------------+-------------------+
| one_based | zero_is_a_trap | from_4_to_end | negative_from_end |
+-----------+----------------+---------------+-------------------+
| Che       |                | nnai          | nai               |
+-----------+----------------+---------------+-------------------+
1 row in set
```

## 2. Splitting a value apart

A classic task: an email column, and you want the part before the `@` and the domain after it. The general pattern is *find the separator, then cut around it*:

**Splitting an email — the portable way**

```sql
SELECT email,
       INSTR(email, '@')                        AS at_position,
       SUBSTR(email, 1, INSTR(email, '@') - 1)  AS local_part,
       SUBSTR(email, INSTR(email, '@') + 1)     AS domain
FROM   customers
WHERE  email IS NOT NULL
ORDER  BY customer_id
LIMIT  5;
```

<sub><b>Result</b></sub>

```text
+---------------------+-------------+------------+-------------+
| email               | at_position | local_part | domain      |
+---------------------+-------------+------------+-------------+
| anushka@example.com |           8 | anushka    | example.com |
| ben@example.com     |           4 | ben        | example.com |
| chen@example.com    |           5 | chen       | example.com |
| elena@example.com   |           6 | elena      | example.com |
| farah@example.com   |           6 | farah      | example.com |
+---------------------+-------------+------------+-------------+
5 rows in set
```

| Code | What MySQL does |
|---|---|
| `INSTR(email, '@') AS at_position,` | where is the separator? Returns 0 if it is not there. |
| `SUBSTR(email, 1, INSTR(...) - 1)` | from character 1, for (position − 1) characters: everything *before* the `@`. |
| `SUBSTR(email, INSTR(...) + 1)` | from just after the `@` to the end: no length argument means "all the rest". |
| `WHERE email IS NOT NULL` | essential — every one of these functions returns NULL for a NULL input. |

MySQL has a shortcut that makes this a one-liner. `SUBSTRING_INDEX(s, sep, n)` returns everything **before** the n-th separator; with a negative n it counts from the right and returns everything **after** it.

**The same split with SUBSTRING_INDEX**

```sql
SELECT email,
       SUBSTRING_INDEX(email, '@', 1)   AS local_part,
       SUBSTRING_INDEX(email, '@', -1)  AS domain
FROM   customers
WHERE  email IS NOT NULL
ORDER  BY customer_id
LIMIT  3;
```

<sub><b>Result</b></sub>

```text
+---------------------+------------+-------------+
| email               | local_part | domain      |
+---------------------+------------+-------------+
| anushka@example.com | anushka    | example.com |
| ben@example.com     | ben        | example.com |
| chen@example.com    | chen       | example.com |
+---------------------+------------+-------------+
3 rows in set
```

**Splitting a full name on the space**

```sql
SELECT name,
       SUBSTRING_INDEX(name, ' ', 1)  AS first_name,
       SUBSTRING_INDEX(name, ' ', -1) AS last_name
FROM   customers
ORDER  BY customer_id
LIMIT  4;
```

<sub><b>Result</b></sub>

```text
+-------------+------------+-----------+
| name        | first_name | last_name |
+-------------+------------+-----------+
| Anushka Rao | Anushka    | Rao       |
| Ben Carter  | Ben        | Carter    |
| Chen Wei    | Chen       | Wei       |
| Divya Menon | Divya      | Menon     |
+-------------+------------+-----------+
4 rows in set
```

> [!NOTE]
> This breaks on a middle name or a single-word name. That is not a SQL weakness — it is a *data model* weakness. If you need first and last names separately, store them as two columns. Parsing a composite column is a repair job, not a design.

## 3. Cleaning, and what MySQL's collation already does

Every text column has a **collation**: the rules for comparing and sorting its values. MySQL 8's default, `utf8mb4_0900_ai_ci`, is **case-insensitive** and **accent-insensitive** — but it does **not** ignore spaces. That combination decides which cleaning you need.

**Five spellings of one city**

```sql
WITH messy(raw) AS (
  VALUES ROW('  Chennai  '), ROW('CHENNAI'), ROW('chennai'), ROW('Chennai'), ROW('Chen nai')
)
SELECT raw,
       raw = 'Chennai'             AS equals_as_is,
       TRIM(raw) = 'Chennai'       AS equals_trimmed,
       CHAR_LENGTH(raw)            AS chars
FROM   messy;
```

<sub><b>Result</b></sub>

```text
+-------------+--------------+----------------+-------+
| raw         | equals_as_is | equals_trimmed | chars |
+-------------+--------------+----------------+-------+
|   Chennai   |            0 |              1 |    11 |
| CHENNAI     |            1 |              1 |     7 |
| chennai     |            1 |              1 |     7 |
| Chennai     |            1 |              1 |     7 |
| Chen nai    |            0 |              0 |     8 |
+-------------+--------------+----------------+-------+
5 rows in set
```

`VALUES ROW(...), ROW(...)` builds a small table out of thin air — MySQL's spelling of the standard `VALUES (...)`. It is the fastest way to test an expression on data you invent.

- `'CHENNAI'` and `'chennai'` already **equal** `'Chennai'`: the collation ignores case, so `LOWER` would add nothing.
- `'  Chennai  '` does not, until it is `TRIM`med: spaces are real characters.
- `'Chen nai'` never does: no collation guesses at typos. That needs `REPLACE` — or a person.

**GROUP BY ignores case too — and shows whichever spelling it met first**

```sql
WITH messy(raw) AS (
  VALUES ROW('  Chennai  '), ROW('CHENNAI'), ROW('chennai'), ROW('Chennai')
)
SELECT   raw, COUNT(*) AS n
FROM     messy
GROUP BY raw;
```

<sub><b>Result</b></sub>

```text
+-------------+---+
| raw         | n |
+-------------+---+
|   Chennai   | 1 |
| CHENNAI     | 3 |
+-------------+---+
2 rows in set
```

> [!IMPORTANT]
> In MySQL the cleaning sandwich is usually just `TRIM(x)`: the collation already treats `Chennai`, `CHENNAI` and `chennai` as the same value — in `=`, `LIKE`, `GROUP BY`, `DISTINCT` and joins. Write `LOWER(TRIM(x))` anyway when the query must also run on PostgreSQL or SQLite, which are case-sensitive. Chapter 29 argues for cleaning on the way *in*.

**Grouping on the cleaned value, not the raw one**

```sql
SELECT   TRIM(city) AS clean_city, COUNT(*) AS n
FROM     customers
WHERE    city IS NOT NULL
GROUP BY TRIM(city)
ORDER BY n DESC, clean_city
LIMIT    5;
```

<sub><b>Result</b></sub>

```text
+------------+---+
| clean_city | n |
+------------+---+
| Chennai    | 3 |
| Berlin     | 1 |
| Cairo      | 1 |
| Delhi      | 1 |
| Dubai      | 1 |
+------------+---+
5 rows in set
```

### Padding and formatting

```sql
SELECT order_id,
       LPAD(order_id, 7, '0')               AS padded_id,
       FORMAT(1234567.5, 2)                 AS with_separators,
       CONCAT(RPAD(status, 10, '.'), '|')   AS fixed_width
FROM   orders
ORDER  BY order_id
LIMIT  3;
```

<sub><b>Result</b></sub>

```text
+----------+-----------+-----------------+-------------+
| order_id | padded_id | with_separators | fixed_width |
+----------+-----------+-----------------+-------------+
|     1000 | 0001000   | 1,234,567.50    | pending...| |
|     1001 | 0001001   | 1,234,567.50    | completed.| |
|     1002 | 0001002   | 1,234,567.50    | pending...| |
+----------+-----------+-----------------+-------------+
3 rows in set
```

> [!WARNING]
> `FORMAT(x, 2)` returns **text** with thousands separators (`1,234,567.50`). It is for displaying a number, never for doing more arithmetic on it — use `ROUND(x, 2)` for that.

| Task | MySQL | PostgreSQL | SQLite |
|---|---|---|---|
| Format a number | `FORMAT(x, 2)` | `to_char(x,'FM999.00')` | `printf('%.2f', x)` |
| Pad left | `LPAD(x, 6, '0')` | `LPAD(x::text, 6, '0')` | `printf('%06d', x)` |
| Position of substring | `INSTR(s, t)` / `LOCATE(t, s)` | `POSITION(t IN s)` | `INSTR(s, t)` |
| Second part of a-b-c | `SUBSTRING_INDEX(SUBSTRING_INDEX(s,'-',2),'-',-1)` | `SPLIT_PART(s, '-', 2)` | `recursive CTE` |
| Regex match | `s REGEXP '^[0-9]+$'` | `s ~ '^[0-9]+$'` | `extension only` |
| Characters | `CHAR_LENGTH(s)` | `LENGTH(s)` | `LENGTH(s)` |

## 4. Text in WHERE: correctness and speed

**Case-insensitive 'contains' — no LOWER needed in MySQL**

```sql
SELECT name, category
FROM   products
WHERE  name LIKE '%key%'
ORDER  BY name;
```

<sub><b>Result</b></sub>

```text
+---------------------+-------------+
| name                | category    |
+---------------------+-------------+
| Mechanical Keyboard | electronics |
+---------------------+-------------+
1 row in set
```

That matched *Mechanical Keyboard* with a capital K, because the collation is case-insensitive. Adding `LOWER(name)` would not change the answer — but it would stop MySQL using an index on `name`, because the index stores `name`, not `LOWER(name)`. On 14 products that is irrelevant; on 14 million it is the whole query.

| Goal | Slow but obvious | Fast |
|---|---|---|
| Case-insensitive equality | `WHERE LOWER(email) = 'x@y.com'` | `WHERE email = 'x@y.com'` — the collation already ignores case |
| Starts with | `WHERE SUBSTR(n,1,5) = 'Clean'` | `WHERE n LIKE 'Clean%'` (index-friendly) |
| Contains a word | `WHERE n LIKE '%board%'` | a `FULLTEXT` index with `MATCH(n) AGAINST('board')` |
| Must match case exactly | `WHERE BINARY code = 'Ab12'` | a column declared `COLLATE utf8mb4_bin` |

> [!TIP]
> `LIKE 'prefix%'` is the one pattern a normal B-tree index can serve, because the index is sorted and all the matches sit next to each other. Everything with a leading `%` needs a different kind of index — in MySQL that is a `FULLTEXT` index.

#### ✗ Assuming `SUBSTR` starts at 0

**Wrong**

```sql
SUBSTR(name, 0, 3)
```

**Right**

```sql
SUBSTR(name, 1, 3)
```

MySQL strings start at 1, and position 0 returns an empty string — silently.

#### ✗ Measuring text with LENGTH

**Wrong**

```sql
WHERE LENGTH(name) > 30
```

**Right**

```sql
WHERE CHAR_LENGTH(name) > 30
```

`LENGTH` counts bytes. A 20-letter name in Tamil script is 60 bytes and would be rejected.

#### ✗ Forgetting spaces

**Wrong**

```sql
WHERE city = 'Chennai'
```

**Right**

```sql
WHERE TRIM(city) = 'Chennai'
-- or clean the column once
```

MySQL already ignores case, but `' Chennai '` is still not `'Chennai'`. Trailing and leading spaces are the most common invisible data bug there is.

#### ✗ Forgetting a missing separator

**Wrong**

```sql
SUBSTR(email, INSTR(email,'@')+1)
```

**Right**

```sql
CASE WHEN INSTR(email,'@') = 0 THEN NULL
     ELSE SUBSTRING_INDEX(email,'@',-1)
END
```

`INSTR` returns 0 when the character is missing, and `SUBSTR(s, 1)` then returns the whole string — so a malformed email silently becomes its own 'domain'.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `EASY` What does `SUBSTR('database', 5, 4)` return?

**Q2.** `EASY` Predict the result.

```sql
SELECT CHAR_LENGTH('  hi  ') AS a, CHAR_LENGTH(TRIM('  hi  ')) AS b,
       TRIM(BOTH 'x' FROM 'xxhixx') AS c, SUBSTRING_INDEX('a.b.c', '.', -2) AS d;
```

**Q3.** `CODE` Write a query listing each customer's email domain and how many customers use it.

**Q4.** `MEDIUM` A colleague writes `WHERE LOWER(city) = 'chennai'` in MySQL. Is it wrong?

**Q5.** `MEDIUM` Why can `WHERE name LIKE 'Clean%'` use an index while `WHERE name LIKE '%Code'` cannot?

### Interview Corner: What interviewers ask

**Q: How do you make a text comparison case-sensitive (or insensitive) in MySQL?**

**A:** It depends on the collation. The default `utf8mb4_0900_ai_ci` is case- and accent-insensitive. For an exact comparison use `BINARY a = b`, `a = b COLLATE utf8mb4_bin`, or declare the column with a `_bin` / `_cs` collation. In PostgreSQL it is the other way round: case-sensitive by default, `ILIKE` or `LOWER()` for insensitive.

**Q: How would you extract the domain from an email in MySQL?**

**A:** `SUBSTRING_INDEX(email, '@', -1)`. Portable alternatives: `SUBSTR(email, INSTR(email,'@') + 1)`, or `SPLIT_PART(email,'@',2)` in PostgreSQL. Guard for NULL and for a missing `@` first.

**Q: `LENGTH` versus `CHAR_LENGTH`?**

**A:** In MySQL `LENGTH` counts bytes and `CHAR_LENGTH` counts characters; they differ for any non-ASCII text in `utf8mb4`. Validation rules almost always mean characters.

**Q: Should data cleaning live in the query or in the pipeline?**

**A:** In the pipeline. Cleaning in every query means the same logic is written fifty times, drifts apart, and costs CPU on every read. Clean once on write, or materialise a clean layer — chapter 29.

### Cheat Sheet: Revise this in 60 seconds

- **Length** — `CHAR_LENGTH` = characters, `LENGTH` = bytes
- **Case** — `UPPER`, `LOWER` — rarely needed for comparing in MySQL
- **Trim** — `TRIM(s)`, `TRIM(BOTH 'x' FROM s)`, `LTRIM`, `RTRIM`
- **Cut** — `SUBSTR(s, start, len)` — **start = 1**; `LEFT`, `RIGHT`
- **Split** — `SUBSTRING_INDEX(s, sep, 1)` / `(s, sep, -1)`
- **Find / replace** — `INSTR(s, t)`, `REPLACE(s, a, b)`, `REGEXP_REPLACE`
- **Format** — `LPAD(n, 6, '0')`; `FORMAT(x, 2)` → display text
- **Collation** — `_ai_ci`: ignores case and accents, **not** spaces
- **Exact compare** — `BINARY a = b` or `COLLATE utf8mb4_bin`
- **Test values** — `WITH t(c) AS (VALUES ROW('a'), ROW('b'))`
- **Index-friendly** — `LIKE 'x%'` yes; `LIKE '%x'` no; `f(col) = ...` no

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

`base`. Start at character 5 (`b`), take 4 characters.

</details>

<details><summary><b>Q2</b> answer</summary>

6, 2, `hi` and `b.c`. `TRIM(BOTH 'x' FROM s)` strips a chosen character from both ends (also `LEADING` or `TRAILING`); a negative count in `SUBSTRING_INDEX` keeps the right-hand part.

<sub><b>Result</b></sub>

```text
+---+---+----+-----+
| a | b | c  | d   |
+---+---+----+-----+
| 6 | 2 | hi | b.c |
+---+---+----+-----+
1 row in set
```

</details>

<details><summary><b>Q3</b> answer</summary>

```sql
SELECT   SUBSTRING_INDEX(email, '@', -1) AS domain,
         COUNT(*) AS customers
FROM     customers
WHERE    email IS NOT NULL
GROUP BY domain
ORDER BY customers DESC;
```

<sub><b>Result</b></sub>

```text
+-------------+-----------+
| domain      | customers |
+-------------+-----------+
| example.com |        18 |
+-------------+-----------+
1 row in set
```

</details>

<details><summary><b>Q4</b> answer</summary>

Not wrong — it returns the right rows — but unnecessary and slower: the default collation is already case-insensitive, so `WHERE city = 'chennai'` matches the same rows and can use an index on `city`. Keep the `LOWER` only if the query must also run on a case-sensitive database.

</details>

<details><summary><b>Q5</b> answer</summary>

A B-tree index stores values in sorted order, so every value starting with `Clean` is in one contiguous block the engine can seek to. Values *ending* in `Code` are scattered all over that order, so the engine has to look at all of them.

</details>

---

[← 5 CASE and Conditional Expressions](05-case-and-conditional-expressions.md) · [Contents](../README.md) · [7 Dates and Times →](07-dates-and-times.md)
