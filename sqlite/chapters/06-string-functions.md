# 6 String Functions

<sub>Level 2 · Functions and Grouping · [Contents](../README.md)</sub>

Real text data is messy: trailing spaces, mixed case, names stuck together, codes buried inside longer codes. These functions are how you clean it in the query instead of in a spreadsheet afterwards.

**In this chapter you will learn**

- Length, case, trimming and padding
- Cutting text up: `SUBSTR`, `INSTR`, splitting a full name
- Replacing, searching and pattern matching
- Why text functions in `WHERE` are a performance problem

## 1. The everyday set

```sql
SELECT name,
       LENGTH(name)              AS len,
       UPPER(name)               AS upper,
       LOWER(category)           AS lower,
       SUBSTR(name, 1, 5)        AS first_5,
       SUBSTR(name, -4)          AS last_4
FROM   products
ORDER  BY product_id
LIMIT  5;
```

<sub><b>Result</b></sub>

```text
┌─────────────────────────┬─────┬─────────────────────────┬─────────────┬─────────┬────────┐
│ name                    │ len │ upper                   │ lower       │ first_5 │ last_4 │
├─────────────────────────┼─────┼─────────────────────────┼─────────────┼─────────┼────────┤
│ Clean Code              │  10 │ CLEAN CODE              │ books       │ Clean   │ Code   │
│ SQL Puzzles             │  11 │ SQL PUZZLES             │ books       │ SQL P   │ zles   │
│ Deep Learning           │  13 │ DEEP LEARNING           │ books       │ Deep    │ ning   │
│ Noise Cancelling Headp… │  27 │ NOISE CANCELLING HEADP… │ electronics │ Noise   │ ones   │
│ Mechanical Keyboard     │  19 │ MECHANICAL KEYBOARD     │ electronics │ Mecha   │ oard   │
└─────────────────────────┴─────┴─────────────────────────┴─────────────┴─────────┴────────┘
(5 rows)
```

| Function | What it does | Example → result |
|---|---|---|
| `LENGTH(s)` | number of characters | `LENGTH('Yoga Mat')` → 8 |
| `UPPER(s)` / `LOWER(s)` | change case | `UPPER('abc')` → `ABC` |
| `TRIM(s)` | remove spaces from both ends | `TRIM('  x  ')` → `x` |
| `LTRIM` / `RTRIM` | remove from one end | `RTRIM('x  ')` → `x` |
| `SUBSTR(s, start, len)` | a piece; **start is 1, not 0** | `SUBSTR('Chennai',1,4)` → `Chen` |
| `SUBSTR(s, -n)` | the last n characters | `SUBSTR('Chennai',-3)` → `nai` |
| `INSTR(s, find)` | position of `find`, or 0 | `INSTR('a@b.com','@')` → 2 |
| `REPLACE(s, a, b)` | replace every `a` with `b` | `REPLACE('a-b','-','_')` → `a_b` |
| `s1 \|\| s2` | join text | `'a' \|\| 'b'` → `ab` |

> [!WARNING]
> **SQL strings are 1-indexed.** `SUBSTR(s, 1, 3)` is the first three characters. Every programmer coming from Python writes `SUBSTR(s, 0, 3)` once and gets a surprise — in SQLite that returns only two characters.

```sql
SELECT SUBSTR('Chennai', 1, 3) AS one_based,
       SUBSTR('Chennai', 0, 3) AS zero_is_a_trap,
       SUBSTR('Chennai', 4)    AS from_4_to_end;
```

<sub><b>Result</b></sub>

```text
┌───────────┬────────────────┬───────────────┐
│ one_based │ zero_is_a_trap │ from_4_to_end │
├───────────┼────────────────┼───────────────┤
│ Che       │ Ch             │ nnai          │
└───────────┴────────────────┴───────────────┘
(1 row)
```

## 2. Splitting a value apart

A classic task: an email column, and you want the part before the `@` and the domain after it. The pattern is always *find the separator, then cut around it*.

