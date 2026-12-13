# 30 Writing SQL People Can Read

<sub>Level 6 · Building, Changing and Tuning · [Contents](../README.md)</sub>

Most SQL is read far more often than it is written — by reviewers, by your teammates, by you in six months. This chapter is a style guide and a performance checklist in one.

**In this chapter you will learn**

- A layout that makes any query scannable
- Naming: tables, columns, aliases and CTEs
- Comments that explain *why*
- A ten-point checklist before you ship a query

## 1. Layout

**Correct, and nearly unreadable**

```sql
select c.name,count(*) as n,sum(i.quantity*i.unit_price*(1-i.discount)) as r
from customers c join orders o on o.customer_id=c.customer_id join order_items i
on i.order_id=o.order_id where o.status='completed' group by c.customer_id,c.name
having count(*)>5 order by r desc limit 3;
```

<sub><b>Result</b></sub>

```text
+---------------+----+------------+
| name          | n  | r          |
+---------------+----+------------+
| Gopal Iyer    | 12 | 42361.7000 |
| Quentin Blake |  7 | 26355.3500 |
| Divya Menon   |  8 | 25660.5000 |
+---------------+----+------------+
3 rows in set
```

**The same query, laid out**

```sql
-- Top customers by completed revenue (customers with more than 5 order lines).
SELECT   c.name,
         COUNT(*)                                             AS order_lines,
         ROUND(SUM(i.quantity * i.unit_price * (1 - i.discount)), 2) AS revenue
FROM     customers   AS c
JOIN     orders      AS o ON o.customer_id = c.customer_id
JOIN     order_items AS i ON i.order_id    = o.order_id
WHERE    o.status = 'completed'
GROUP BY c.customer_id, c.name
HAVING   COUNT(*) > 5
ORDER BY revenue DESC
LIMIT    3;
```

<sub><b>Result</b></sub>

```text
+---------------+-------------+----------+
| name          | order_lines | revenue  |
+---------------+-------------+----------+
| Gopal Iyer    |          12 | 42361.70 |
| Quentin Blake |           7 | 26355.35 |
| Divya Menon   |           8 | 25660.50 |
+---------------+-------------+----------+
3 rows in set
```

- **One clause per line**, keywords in capitals, aligned so the left edge reads like an outline.
- **One column per line** in the `SELECT` list — easy to comment out, easy to diff.
- **Aliases that mean something**: `c`, `o`, `i` for short-lived queries; `orders_2024` for CTEs.
- **Every computed column named** with `AS` — no `COUNT(*)` headers in a dashboard.
- **Joins in schema order**, each `ON` reading *child.fk = parent.pk*.

> [!NOTE]
> Leading-comma style (`, revenue` at the start of a line) and lowercase keywords are both popular and both fine. **Consistency** within a codebase matters far more than which convention you pick — use a formatter (sqlfluff, sqlfmt) and stop arguing.

## 2. Naming

| Thing | Good | Avoid |
|---|---|---|
| Tables | `orders`, `order_items` — plural nouns | `tbl_ord`, `OrderItemsTable` |
| Columns | `order_date`, `is_active`, `amount_inr` | `date`, `flag`, `amt`, `value2` |
| Booleans | `is_` / `has_` prefix | `active` (active what?) |
| Units | in the name: `amount_inr`, `duration_ms` | a bare `amount` |
| Keys | `customer_id` everywhere it appears | `cust`, `customerID`, `cid` in different tables |
| CTEs | what the step *produces*: `completed_orders` | `t1`, `temp`, `x` |

> [!IMPORTANT]
> **Name the same thing the same way in every table.** If it is `customer_id` in `orders`, it is `customer_id` in `reviews`, `events` and `payments`. That one rule makes a schema readable and makes joins nearly impossible to get wrong.

## 3. Comments that explain why

**The comment records a decision the code cannot**

```sql
WITH paid_orders AS (
    -- Earliest payment per order: order 1029 was charged twice (incident #482),
    -- and finance counts the first charge only.
    SELECT order_id, amount,
           ROW_NUMBER() OVER (PARTITION BY order_id ORDER BY paid_at, payment_id) AS rn
    FROM   payments
)
SELECT ROUND(SUM(amount), 2) AS revenue
FROM   paid_orders
WHERE  rn = 1;   -- one payment per order, see above
```

<sub><b>Result</b></sub>

```text
+-----------+
| revenue   |
+-----------+
| 265257.20 |
+-----------+
1 row in set
```

`-- join orders to payments` describes what the code already says. `-- finance counts the first charge only` records a *business rule* that is invisible in the SQL and that the next person would otherwise "fix". Write the second kind.

## 4. The pre-flight checklist

