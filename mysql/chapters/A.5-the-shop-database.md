# A.5 The shop Database

<sub>Appendix · Reference · [Contents](../README.md)</sub>

Everything needed to rebuild the database this book runs on, exactly. The small tables are written out in full; the large ones are produced by a short script with a fixed random seed, so your copy is identical to the book's, row for row.

The file `shop_mysql.sql` saved next to this book is the whole database as one script: it creates the `shop` database, its tables and every row. Load it with `mysql -u root -p < shop_mysql.sql`, or open it in MySQL Workbench and execute it. Or rebuild it from the pieces below.

### 1. The schema

**CREATE DATABASE and the CREATE TABLE statements for all ten tables**

```sql
CREATE DATABASE shop CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
USE shop;

CREATE TABLE customers (
    customer_id  INT           NOT NULL,
    name         VARCHAR(60)   NOT NULL,
    email        VARCHAR(100),
    city         VARCHAR(40),
    country      VARCHAR(40)   NOT NULL,
    segment      VARCHAR(20),
    signup_date  DATE          NOT NULL,
    PRIMARY KEY (customer_id),
    UNIQUE KEY uq_customers_email (email)
);

CREATE TABLE products (
    product_id   INT           NOT NULL,
    name         VARCHAR(60)   NOT NULL,
    category     VARCHAR(20)   NOT NULL,
    price        DECIMAL(10,2) NOT NULL,
    cost         DECIMAL(10,2) NOT NULL,
    launch_date  DATE,
    supplier_id  INT,
    PRIMARY KEY (product_id),
    CONSTRAINT ck_products_price CHECK (price > 0)
);

CREATE TABLE employees (
    employee_id  INT           NOT NULL,
    name         VARCHAR(60)   NOT NULL,
    title        VARCHAR(40)   NOT NULL,
    dept         VARCHAR(20)   NOT NULL,
    manager_id   INT,
    hire_date    DATE          NOT NULL,
    salary       INT           NOT NULL,
    city         VARCHAR(40),
    PRIMARY KEY (employee_id),
    CONSTRAINT fk_employees_manager FOREIGN KEY (manager_id) REFERENCES employees (employee_id)
);

CREATE TABLE orders (
    order_id     INT           NOT NULL,
    customer_id  INT           NOT NULL,
    order_date   DATE          NOT NULL,
    status       VARCHAR(12)   NOT NULL,
    channel      VARCHAR(10)   NOT NULL,
    ship_city    VARCHAR(40),
    PRIMARY KEY (order_id),
    CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (customer_id),
    CONSTRAINT ck_orders_status CHECK (status IN ('completed', 'pending', 'cancelled', 'returned'))
);

CREATE TABLE order_items (
    order_item_id INT           NOT NULL,
    order_id      INT           NOT NULL,
    product_id    INT           NOT NULL,
    quantity      INT           NOT NULL,
    unit_price    DECIMAL(10,2) NOT NULL,
    discount      DECIMAL(4,2)  NOT NULL DEFAULT 0,
    PRIMARY KEY (order_item_id),
    CONSTRAINT fk_items_order   FOREIGN KEY (order_id)   REFERENCES orders (order_id),
    CONSTRAINT fk_items_product FOREIGN KEY (product_id) REFERENCES products (product_id),
    CONSTRAINT ck_items_quantity CHECK (quantity > 0)
);

CREATE TABLE payments (
    payment_id   INT           NOT NULL,
    order_id     INT           NOT NULL,
    amount       DECIMAL(12,2) NOT NULL,
    method       VARCHAR(12)   NOT NULL,
    paid_at      DATETIME      NOT NULL,
    PRIMARY KEY (payment_id),
    CONSTRAINT fk_payments_order FOREIGN KEY (order_id) REFERENCES orders (order_id)
);

CREATE TABLE reviews (
    review_id    INT           NOT NULL,
    product_id   INT           NOT NULL,
    customer_id  INT           NOT NULL,
    rating       INT,
    body         VARCHAR(200),
    review_date  DATE          NOT NULL,
    PRIMARY KEY (review_id),
    CONSTRAINT fk_reviews_product  FOREIGN KEY (product_id)  REFERENCES products (product_id),
    CONSTRAINT fk_reviews_customer FOREIGN KEY (customer_id) REFERENCES customers (customer_id),
    CONSTRAINT ck_reviews_rating CHECK (rating BETWEEN 1 AND 5)
);

CREATE TABLE events (
    event_id     INT           NOT NULL,
    customer_id  INT           NOT NULL,
    session_id   VARCHAR(12)   NOT NULL,
    event_type   VARCHAR(20)   NOT NULL,
    event_time   DATETIME      NOT NULL,
    device       VARCHAR(10)   NOT NULL,
    PRIMARY KEY (event_id),
    CONSTRAINT fk_events_customer FOREIGN KEY (customer_id) REFERENCES customers (customer_id)
);

CREATE TABLE ab_assignments (
    customer_id  INT           NOT NULL,
    variant      CHAR(1)       NOT NULL,
    assigned_at  DATE          NOT NULL,
    PRIMARY KEY (customer_id),
    CONSTRAINT fk_ab_customer FOREIGN KEY (customer_id) REFERENCES customers (customer_id),
    CONSTRAINT ck_ab_variant CHECK (variant IN ('A', 'B'))
);

CREATE TABLE monthly_targets (
    month           CHAR(7)       NOT NULL,
    target_revenue  DECIMAL(12,2) NOT NULL,
    PRIMARY KEY (month)
);
```

