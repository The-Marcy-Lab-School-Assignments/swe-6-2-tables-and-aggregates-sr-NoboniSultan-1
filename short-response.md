# Short Response: Creating Tables and Aggregates

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

What is a data type? Why does it matter what type you assign to a column? Give an example of what could go wrong if you used the wrong type.

A data type defines the types of values that is stored in a specific column, such as integers, text, dates or decimals. It matters because the database uses data type to store, compare, and process values correctly. If the wrong type is assigned, operations like sorting or calculations can break or behave unexpectedly. For example, if dates are stored as a string instead of a proper date type, the database will sort them alphabetically rather than chronologically. As a result, queries that rely on ordering or filtering by date may produce misleading outputs. 

---

## Question 2

What is a constraint? Name two constraints and explain what each one enforces.

A constraint is a rule applied to a column or table that restricts the type of data that can be stored. One common constraint is `NOT NULL`, which ensures that a column cannot consist missing values. Another example is `PRIMARY KEY`, which enforces that each value in the column is unique and identifies each row. Constraints act as a safeguard by preventing invalid or inconsistent data from being entered. As a result, the database stays reliable and accurate.

---

## Question 3

What is the difference between `WHERE` and `HAVING`? Can you use both in the same query? If so, what does each one do?

The `WHERE` clause filters rows before any grouping or aggregation happens. In comparison, the `HAVING` clause filters results after aggregation, such as after using `SUM` or `COUNT`. Both of them can be used in the same query. In which case, `WHERE` limits the rows going into the aggregation, while `HAVING` limits the grouped results that come out.  

---

## Question 4

What is a seed file? Why is seeding important when working on a team?

A seed file is a script or file used to populate a database with initial or sample data. It is important because it ensures everyone on a team is working with the same consistent dataset. As a result, testing, debugging, and development becomes predictable & reliable. Without seeding, team members might have different data, leading to inconsistent results or bugs. Seed files are helpful in order to standardize the development environment.

---

## Question 5

You have a table called `orders` with a `customer_name` column and a `total` column. Write a SQL query that shows each customer's total spending, but only includes customers who have spent more than $100 in total.

```sql
SELECT customer_name, SUM(total) AS total_spent
FROM orders
GROUP BY customer_name
HAVING SUM(total) > 100;
```
