# 29 Data Modelling: Normal Forms and Star Schemas

<sub>Level 6 · Building, Changing and Tuning · [Contents](../README.md)</sub>

Two opposite ways to shape tables. Normalised models make writes safe; star schemas make analytics fast and simple. A good data scientist can read both and knows why each exists.

**In this chapter you will learn**

- The anomalies a badly designed table produces
- First, second and third normal form, in plain words
- Fact tables, dimension tables and the star schema
- Slowly changing dimensions: keeping history honestly

## 1. What goes wrong in one big table

<p align="center"><img src="../images/29-data-modelling-normal-forms-and-star-1.png" alt="Quentin's city is stored three times. Clean Code's price is stored twice." width="723"></p>

<sub>Quentin's city is stored three times. Clean Code's price is stored twice.</sub>

| Anomaly | What happens in `sales_flat` |
|---|---|
| **Update anomaly** | Quentin moves to Lyon. You must update every row he appears on — miss one and the table now says he lives in two cities. |
| **Insert anomaly** | A new product with no sales yet cannot be recorded at all — there is no order row to put it on. |
| **Delete anomaly** | Delete Hana's only order and you also delete the only record that she exists and lives in Tokyo. |

> [!IMPORTANT]
> Every anomaly comes from the same cause: **one fact stored in more than one place.** Normalisation is the discipline of storing each fact exactly once.

## 2. The normal forms, in plain words

| Form | Rule | In words | Fixes |
|---|---|---|---|
| **1NF** | atomic values, no repeating groups | one value per cell; no `phone1, phone2, phone3`; no `'3,7,11'` lists | unqueryable lists |
| **2NF** | 1NF + no partial dependency on a composite key | every column depends on the **whole** key | product name stored on every order line |
| **3NF** | 2NF + no transitive dependency | non-key columns depend on the key **and nothing else** | city stored with every order |

A memorable summary: every non-key column depends on *the key, the whole key, and nothing but the key*. The `shop` database is in third normal form — that is why the customer's city lives only in `customers`, and the product's name only in `products`.

<p align="center"><img src="../images/29-data-modelling-normal-forms-and-star-2.png" alt="Left: one wide table full of repeats. Right: the same facts normalised, each stored once." width="723"></p>

<sub>Left: one wide table full of repeats. Right: the same facts normalised, each stored once.</sub>

> [!NOTE]
> Normalisation has a price: answering a question means joining the pieces back together. That price is negligible for an application reading a few rows, and real for an analyst scanning millions — which is why the next model exists.

## 3. The star schema

Analytics databases deliberately **denormalise** into a star: one central **fact** table of events or measurements, surrounded by **dimension** tables that describe them.

<p align="center"><img src="../images/29-data-modelling-normal-forms-and-star-3.png" alt="Facts are narrow and enormous (one row per sale). Dimensions are wide and small (one row per customer, per product, per " width="723"></p>

<sub>Facts are narrow and enormous (one row per sale). Dimensions are wide and small (one row per customer, per product, per day). Every analytics question is the fact table joined to a few dimensions and grouped.</sub>

**Building a tiny star from the shop data, then querying it**

```sql
CREATE TABLE dim_date AS
WITH RECURSIVE d(day) AS (
    SELECT DATE('2024-01-01') UNION ALL
    SELECT DATE(day, '+1 day') FROM d WHERE day < '2024-06-30'
)
SELECT CAST(strftime('%Y%m%d', day) AS INTEGER) AS date_key,
       day                                     AS date,
       strftime('%Y-%m', day)                  AS month,
       'Q' || ((CAST(strftime('%m', day) AS INTEGER) + 2) / 3) AS quarter,
       CASE WHEN strftime('%w', day) IN ('0', '6') THEN 'weekend'
            ELSE 'weekday' END                 AS day_type
FROM   d;

CREATE TABLE fact_sales AS
SELECT i.order_item_id                                     AS sale_id,
       CAST(strftime('%Y%m%d', o.order_date) AS INTEGER)   AS date_key,
       o.customer_id                                       AS customer_key,
       i.product_id                                        AS product_key,
       o.channel,
       i.quantity,
       ROUND(i.quantity * i.unit_price * (1 - i.discount), 2) AS revenue
FROM   order_items AS i
JOIN   orders      AS o ON o.order_id = i.order_id
WHERE  o.status = 'completed';

SELECT   d.quarter, p.category,
         SUM(f.quantity)                                          AS units,
         ROUND(SUM(f.revenue), 2)                                 AS revenue,
         ROUND(SUM(CASE WHEN d.day_type = 'weekend' THEN f.revenue END), 2) AS weekend_revenue
FROM     fact_sales  AS f
JOIN     dim_date    AS d ON d.date_key    = f.date_key
JOIN     products    AS p ON p.product_id  = f.product_key
GROUP BY d.quarter, p.category
ORDER BY d.quarter, revenue DESC;
```

