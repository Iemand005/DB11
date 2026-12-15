# Review lab 2: Gig & Go (chapters 6, 8, 9 and 10)

We work through this lab together: the questions are solved live in pgAdmin on the projector, and you run every query on your own laptop as we go. Write your query or answer in each block, so this file becomes your own worked review. Whatever we don't reach in class, you can finish on your own. Questions marked ★ are extra.

## Before you start

You need pgAdmin and your login for the Academic Year (50203 or 60203) cluster, plus the new version of `11a_review_setup.sql` from Toledo. It replaces the one from the first review lab: same schema, same shop data, a few extra tables.

1. Connect to the database of your class group (the same one as the transactions lab, for example 2CS2 or 2TI5) and open a Query Tool.
2. Open `11a_review_setup.sql` in the Query Tool and run the whole file with F5.
3. Check the last result. You should see 8 customers, 7 events, 14 orders, 19 order lines, 100000 scans and 6 tickets.

The script recreates your own schema from the first review, named `review_` plus your login (for example `review_r1234567`), and sets your search_path to it. The first review lab still works on it too. In every new Query Tool tab, first run `SET search_path TO review_r1234567;` with your own login.

**Reset before every part.** Run `11a_review_setup.sql` again (F5) at the start of each part. It puts all data back and removes the views, functions and triggers you made, so every part starts from the same data.

| Table | Columns | Rows | Used in |
| --- | --- | --- | --- |
| `customers` | id, name, email, city, referred\_by | 8 | A, C, D, E. `referred_by` points to the customer who brought this one in. |
| `events` | id, name, venue, event\_date, price, capacity, tickets\_left | 7 | A, C, D, F. The livestream has venue NULL. |
| `orders` | id, customer\_id, order\_date, status, channel | 14 | A, C, D, F. Order 8 is anonymous: `customer_id` is NULL. |
| `order_lines` | id, order\_id, event\_id, qty, unit\_price | 19 | A, C, D, F |
| `scans` | id, ticket\_code, event\_id, customer\_email, scanned\_at, gate, status | 100000 | B. Door scans in 2025 and 2026. |
| `support_tickets` | id, assignee, subject | 6 | E. Three tickets are assigned to you. |
| `artist_bookings_bad` | booking\_id, artist, genres, agent\_name, agent\_phone, event\_id | 5 | F. A badly designed table. |
| `audit_log`, `cancelled_lines_archive`, `scan_import` | | | Helper tables for A, D and F |

## Part A: CTEs

**A1** Which customers have at least 2 paid orders, and what did they spend (the sum of `qty * unit_price`)? Write it as a CTE with named steps: first the paid orders, then the totals per customer, then the final list with names. Expect 2 rows; Amira shows 3 orders and 320.00.

```sql
which paid orders as (
select id, customer_id
from orders
where status = 'paid' AND customer_id is not null
),
per_customer as (
select customer_id, total_orders, total_spending
from paid
)

select *
from order_lines
```

Why do you need `COUNT(DISTINCT ...)` for the number of orders?

**A2** Show everyone Amira (id 1) brought in, directly or indirectly, with their depth and a path such as `Amira > Bram > Daan`. Use `WITH RECURSIVE`. Expect 5 rows, Amira included.

```sql

```

What is the anchor, what does the recursive part add each round, and when does it stop?

**A3** Show the number of tickets sold in paid orders per month, from September to December 2026. Months without sales must show 0. Generate the months with a recursive CTE. Expect 4 rows: 17, 14, 3 and 0.

```sql

```

**A4 ★** In one statement, move the order lines of cancelled orders into `cancelled_lines_archive`. Use a data-changing CTE with `DELETE ... RETURNING`. Expect 2 rows moved; `order_lines` then has 17 rows.

```sql

```

## Part B: performance

Reset first.

**B1** Find the scan with ticket code `T-042317`. Look at the plan with `EXPLAIN`, create an index, and look at the plan again. Expect 1 row.

```sql

```

Which plan node did you see before the index, and which after?

**B2** Run `EXPLAIN ANALYZE` on the query from B1. What does it add to the plan? Why must you wrap `EXPLAIN ANALYZE UPDATE ...` in `BEGIN` and `ROLLBACK`?

```sql

```

**B3** Create an index on `scanned_at`. Count the scans in November 2026, once with `EXTRACT(YEAR ...)` and `EXTRACT(MONTH ...)`, and once with a date range. Compare the two plans. Expect 4110 both times.

```sql

```

Why does only one of the two use the index?

**B4** Count the scans of `fan4231@mail.be`, however the fan typed the address. Make the query use an index. Expect 5 (not 3).

```sql

```

Why does a plain index on `customer_email` not help?

**B5 ★** 96% of the scans have status `ok`. Does an index on `status` help a query for `status = 'ok'`? Then create a partial index for rejected scans only, and use it to find the rejected scans since 1 November 2026. Expect 167 rows.

```sql

```

## Part C: views

Reset first.

**C1** Create a view `public_customers` with id, name and city, but no email. Expect 8 rows.

```sql

```

Where are the rows of this view stored?