**Splitting an email**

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
┌─────────────────────┬─────────────┬────────────┬─────────────┐
│ email               │ at_position │ local_part │ domain      │
├─────────────────────┼─────────────┼────────────┼─────────────┤
│ anushka@example.com │           8 │ anushka    │ example.com │
│ ben@example.com     │           4 │ ben        │ example.com │
│ chen@example.com    │           5 │ chen       │ example.com │
│ elena@example.com   │           6 │ elena      │ example.com │
│ farah@example.com   │           6 │ farah      │ example.com │
└─────────────────────┴─────────────┴────────────┴─────────────┘
(5 rows)
```

| Code | What the database does |
|---|---|
| `INSTR(email, '@') AS at_position,` | where is the separator? Returns 0 if it is not there. |
| `SUBSTR(email, 1, INSTR(...) - 1)` | from character 1, for (position − 1) characters: everything *before* the `@`. |
| `SUBSTR(email, INSTR(...) + 1)` | from just after the `@` to the end: no length argument means "all the rest". |
| `WHERE email IS NOT NULL` | essential — every one of these functions returns NULL for a NULL input, and `SUBSTR(NULL, ...)` would quietly give NULL rows. |

**Splitting a full name on the first space**

```sql
SELECT name,
       SUBSTR(name, 1, INSTR(name, ' ') - 1) AS first_name,
       SUBSTR(name, INSTR(name, ' ') + 1)    AS last_name
FROM   customers
ORDER  BY customer_id
LIMIT  4;
```

<sub><b>Result</b></sub>

```text
┌─────────────┬────────────┬───────────┐
│ name        │ first_name │ last_name │
├─────────────┼────────────┼───────────┤
│ Anushka Rao │ Anushka    │ Rao       │
│ Ben Carter  │ Ben        │ Carter    │
│ Chen Wei    │ Chen       │ Wei       │
│ Divya Menon │ Divya      │ Menon     │
└─────────────┴────────────┴───────────┘
(4 rows)
```

> [!NOTE]
> This breaks on a middle name, a single-word name, or a name with two spaces. That is not a SQL weakness — it is a *data model* weakness. If you need first and last names separately, store them as two columns. Parsing a composite column is a repair job, not a design.

## 3. Cleaning and standardising

**Four spellings of one city — and how to make them agree**

```sql
WITH messy(raw) AS (
  VALUES ('  Chennai  '), ('CHENNAI'), ('chennai'), ('Chennai'), ('Chen nai')
)
SELECT raw,
       TRIM(raw)                                  AS trimmed,
       LOWER(TRIM(raw))                           AS normalised,
       REPLACE(LOWER(TRIM(raw)), ' ', '')         AS squashed,
       LENGTH(raw)                                AS raw_len
FROM   messy;
```

<sub><b>Result</b></sub>

```text
┌─────────────┬──────────┬────────────┬──────────┬─────────┐
│ raw         │ trimmed  │ normalised │ squashed │ raw_len │
├─────────────┼──────────┼────────────┼──────────┼─────────┤
│   Chennai   │ Chennai  │ chennai    │ chennai  │      11 │
│ CHENNAI     │ CHENNAI  │ chennai    │ chennai  │       7 │
│ chennai     │ chennai  │ chennai    │ chennai  │       7 │
│ Chennai     │ Chennai  │ chennai    │ chennai  │       7 │
│ Chen nai    │ Chen nai │ chen nai   │ chennai  │       8 │
└─────────────┴──────────┴────────────┴──────────┴─────────┘
(5 rows)
```

`VALUES (...), (...)` builds a small table out of thin air. It is the fastest way to test an expression on data you invent, and you will use it constantly while debugging.

> [!IMPORTANT]
> The standard cleaning sandwich is `LOWER(TRIM(x))`. Apply it consistently on **both** sides of any comparison, or store the column already clean. Chapter 29 argues for cleaning on the way *in* rather than on every query out.

**Grouping on the cleaned value, not the raw one**

```sql
SELECT   LOWER(TRIM(city)) AS clean_city, COUNT(*) AS n
FROM     customers
WHERE    city IS NOT NULL
GROUP BY LOWER(TRIM(city))
ORDER BY n DESC, clean_city
LIMIT    5;
```

<sub><b>Result</b></sub>

```text
┌────────────┬───┐
│ clean_city │ n │
├────────────┼───┤
│ chennai    │ 3 │
│ berlin     │ 1 │
│ cairo      │ 1 │
│ delhi      │ 1 │
│ dubai      │ 1 │
└────────────┴───┘
(5 rows)
```

### Padding and formatting

```sql
SELECT order_id,
       printf('%06d', order_id)        AS padded_id,
       printf('%.2f', 1234.5)          AS money,
       printf('%-12s|', status)        AS left_aligned,
       SUBSTR('0000' || order_id, -6)  AS portable_pad