<sub><b>Result</b></sub>

```text
┌─────────┬─────────────┬───────┬──────────┬─────────────────┐
│ quarter │ category    │ units │ revenue  │ weekend_revenue │
├─────────┼─────────────┼───────┼──────────┼─────────────────┤
│ Q1      │ electronics │    24 │  99312.3 │            NULL │
│ Q1      │ books       │    18 │  16173.3 │         3574.65 │
│ Q1      │ home        │    12 │  15013.3 │         4681.05 │
│ Q1      │ sports      │     8 │   8112.4 │          3237.3 │
│ Q1      │ toys        │     3 │   3257.4 │          1349.1 │
│ Q2      │ electronics │    16 │ 86379.55 │           20597 │
│ Q2      │ home        │    24 │  29072.4 │          8664.1 │
│ Q2      │ toys        │    12 │  13118.1 │            5095 │
│ Q2      │ sports      │    11 │  8779.55 │         1768.15 │
│ Q2      │ books       │    12 │   7811.1 │          2513.1 │
└─────────┴─────────────┴───────┴──────────┴─────────────────┘
(10 rows)
```

Notice how simple the final query is: no status filter to remember, no discount arithmetic, no question about which date column to use. Those decisions were made **once**, when the fact table was built — and every analyst downstream inherits the right answer.

|  | Normalised (OLTP) | Star schema (OLAP) |
|---|---|---|
| Optimised for | many small writes | few huge reads |
| Each fact stored | exactly once | repeated where useful |
| Queries | many joins, few rows | few joins, many rows |
| Typical tables | `orders`, `order_items` | `fact_sales`, `dim_date`, `dim_customer` |
| Who uses it | the application | analysts, dashboards, ML features |

## 4. Slowly changing dimensions

A customer moves from Chennai to Mumbai. Should last year's sales be reported under Chennai (where they happened) or Mumbai (where the customer is now)? How the dimension stores the change decides — and the choice has a standard set of names.

| Type | How it handles the change | History? |
|---|---|---|
| **SCD 1** | overwrite the old value | lost — all history shows Mumbai |
| **SCD 2** | close the old row, insert a new row with validity dates | **kept** — the standard |
| **SCD 3** | keep `current_city` and `previous_city` columns | one step back only |

**SCD type 2: each order joins to the version of the customer valid on that date**

```sql
CREATE TABLE dim_customer_scd2 (
    customer_key INTEGER PRIMARY KEY,
    customer_id  INTEGER NOT NULL,
    city         TEXT,
    valid_from   DATE NOT NULL,
    valid_to     DATE,                 -- NULL = still current
    is_current   INTEGER NOT NULL
);
INSERT INTO dim_customer_scd2 (customer_id, city, valid_from, valid_to, is_current) VALUES
    (16, 'Chennai', '2023-10-28', '2024-04-15', 0),
    (16, 'Mumbai',  '2024-04-15', NULL,         1);

SELECT o.order_id, o.order_date, d.city AS city_at_time_of_order
FROM   orders AS o
JOIN   dim_customer_scd2 AS d
       ON  d.customer_id = o.customer_id
       AND o.order_date >= d.valid_from
       AND (d.valid_to IS NULL OR o.order_date < d.valid_to)
WHERE  o.customer_id = 16
ORDER  BY o.order_date;
```

<sub><b>Result</b></sub>

```text
-- 2 rows affected

┌──────────┬────────────┬───────────────────────┐
│ order_id │ order_date │ city_at_time_of_order │
├──────────┼────────────┼───────────────────────┤
│     1000 │ 2024-01-06 │ Chennai               │
│     1036 │ 2024-04-15 │ Mumbai                │
│     1037 │ 2024-04-20 │ Mumbai                │
│     1042 │ 2024-05-27 │ Mumbai                │
└──────────┴────────────┴───────────────────────┘
(4 rows)
```

> [!IMPORTANT]
> The SCD 2 join is a **range join**: match on the business key *and* on the date falling inside the version's validity window. Join on `customer_id` alone and every order matches every version — fan-out again (chapter 15).

#### ✗ Storing a fact twice

**Wrong**

```sql
orders(order_id, customer_id,
       customer_city, ...)
```

**Right**

```sql
orders(order_id, customer_id, ...)
customers(customer_id, city, ...)
```

Two copies of the city will eventually disagree. In OLTP, store each fact once.

#### ✗ Joining an SCD 2 table on the key alone

**Wrong**

```sql
JOIN dim_customer_scd2 d
  ON d.customer_id = o.customer_id
```