**C2** Create a view `customer_totals` with every customer's number of paid orders and their spend. Customers without paid orders show 0. Expect 8 rows; Amira 3 and 320.00, Femke 0 and 0.

```sql

```

Try to update a name through `customer_totals`, then through `public_customers`. Which one works, and why?

**C3** Create a view `leuven_customers` (the customers in Leuven). Through the view, move Hanna (id 8) to Gent. Then recreate the view so that this is refused. Expect 3 rows at the start.

```sql

```

What happened to Hanna the first time, and which clause stops it?

**C4** Create a materialized view `event_sales_mv` with the tickets sold in paid orders per event, all 7 events included. Then add a paid order for Gilles with 2 Comedy Club tickets. When does the materialized view show them? Expect 7 rows; Comedy Club 0, then 2.

```sql

```

What do you need before `REFRESH MATERIALIZED VIEW CONCURRENTLY` works?

## Part D: procedural SQL

Reset first.

**D1** Write a function `event_revenue(p_event int)` that returns the paid revenue of one event. Use it in a query on `events`. Expect 7 rows; Rock Gala 440.00, Comedy Club 0.

```sql

```

Why `STABLE`, and why the `p_` prefix?

**D2** Write a procedure `buy_tickets(p_customer int, p_event int, p_qty int)`. It checks `tickets_left`, raises an error when there are not enough tickets, creates the order and its order line, and lowers `tickets_left`. Test it with `CALL buy_tickets(7, 6, 2);` (Comedy Club then has 78 left) and `CALL buy_tickets(7, 7, 2);` (error: 1 ticket left).

```sql

```

Why a procedure and not a function? Why `FOR UPDATE`?

**D3** Every email in `customers` must be stored in lower case, whoever writes it. Write the trigger function and the trigger. Test it with a new customer Ilse, email `Ilse@Mail.BE`. Expect `ilse@mail.be`.

```sql

```

Why `BEFORE` and not `AFTER`? What does `RETURN NEW` do?

**D4 ★** Make it impossible to delete a paid order. Test it with order 1. Expect an error with your own message.

```sql

```

**D5 ★** Write every change of `tickets_left` in `events` to `audit_log`, with the old and new row as jsonb. Test it with one update. Expect 1 row in `audit_log`.

```sql

```

## Part E: security

Reset first. Work with your neighbour: you need their login (for example r7654321).

**E1** Interns may see id, name and city of customers, never the email. Create a view `intern_customers` and give your neighbour access to it, and only to it. Check with `has_table_privilege` that your neighbour can read the view but not the table. Expect f for the table and t for the view.

```sql

```

Ask your neighbour to run `SELECT * FROM review_<your login>.intern_customers;` (8 rows) and `SELECT * FROM review_<your login>.customers;` (permission denied). Why does the view work when the table does not?

**E2** Every agent may see and change only the support tickets assigned to them. Turn on row-level security on `support_tickets` and write the policy. You own the table, so also use `FORCE ROW LEVEL SECURITY`. Expect 3 rows, and an error when you insert a ticket for `agent_lien`.

```sql

```

How many rows did you see after `ENABLE`, and after `FORCE` with no policy yet? Why?

**E3** A search box builds this query by gluing text together: `"SELECT id, name FROM customers WHERE email = '" + input + "'"`. Show which SQL it builds for the input `' OR '1'='1`, and run it (8 rows). Then write the safe version with `PREPARE` and `EXECUTE`. Expect 0 rows for the same input.

```sql

```

**E4 ★** `pg_hba.conf` contains these two lines, in this order. Can `app_user` connect to `shop_db` from 10.0.5.12? Why?

```
host  all      all       0.0.0.0/0     reject
host  shop_db  app_user  10.0.5.0/24   scram-sha-256
```

## Part F: design and DDL

Reset first.

**F1** Look at `artist_bookings_bad`. Which artists play soul, according to a `LIKE '%soul%'` query? Which normal forms does the table break? Design and create a better set of tables, move the data over, and ask the question again. Expect 2 rows with LIKE, 1 row (Nina Blue) with your new tables.

```sql

```

Which column breaks 1NF, and which breaks 3NF?

**F2** Add a column `age_limit` to `events` that must be NOT NULL: 16 for events at AB, 0 for the others. First try it in one statement and read the error. Then do it in safe steps, inside `BEGIN` ... `ROLLBACK`.

```sql

```

**F3** Delete pending order 7. Read the error. Which `ON DELETE` rule fits `order_lines.order_id`? Change the foreign key and delete again. Expect 18 order lines afterwards.

```sql

```

Which rule would you choose for `order_lines.event_id` and for `orders.customer_id`, and why?

**F4** Empty `scan_import` with `TRUNCATE` and insert a row: which id does it get? Do it again with `RESTART IDENTITY`. Then try `TRUNCATE orders`. Expect id 4, then id 1, then an error.

```sql

```

What does `TRUNCATE orders CASCADE` also empty? How can you try it safely?

**F5 ★** Create a table `merch` with name, price, VAT rate, country code, time of sale and optional extras (size, colour). Choose a type for each column and stop country codes that are not 2 capital letters. Expect `'BEL'` to be refused.

```sql

```