FROM   orders
ORDER  BY order_id
LIMIT  3;
```

<sub><b>Result</b></sub>

```text
┌──────────┬───────────┬─────────┬───────────────┬──────────────┐
│ order_id │ padded_id │ money   │ left_aligned  │ portable_pad │
├──────────┼───────────┼─────────┼───────────────┼──────────────┤
│     1000 │    001000 │ 1234.50 │ pending     | │       001000 │
│     1001 │    001001 │ 1234.50 │ completed   | │       001001 │
│     1002 │    001002 │ 1234.50 │ pending     | │       001002 │
└──────────┴───────────┴─────────┴───────────────┴──────────────┘
(3 rows)
```

| Task | SQLite | PostgreSQL | MySQL |
|---|---|---|---|
| Format a number | `printf('%.2f', x)` | `to_char(x,'FM999.00')` | `FORMAT(x, 2)` |
| Pad left | `printf('%06d', x)` | `LPAD(x::text, 6, '0')` | `LPAD(x, 6, '0')` |
| Position of substring | `INSTR(s, t)` | `POSITION(t IN s)` | `LOCATE(t, s)` |
| Split on a delimiter | `recursive CTE` | `SPLIT_PART(s, '-', 2)` | `SUBSTRING_INDEX(s,'-',2)` |
| Regex match | `not built in` | `s ~ '^[0-9]+$'` | `s REGEXP '^[0-9]+$'` |

## 4. Text in WHERE: correctness and speed

**Case-insensitive contains — correct, but it reads every row**

```sql
SELECT name, category
FROM   products
WHERE  LOWER(name) LIKE '%key%'
ORDER  BY name;
```

<sub><b>Result</b></sub>

```text
┌─────────────────────┬─────────────┐
│ name                │ category    │
├─────────────────────┼─────────────┤
│ Mechanical Keyboard │ electronics │
└─────────────────────┴─────────────┘
(1 row)
```

`LOWER(name)` must be computed for every row before the comparison, so no index on `name` can help. On 14 products that is irrelevant. On 14 million it is the whole query.

| Goal | Slow but obvious | Fast |
|---|---|---|
| Case-insensitive equality | `WHERE LOWER(email) = 'x@y.com'` | store lowercase, or index `LOWER(email)` |
| Starts with | `WHERE SUBSTR(n,1,5) = 'Clean'` | `WHERE n LIKE 'Clean%'` (index-friendly) |
| Contains | `WHERE n LIKE '%board%'` | full-text index (`FTS5` in SQLite, `tsvector` in Postgres) |
| Ends with | `WHERE n LIKE '%Mat'` | index a reversed copy of the column |

> [!TIP]
> `LIKE 'prefix%'` is the one pattern a normal B-tree index can serve, because the index is sorted and all the matches sit next to each other. Everything with a leading `%` needs a different kind of index — that is what full-text search is for.

#### ✗ Assuming `SUBSTR` starts at 0

**Wrong**

```sql
SUBSTR(name, 0, 3)
```

**Right**

```sql
SUBSTR(name, 1, 3)
```

SQL strings start at 1. The zero version returns one character fewer than you expect.

#### ✗ Comparing text without normalising

**Wrong**

```sql
WHERE city = 'chennai'
```

**Right**

```sql
WHERE LOWER(TRIM(city)) = 'chennai'
```

Real data has `'Chennai'`, `'CHENNAI'` and `' Chennai '`. Normalise both sides — or better, clean the column once at load time.

#### ✗ Forgetting NULL

**Wrong**

```sql
SUBSTR(email, INSTR(email,'@')+1)
```

**Right**

```sql
CASE WHEN email IS NULL THEN NULL
     WHEN INSTR(email,'@') = 0 THEN NULL
     ELSE SUBSTR(email, INSTR(email,'@')+1)