**Right**

```sql
JOIN dim_customer_scd2 d
  ON d.customer_id = o.customer_id
 AND o.order_date >= d.valid_from
 AND (d.valid_to IS NULL
      OR o.order_date < d.valid_to)
```

Every order matches every historical version of the customer — the row count multiplies.

#### ✗ Mixing grains in one fact table

**Wrong**

```sql
fact_sales: some rows per line,
some rows per order (shipping)
```

**Right**

```sql
fact_sales      -- one row per line
fact_shipments  -- one row per order
```

A fact table must have one grain. Mixed grains make every `SUM` wrong for one kind of row.

### Practice: Your turn

Answer without running the code first. Then check the Answer Key at the end of this chapter.

**Q1.** `MEDIUM` Which normal form does `orders(order_id, customer_id, customer_name)` break?

**Q2.** `EASY` What is the grain of `fact_sales` in this chapter, and why does it matter?

**Q3.** `CODE` Write a query on this chapter's star (rebuild it in a scratch session) giving revenue by month and channel.

**Q4.** `TRICKY` When would you choose SCD type 1 over type 2?

### Interview Corner: What interviewers ask

**Q: What is normalisation and why do it?**

**A:** Organising tables so each fact is stored once — removing repeating groups (1NF), partial dependencies (2NF) and transitive dependencies (3NF). It prevents update, insert and delete anomalies in transactional systems.

**Q: What is a star schema?**

**A:** A central fact table at a declared grain, with foreign keys to small, wide dimension tables. It trades redundancy for simple, fast analytical queries: join a few dimensions, filter, group, sum.

**Q: Fact versus dimension?**

**A:** A fact records an event or measurement with numeric measures (sales, clicks) and is large and append-heavy. A dimension describes the who/what/where/when (customer, product, date) and is small and descriptive.

**Q: What is an SCD type 2?**

**A:** A dimension that keeps history by closing the old row and inserting a new version with `valid_from`/`valid_to` (and often `is_current`). Facts join to the version valid at the event's time.

### Cheat Sheet: Revise this in 60 seconds

- **Anomalies** — update / insert / delete — one fact stored twice
- **1NF** — one value per cell, no repeating groups
- **2NF** — depends on the whole key
- **3NF** — depends on nothing but the key
- **OLTP** — normalise; protect writes
- **OLAP** — star schema: fact + dimensions
- **Grain** — declare it; one grain per fact table
- **SCD 1 / 2 / 3** — overwrite / new row with validity dates / previous-value column
- **SCD 2 join** — business key **and** date inside `[valid_from, valid_to)`

### Answer Key: Check yourself (try first!)

<details><summary><b>Q1</b> answer</summary>

Third. `customer_name` depends on `customer_id`, which is not the key — a transitive dependency (`order_id → customer_id → customer_name`). Move it to `customers`.

</details>

<details><summary><b>Q2</b> answer</summary>

One row per completed order line. Every measure in it (`quantity`, `revenue`) must make sense at that grain, and any count of *orders* must be `COUNT(DISTINCT order_id)`, not `COUNT(*)`.

</details>

<details><summary><b>Q3</b> answer</summary>

The fact table already carries the channel, so only the date dimension is needed.

```sql
SELECT   substr(CAST(date_key AS TEXT), 1, 4) || '-' ||
         substr(CAST(date_key AS TEXT), 5, 2)   AS month,
         channel,
         ROUND(SUM(revenue), 2)                  AS revenue
FROM     fact_sales
GROUP BY month, channel
ORDER BY month, revenue DESC
LIMIT    8;
```

<sub><b>Result</b></sub>

```text
┌─────────┬─────────┬──────────┐
│ month   │ channel │ revenue  │
├─────────┼─────────┼──────────┤
│ 2024-01 │ mobile  │ 31354.95 │
│ 2024-01 │ web     │  2436.15 │
│ 2024-02 │ web     │  45939.5 │
│ 2024-02 │ mobile  │  14870.2 │
│ 2024-03 │ web     │  33008.2 │
│ 2024-03 │ mobile  │  14259.7 │
│ 2024-04 │ mobile  │ 40065.65 │
│ 2024-04 │ web     │  32832.4 │
└─────────┴─────────┴──────────┘
(8 rows)
```

</details>

<details><summary><b>Q4</b> answer</summary>

When the old value was simply *wrong* (a typo correction) rather than *changed*, or when no report will ever need the historical value. Type 1 is simpler and smaller; type 2 is the safe default whenever history might matter.

</details>

---

[← 28 Indexes and the Query Planner](28-indexes-and-the-query-planner.md) · [Contents](../README.md) · [30 Writing SQL People Can Read →](30-writing-sql-people-can-read.md)