### 2. The hand-written tables

**customers, products, employees, monthly_targets**

```sql
INSERT INTO customers VALUES
  (1, 'Anushka Rao', 'anushka@example.com', 'Chennai', 'India', 'consumer', '2023-01-14'),
  (2, 'Ben Carter', 'ben@example.com', 'London', 'UK', 'business', '2023-02-03'),
  (3, 'Chen Wei', 'chen@example.com', 'Singapore', 'Singapore', 'consumer', '2023-02-27'),
  (4, 'Divya Menon', NULL, 'Kochi', 'India', 'consumer', '2023-03-11'),
  (5, 'Elena Rossi', 'elena@example.com', 'Milan', 'Italy', 'business', '2023-04-02'),
  (6, 'Farah Khan', 'farah@example.com', 'Dubai', 'UAE', 'consumer', '2023-04-19'),
  (7, 'Gopal Iyer', 'gopal@example.com', 'Chennai', 'India', 'business', '2023-05-07'),
  (8, 'Hana Sato', 'hana@example.com', 'Tokyo', 'Japan', 'consumer', '2023-05-23'),
  (9, 'Ivan Petrov', 'ivan@example.com', NULL, 'Russia', 'consumer', '2023-06-08'),
  (10, 'Julia Mendes', 'julia@example.com', 'Lisbon', 'Portugal', 'business', '2023-06-30'),
  (11, 'Karan Shah', 'karan@example.com', 'Mumbai', 'India', 'consumer', '2023-07-15'),
  (12, 'Lena Fischer', 'lena@example.com', 'Berlin', 'Germany', 'business', '2023-08-01'),
  (13, 'Marco Silva', 'marco@example.com', 'Sao Paulo', 'Brazil', 'consumer', '2023-08-26'),
  (14, 'Nadia Haddad', NULL, 'Cairo', 'Egypt', 'consumer', '2023-09-12'),
  (15, 'Omar Yusuf', 'omar@example.com', 'Nairobi', 'Kenya', NULL, '2023-10-04'),
  (16, 'Priya Nair', 'priya@example.com', 'Chennai', 'India', 'consumer', '2023-10-28'),
  (17, 'Quentin Blake', 'quentin@example.com', 'Paris', 'France', 'business', '2023-11-16'),
  (18, 'Riya Kapoor', 'riya@example.com', 'Delhi', 'India', 'consumer', '2023-12-02'),
  (19, 'Sam Olsen', 'sam@example.com', 'Oslo', 'Norway', 'consumer', '2024-01-09'),
  (20, 'Tara Devi', 'tara@example.com', 'Jaipur', 'India', NULL, '2024-02-21');

INSERT INTO products VALUES
  (1, 'Clean Code', 'books', 450, 260, '2022-05-10', 1),
  (2, 'SQL Puzzles', 'books', 399, 210, '2022-07-01', 1),
  (3, 'Deep Learning', 'books', 1250, 780, '2022-09-15', 2),
  (4, 'Noise Cancelling Headphones', 'electronics', 7999, 5200, '2023-01-20', 3),
  (5, 'Mechanical Keyboard', 'electronics', 4599, 2900, '2023-02-14', 3),
  (6, 'USB-C Hub', 'electronics', 1899, 990, '2023-03-30', 4),
  (7, 'Desk Lamp', 'home', 1299, 620, '2022-11-11', 5),
  (8, 'Ceramic Mug', 'home', 349, 120, '2022-12-05', 5),
  (9, 'Cotton Bedsheet', 'home', 1799, 880, '2023-04-08', 6),
  (10, 'Wooden Puzzle', 'toys', 699, 300, '2023-05-19', 7),
  (11, 'Building Blocks', 'toys', 1499, 700, '2023-06-21', 7),
  (12, 'Yoga Mat', 'sports', 1199, 540, '2023-07-12', NULL),
  (13, 'Water Bottle', 'sports', 699, 260, '2023-08-30', 8),
  (14, 'Resistance Bands', 'sports', 899, 330, '2024-03-01', NULL);

INSERT INTO employees VALUES
  (1, 'Vikram Desai', 'CEO', 'Executive', NULL, '2018-01-08', 420000, 'Chennai'),
  (2, 'Sandra Fox', 'VP Engineering', 'Engineering', 1, '2018-03-19', 300000, 'London'),
  (3, 'Rahul Verma', 'VP Sales', 'Sales', 1, '2018-06-01', 290000, 'Mumbai'),
  (4, 'Mei Lin', 'Engineering Manager', 'Engineering', 2, '2019-02-11', 210000, 'Singapore'),
  (5, 'Tom Becker', 'Engineering Manager', 'Engineering', 2, '2019-05-27', 205000, 'Berlin'),
  (6, 'Anika Roy', 'Data Scientist', 'Engineering', 4, '2020-01-13', 160000, 'Chennai'),
  (7, 'Ben Adeyemi', 'Data Scientist', 'Engineering', 4, '2020-04-06', 160000, 'Lagos'),
  (8, 'Carla Gomez', 'Software Engineer', 'Engineering', 5, '2020-09-21', 140000, 'Madrid'),
  (9, 'Deepak Menon', 'Software Engineer', 'Engineering', 5, '2021-02-15', 135000, 'Kochi'),
  (10, 'Elif Demir', 'Sales Manager', 'Sales', 3, '2019-11-04', 180000, 'Istanbul'),
  (11, 'Frank Mueller', 'Account Executive', 'Sales', 10, '2021-07-19', 120000, 'Berlin'),
  (12, 'Grace Mwangi', 'Account Executive', 'Sales', 10, '2022-03-14', 118000, 'Nairobi'),
  (13, 'Hiro Tanaka', 'Analyst', 'Sales', 10, '2022-10-03', 95000, 'Tokyo');

INSERT INTO monthly_targets VALUES
  ('2024-01', 120000),
  ('2024-02', 130000),
  ('2024-03', 150000),
  ('2024-04', 150000),
  ('2024-05', 165000),
  ('2024-06', 180000);
```