END
```

`INSTR` returns 0 when the character is missing, and `SUBSTR(s, 1)` then returns the whole string — so a malformed email silently becomes its own 'domain'.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `EASY` What does `SUBSTR('database', 5, 4)` return?

**Q2.** `EASY` Predict the result.

```sql
SELECT LENGTH('  hi  ') AS a, LENGTH(TRIM('  hi  ')) AS b, TRIM('xxhixx','x') AS c;
```

**Q3.** `CODE` Write a query listing each customer's email domain and how many customers use it.

**Q4.** `MEDIUM` Why can `WHERE name LIKE 'Clean%'` use an index while `WHERE name LIKE '%Code'` cannot?

### Interview Corner: What interviewers ask

**Q: How do you make a text comparison case-insensitive?**

**A:** Normalise both sides (`LOWER(a) = LOWER(b)`), use a case-insensitive collation on the column, or use `ILIKE` in PostgreSQL. For performance, store the normalised form or index the expression, because wrapping the column kills index usage.

**Q: How would you extract the domain from an email in SQL?**

**A:** `SUBSTR(email, INSTR(email,'@') + 1)` in SQLite, `SPLIT_PART(email,'@',2)` in PostgreSQL, `SUBSTRING_INDEX(email,'@',-1)` in MySQL. Guard for NULL and for a missing `@` first.

**Q: Should data cleaning live in the query or in the pipeline?**

**A:** In the pipeline. Cleaning in every query means the same logic is written fifty times, drifts apart, and costs CPU on every read. Clean once on write, or materialise a clean layer — chapter 29.

### Cheat Sheet: Revise this in 60 seconds

- **Length / case** — `LENGTH`, `UPPER`, `LOWER`
- **Trim** — `TRIM`, `LTRIM`, `RTRIM`; `TRIM(s, chars)` strips any of them
- **Cut** — `SUBSTR(s, start, len)` — **start = 1**; negative start = from the end
- **Find** — `INSTR(s, t)` → position or 0
- **Replace / join** — `REPLACE(s,a,b)`, `a || b`
- **Format** — `printf('%06d', n)`, `printf('%.2f', x)`
- **Clean** — `LOWER(TRIM(x))` on both sides, consistently
- **Test values** — `WITH t(c) AS (VALUES ('a'),('b'))`
- **Index-friendly** — `LIKE 'x%'` yes; `LIKE '%x'` no; `LOWER(col) = ...` no

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

`base`. Start at character 5 (`b`), take 4 characters.

</details>

<details><summary><b>Q2</b> answer</summary>

6, 2, and `hi`. The two-argument `TRIM(s, chars)` strips any of the given characters from both ends — handy for stripping quotes or zeros.

<sub><b>Result</b></sub>

```text
┌───┬───┬────┐
│ a │ b │ c  │
├───┼───┼────┤
│ 6 │ 2 │ hi │
└───┴───┴────┘
(1 row)
```

</details>

<details><summary><b>Q3</b> answer</summary>

```sql
SELECT   SUBSTR(email, INSTR(email, '@') + 1) AS domain,
         COUNT(*) AS customers
FROM     customers
WHERE    email IS NOT NULL
GROUP BY SUBSTR(email, INSTR(email, '@') + 1)
ORDER BY customers DESC;
```

<sub><b>Result</b></sub>

```text
┌─────────────┬───────────┐
│ domain      │ customers │
├─────────────┼───────────┤
│ example.com │        18 │
└─────────────┴───────────┘
(1 row)
```

</details>

<details><summary><b>Q4</b> answer</summary>

A B-tree index stores values in sorted order, so every value starting with `Clean` is in one contiguous block the engine can seek to. Values *ending* in `Code` are scattered all over that order, so the engine has to look at all of them.

</details>

---

[← 5 CASE and Conditional Expressions](05-case-and-conditional-expressions.md) · [Contents](../README.md) · [7 Dates and Times →](07-dates-and-times.md)