1. **Grain**: can I say in one sentence what one row of the result is?
2. **Row count**: does `COUNT(*)` match my prediction at each join?
3. **NULLs**: what happens to rows where my filter or join column is NULL?
4. **Duplicates**: is every join key I rely on actually unique on the side I think?
5. **Filters**: are row conditions in `WHERE` and group conditions in `HAVING`? Is every right-table condition of an outer join in `ON`?
6. **Division**: is every ratio decimal (`100.0`) and guarded (`NULLIF`)?
7. **Dates**: half-open ranges? Time zone stated?
8. **Ties**: does every `ORDER BY` used for ranking, paging or dedup have a unique tiebreaker?
9. **Sargable**: are indexed columns left bare in `WHERE` and `JOIN`?
10. **Sanity**: does the total reconcile with a number someone already trusts?

> [!TIP]
> The last point catches more bugs than the other nine together. Before sharing any metric, reconcile it against a known figure — last month's finance report, a dashboard, a hand count of ten rows. A number with no anchor is a guess with a decimal point.

## 5. Tuning, in order of payoff

| Do first | Then | Last resort |
|---|---|---|
| Filter earlier (`WHERE`, not `HAVING`; push filters into CTEs) | Add or reorder an index for the filter and join columns | Denormalise or materialise a summary table |
| Select only the columns you need | Pre-aggregate before joining one-to-many tables | Partition a huge table by date |
| Make predicates sargable | Replace correlated subqueries with joins or windows | Rewrite the business question so it needs less data |

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `EASY` Rename these columns well: `dt`, `amt`, `flag`, `cnt`.

**Q2.** `MEDIUM` Which checklist item does this violate? `SELECT c.name, COUNT(*) FROM customers c LEFT JOIN orders o ON ... GROUP BY c.name`.

**Q3.** `CODE` Rewrite as readable SQL with a comment explaining the business rule.

```sql
select product_id,sum(quantity) q from order_items
where discount<0.2 group by 1 order by 2 desc limit 3;
```

### Interview Corner: What interviewers ask

**Q: How do you make SQL maintainable?**

**A:** Consistent layout and naming, CTEs named for what they produce, comments for business rules, a declared grain, no `SELECT *`, and tests — at minimum row-count and uniqueness checks on the outputs (tools like dbt make these declarative).

**Q: How do you validate that a query is correct?**

**A:** Predict and check row counts per step, test NULL and duplicate cases on purpose, hand-verify a few rows end to end, and reconcile the total against an independent trusted number.

### Cheat Sheet: Revise this in 60 seconds

- **Layout** — one clause per line, one column per line, keywords aligned
- **Name** — plural tables, unit in column name, `is_` booleans, same key name everywhere
- **CTEs** — named after what they produce
- **Comments** — the *why* — business rules, incidents, exclusions
- **Before shipping** — grain, counts, NULLs, duplicates, filters, division, dates, ties, sargability, reconciliation
- **Tuning order** — filter early → fewer columns → sargable → index → pre-aggregate → materialise
- **Tooling** — a formatter (sqlfluff) + data tests (dbt)

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

Something like `order_date`, `amount_inr`, `is_refunded`, `order_count`. A name should say what, and where it matters, in what unit.

</details>

<details><summary><b>Q2</b> answer</summary>

Two: **NULLs** — `COUNT(*)` reports 1 for customers with no orders; use `COUNT(o.order_id)`. And **grain/duplicates** — grouping by `name` alone merges two different customers who share a name; group by `customer_id` too.

</details>

<details><summary><b>Q3</b> answer</summary>

<sub><b>Result</b></sub>

```text
+------------+----+
| product_id | q  |
+------------+----+
|          9 | 26 |
|          3 | 20 |
|         12 | 18 |
+------------+----+
3 rows in set
```

```sql
-- Units sold at normal pricing: lines discounted 20%+ are promotional
-- and excluded from the demand estimate.
SELECT   product_id,
         SUM(quantity) AS units_full_price
FROM     order_items
WHERE    discount < 0.20
GROUP BY product_id
ORDER BY units_full_price DESC
LIMIT    3;
```

<sub><b>Result</b></sub>

```text
+------------+------------------+
| product_id | units_full_price |
+------------+------------------+
|          9 |               26 |
|          3 |               20 |
|         12 |               18 |
+------------+------------------+
3 rows in set
```

</details>

---

[← 29 Data Modelling: Normal Forms and Star Schemas](29-data-modelling-normal-forms-and-star-schemas.md) · [Contents](../README.md) · [31 Analytics Patterns: Cohorts, Retention and RFM →](31-analytics-patterns-cohorts-retention-and-rfm.md)