**ab_assignments: odd ids in A, even ids in B**

```sql
INSERT INTO ab_assignments (customer_id, variant, assigned_at)
SELECT customer_id,
       CASE WHEN customer_id % 2 = 1 THEN 'A' ELSE 'B' END,
       '2024-03-01'
FROM   customers;
```

### 3. The generated tables

`orders`, `order_items`, `payments`, `reviews` and `events` come from this Python function, run with `random.Random(2024)`. It is printed here exactly as it ran to make the book.

**seed.py — generate()**

```python
def _date(month, day):
    return f"2024-{month:02d}-{day:02d}"

def generate():
    """Return {table_name: [row, ...]} for every fact table."""
    rng = random.Random(SEED)
    buyers = [c[0] for c in CUSTOMERS if c[0] <= 18]
    orders, items, payments, reviews, events = [], [], [], [], []

    # ---- orders + order_items ------------------------------------------
    oid, iid = 1000, 1
    for month in range(1, 7):
        for _ in range(10):
            cust = rng.choice(buyers)
            day = rng.randint(1, _DAYS_IN[month])
            status = rng.choices(["completed", "pending", "cancelled", "returned"],
                                 weights=[70, 12, 10, 8])[0]
            channel = rng.choices(["web", "mobile", "store"], weights=[55, 35, 10])[0]
            home = dict((c[0], c[3]) for c in CUSTOMERS)[cust]
            ship = home if rng.random() < 0.85 else None
            orders.append((oid, cust, _date(month, day), status, channel, ship))
            for pid in rng.sample(range(1, 14), rng.choices([1, 2, 3, 4], weights=[35, 35, 20, 10])[0]):
                price = dict((p[0], p[3]) for p in PRODUCTS)[pid]
                disc = rng.choices([0.0, 0.05, 0.10, 0.20], weights=[60, 18, 14, 8])[0]
                items.append((iid, oid, pid, rng.choices([1, 2, 3], weights=[70, 22, 8])[0],
                              price, disc))
                iid += 1
            oid += 1
    orders.sort(key=lambda r: (r[2], r[0]))

    # ---- payments (not every order is paid; one order is paid twice) ----
    total_of = {}
    for _, o, pid, qty, price, disc in items:
        total_of[o] = round(total_of.get(o, 0.0) + qty * price * (1 - disc), 2)
    pay_id = 5000
    for o in orders:
        if o[3] == "cancelled":                      # cancelled orders are never paid
            continue
        if o[3] == "pending" and rng.random() < 0.75:  # most pending orders are unpaid
            continue
        if o[3] == "completed" and rng.random() < 0.12:  # a few completed ones slipped through
            continue
        amount = total_of.get(o[0], 0.0)
        method = rng.choices(["card", "upi", "netbanking", "cod"], weights=[45, 30, 15, 10])[0]
        paid_at = o[2] + f" {rng.randint(8, 21):02d}:{rng.randint(0, 59):02d}:00"
        payments.append((pay_id, o[0], amount, method, paid_at))
        pay_id += 1
    # One real data bug, kept on purpose: this order was charged twice. The book
    # uses it to teach row multiplication (fan-out) when joining one-to-many.
    status_of = dict((o[0], o[3]) for o in orders)
    paid_completed = sorted(p for p in payments if status_of[p[1]] == "completed")
    d = paid_completed[len(paid_completed) // 3]
    payments.append((pay_id, d[1], d[2], "card", d[4]))
    payments.sort(key=lambda r: r[0])

    # ---- reviews -------------------------------------------------------
    rid = 9000
    bodies = {                                   # what people write for each rating
        5: ["Excellent quality!", "Exactly what I needed.", "Would buy again.", None],
        4: ["Good value for money.", "Happy with it overall.", "Arrived late but fine.", None],
        3: ["Average, nothing special.", "Does the job.", None],
        2: ["Packaging was damaged.", "Smaller than I expected."],
        1: ["Stopped working after a week.", "Not what was described."],
        None: [None, "No comment."],
    }
    seen = []
    for _ in range(46):
        pid = rng.randint(1, 13)
        cust = rng.choice(buyers)
        if (pid, cust) in seen:
            continue
        seen.append((pid, cust))
        rating = rng.choices([5, 4, 3, 2, 1, None], weights=[28, 26, 17, 10, 9, 10])[0]
        reviews.append((rid, pid, cust, rating, rng.choice(bodies[rating]),
                        _date(rng.randint(1, 6), rng.randint(1, 28))))
        rid += 1

    # ---- events (a funnel, in sessions, across March 2024) --------------
    ev_id = 1
    for cust in buyers:
        for day in sorted(rng.sample(range(1, 32), rng.randint(5, 14))):
            device = rng.choices(["mobile", "desktop", "tablet"], weights=[55, 38, 7])[0]
            n_sessions = rng.choices([1, 2, 3], weights=[62, 28, 10])[0]
            clock = rng.randint(8, 12) * 3600 + rng.randint(0, 3599)
            for s in range(n_sessions):
                sess = f"s{cust:02d}{day:02d}{s}"
                depth = rng.choices([1, 2, 3, 4], weights=[40, 25, 20, 15])[0]
                funnel = ["view", "add_to_cart", "checkout", "purchase"][:depth]
                for step in funnel:
                    repeats = rng.choices([1, 2, 3], weights=[70, 22, 8])[0] if step == "view" else 1
                    for _ in range(repeats):
                        clock += rng.randint(20, 900)
                        h, m, sec = clock // 3600, (clock % 3600) // 60, clock % 60
                        if h > 23:
                            h, clock = 23, 23 * 3600
                        events.append((ev_id, cust, sess, step,
                                       f"2024-03-{day:02d} {h:02d}:{m:02d}:{sec:02d}", device))
                        ev_id += 1
                clock += rng.randint(2000, 9000)      # a gap -> a new session
    return dict(orders=orders, order_items=items, payments=payments,
                reviews=reviews, events=events)
```

### 4. What is inside

**Row counts**

```sql
SELECT 'customers' AS t, COUNT(*) AS n_rows FROM customers  UNION ALL
SELECT 'products',        COUNT(*) FROM products            UNION ALL
SELECT 'employees',       COUNT(*) FROM employees           UNION ALL
SELECT 'orders',          COUNT(*) FROM orders              UNION ALL
SELECT 'order_items',     COUNT(*) FROM order_items         UNION ALL
SELECT 'payments',        COUNT(*) FROM payments            UNION ALL
SELECT 'reviews',         COUNT(*) FROM reviews             UNION ALL
SELECT 'events',          COUNT(*) FROM events              UNION ALL
SELECT 'ab_assignments',  COUNT(*) FROM ab_assignments      UNION ALL
SELECT 'monthly_targets', COUNT(*) FROM monthly_targets;
```

<sub><b>Result</b></sub>

```text
+-----------------+--------+
| t               | n_rows |
+-----------------+--------+
| customers       |     20 |
| products        |     14 |
| employees       |     13 |
| orders          |     60 |
| order_items     |    138 |
| payments        |     47 |
| reviews         |     44 |
| events          |    621 |
| ab_assignments  |     20 |
| monthly_targets |      6 |
+-----------------+--------+
10 rows in set
```

| Deliberate imperfection | Where | Taught in |
|---|---|---|
| Customers with no orders | `customers` 10, 11, 19, 20 | 12 (anti-join) |
| A product never ordered | `products` 14 | 12 |
| One order charged twice | `payments`, order 1029 | 10, 15, 24 |
| Completed orders never paid | `orders` vs `payments` | 12, 33 |
| Missing email, city, segment | `customers` | 0.3, 3 |
| Missing supplier | `products` 12, 14 | 16 (`NOT IN` trap) |
| Unrated reviews, reviews with no text | `reviews` | 3, 8 |
| Orders with no ship city | `orders` | 3 |
| A tie in salary | `employees` 6 and 7 | 21 |
| A self-referencing hierarchy | `employees.manager_id` | 13, 18 |

---

[← A.4 Practice Roadmap (150 problems)](A.4-practice-roadmap-150-problems.md) · [Contents](../README.md) · [A.6 Interview Checklist and Glossary →](A.6-interview-checklist-and-glossary.md)
