Welcome to the **Introduction to SQL** wiki page! This page contains the syllabus used for the Arlington Public Library's introductory SQL course. 

The URL for this page is https://github.com/bbig3831/intro-to-sql/wiki/Introduction-to-SQL

# 0. Setup

1. Navigate to this link to get the sample data: https://raw.githubusercontent.com/bbig3831/intro-to-sql/master/sample_data.sql
2. Copy all the text in the window (you can use **Ctrl + A** and then **Ctrl + C**).
3. Open up [SQL Fiddle](http://sqlfiddle.com) in a separate browser window.
4. Set your language as **PostgreSQL 9.6**.

![Pick PostgreSQL 9.6](https://raw.githubusercontent.com/bbig3831/intro-to-sql/master/sql_language.png)

5. Paste the copied text into the panel on the left-hand side.
![Paste the copied text into the panel](https://raw.githubusercontent.com/bbig3831/intro-to-sql/master/sample_data_ddl.png)


6. Click on the button that says **Build Schema**.

![Build schema](https://raw.githubusercontent.com/bbig3831/intro-to-sql/master/buidl_schema.png)

7. Check that you see a banner with a green check mark that says **Schema Ready**.

# 1. Basic database concepts

## What is a database?

A **database** is an organized collection of data, usually stored electronically on a desktop computer or a server. Databases can hold all sorts of data: weather data (daily temperature highs and lows), medical data (patients' blood pressure), business data (invoice numbers or sales). If you can think of a type of data, you can put it in a database!

## What is a database management system (DBMS)?

A **database management system (DBMS)** is a software system that allows users to interact with a database. With this software, users can typically perform four main types of operations, usually referred to as **CRUD**:

* `CREATE` - Users can create new data in the database. Let's say you have a website that someone signs up for. You'll want to create a new record for that user.
* `READ` - Users can read from existing data in the database. Who are your website's current users? A `READ` operation will help you check.
* `UPDATE` - Users can update or change existing data in the database. If John Doe wants to change his e-mail address on your website, an `UPDATE` operation can make that change
* `DELETE` - Users can delete existing data. You're going off the grid and want to delete all your Facebook data. That's where a `DELETE` operation comes in!

## What is a schema?

A **schema** defines the structures and rules inside a database. Think of a schema as like the blueprint of your house: you're not going to live in it, but it helps you see at a high level what your house looks like. Schemas define who has access to the data, what they can do, how the data is stored, and many other things.

## What is a table?

If you've seen a spreadsheet before, you've seen a table! A **table** is a structure that contains data across rows and columns (or fields). Tables are the most fundamental and useful of all database structures.

## What is SQL?

The **Structured Query Language**, or SQL, is a standardized programming language used for interacting with databases. SQL allows users to perform the CRUD operations mentioned above. Although there are formally defined standards for SQL, there are many different dialects or flavors of SQL which all behave slightly differently. Basic CRUD functionality will mostly be the same, but what works in one SQL dialect may not work in others

# 2. Selecting data from database tables

In order to start working with databases and the data within their tables, you'll need to be familiar with a slew of SQL keywords. Let's walk through what they are and how they work.

## Example schema

Here is the layout of the example schema and tables we will be using in the course.

If you would like to look at the structure of the tables we'll be looking at, please use the following link to open an interactive diagram: https://dbdiagram.io/d/5d477fafced98361d6dd4996 . 

![Diagram of sample data tables for SQL course](https://raw.githubusercontent.com/bbig3831/intro-to-sql/master/database-schema-diagram.png)

## SELECT keyword

The `SELECT` keyword is **the single most important SQL keyword you can know**. It is the heart and soul of any SQL query you write. Often coming along for the ride with `SELECT` is the special character `*`. This means **"all columns"**; you can use it if you don't want to specify the fields/columns you want to pull from a table. So instead of writing `SELECT name, address, city, ...`, you can just write `SELECT *`.

 `SELECT` is how you grab data from a database table, which brings us to our next keyword...

## FROM keyword

If you want to `SELECT` data, you'll want to select it **_from_** a specific source. Let's say you're interested in customer data: you'll probably want to pull from a `customers` table. Or if you're looking at medical data, you may want to pull from a `surgeries` table. The `FROM` keyword identifies the database **table** from which you want to select data.

```SQL
SELECT *
FROM customers;
```

## SELECT DISTINCT

`SELECT DISTINCT` does exactly what you probably think it does: it retrieves only the **unique** or **distinct** values for a particular field in a particular table.

Imagine you're an artist who sells 10 different paintings. You'd like to know which paintings people are buying. We can write the following query to figure this out.

```SQL
SELECT DISTINCT painting_name
FROM orders;
```

You might find that people are buying all your paintings...or maybe they're only buying 2 or 3!

## Aliasing fields and tables

SQL also allows you to **alias**, or rename, fields and tables to whatever name you wish. Usually this is done to prevent name conflicts (i.e. two different tables have fields with the same name) or for legibility (e.g.  changing `order_amount` to `Order Amount`, which is more "human-readable").

```SQL
SELECT painting_name AS new_column_name
FROM orders;
```

## LIMIT keyword

It's very common to have database tables with millions or even billions of rows. In these cases, you may not be interested in the individual data but rather _what the data looks like_. This is there the `LIMIT` keyword comes in. Just like `DISTINCT`, the `LIMIT` keyword does exactly what you might expect it would do: it limits the results of your query to a specified subset of the entire table.

Using the `orders` table from above, we can get a sense of the data with the following query:

```SQL
SELECT *
FROM orders
LIMIT 50; -- Only select the first 50 rows
```

This subset of data allows us to explore what the `orders` table and data look like without having to worry about returning millions and millions of rows. The `LIMIT` keyword is useful in the first stages of data analysis.

## ORDER BY clause

The `ORDER BY` clause allows you sort data in ascending or descending order across one or more columns. (If you have experience with Microsoft Excel, this is similar to the "filter" functionality.) Suppose you want to look at a list of customers in alphabetical order. We could write the following query.

```SQL
SELECT last_name, first_name
FROM customers
ORDER BY last_name ASC; -- Sorted A-Z, use ORDER BY ... DESC to sort Z-A
```

Or if you wanted to see the largest orders to date, we could write:

```SQL
SELECT order_amount
FROM orders
ORDER BY order_amount DESC
LIMIT 100;
```

Or if we wanted to see the largest orders for each customer, we could write:

```SQL
SELECT 
    customer_id, 
    painting_name,
    order_amount 
FROM orders
ORDER BY customer_id ASC, order_amount DESC
LIMIT 100;
```

# 3. Filtering data

Where SQL starts to get really powerful is when you start looking at subsets of data. Patients over the age of 65, orders over $100, days with temperatures below freezing: these are all examples of data sets you can construct by filtering tables in your database. And filtering data starts with SQL's `WHERE` clause.

## WHERE clause

You can use the `WHERE` clause in SQL to select a subset of data based on one or more logical conditions. This condition will evaluate to `TRUE` or `FALSE` for every row in the table and the relevant rows will be returned by your query.


This is the query we could write to select all orders with a value of over $100.

```SQL
SELECT *
FROM orders
WHERE order_amount > 100;
```

If we're analyzing medical data, we might be interested in pediatric patients (children). In this instance, we could filter our results to patients whose age is below 18.

```SQL
SELECT *
FROM patients
WHERE age < 18;
```

Or, if we're interested in finding information on a particular customer, such as their e-mail or mailing address, we could filter on a string value as well.

```SQL
SELECT *
FROM customers
WHERE first_name = 'John';
```
## AND keyword

The `AND` keyword is one way of filtering by multiple logical conditions. All conditions combined with an `AND` keyword must evaluate to `TRUE` for the entire expression to be true. 

For example, let's say you're interested in male patients under the age of 30. We could capture this with the query below.

```SQL
SELECT *
FROM patients
WHERE sex = 'Male'
    AND age < 30;
```

## OR keyword

The `OR` keyword is another way of filtering by multiple logical conditions. Unlike the `AND` keyword, only **one** of the conditions combined with an `OR` keyword must be true for the entire expression to evaluate as `TRUE`. 

Let's say we're interested in analyzing data on customers who live in certain Arlington area ZIP codes. We could write the following query.

```SQL
SELECT *
FROM customers
WHERE zip = '22201'
    OR zip = '22203';
```

In this case, someone obviously can't live in two ZIP codes (unless they have two houses!) Therefore, living in either the 22201 ZIP code **OR** the 22203 ZIP code is sufficient to match our query. 

As you can tell, combining values in this way can get tedious. Let's say you want to look at 10 or 20 different ZIP codes. Do you have to write `OR` 10 or 20 times? Thankfully, the answer to that question is no!

## IN keyword

If you have a long list of values you want to check for in a given field - like a list of names, IDs, codes - the SQL keyword `IN` is a huge help. The `IN` keyword is used in SQL to check the value of a given field against a finite list of values.

We can use the `IN` keyword to rewrite the query we wrote in the last section.

```SQL
SELECT *
FROM customers
WHERE zip IN ('22201','22203');
```

Much cleaner to write and much easier to read!

## LIKE keyword

The `LIKE` keyword is used for **case sensitive** pattern matching with strings. You can use it to search text fields for words contain specific characters or words. The two special characters that can be used with `LIKE` are the percentage sign `%`, which matches 0 or more instances of any given character, and the underscore `_`, which matches a single instance of any given character. These special characters are often called **wildcards**.

This query searches for any customers whose first name begins with `Ben`. The `%` wildcard at the end means it will match the following, for example: `Ben`, `Benji`, `Benjamin`.

```SQL
SELECT *
FROM customers
WHERE first_name LIKE 'Ben%';
```

This next query searches for any customers whose name has the letters `e` and `n` in the second and third positions and starts with any character. This would match `Ben` as well as `Jen` or `Jennifer`. **Note: since `_`  matches _any_ character, this pattern could also match something like `4enjamin`. PostgreSQL also has the `ILIKE` keyword, which performs _case insensitive_ matching. This keyword is not available in all SQL dialects.**

```SQL
SELECT *
FROM customers
WHERE first_name LIKE '_en%';
```

## BETWEEN keyword

Let's say you're interested in filtering data that is within a range of values, such as a range of ages or a range of dates. Instead of writing a very long list to use with the `IN` keyword, we can use the `BETWEEN` keyword to specify the start and end of the range we're interested in.

This query filters a table of patient data to only patients between the ages of 18 and 35.

```SQL
SELECT *
FROM patients
WHERE age BETWEEN 18 AND 35;
```

We can also `BETWEEN` to filter on dates. This query selects orders made during the month of June in 2019

```SQL
SELECT *
FROM orders
WHERE order_date BETWEEN '2019-06-01' AND '2019-06-30';
```

## NOT keyword

The `NOT` keyword is a logical operator that inverts the logical conditions it's applied to. This can be useful if the list of your exclusion criteria - the things you **don't** want - is smaller than the list of your inclusion criteria, the things you **do** want.

You could use the `NOT` keyword to find all your customers who don't live in the DC-Maryland-Virginia (DMV) region.

```SQL
SELECT *
FROM customers
WHERE state NOT IN ('VA','DC','MD');
```

# 4. Aggregating data

## Aggregate functions, basic - MIN, MAX, SUM, COUNT, AVG

So far, we've learned how to select data using `SELECT column FROM table_name` and how to filter data using the `WHERE` clause and various logical operators. Now, we'll move on to another strength of SQL, which is aggregating or grouping data for various calculations.

Selecting and filtering data may get us the data we need, but it may not help us understand broader questions we may have. This is where **aggregate functions** such as `MAX` or `SUM` come in. These functions can be used over entire data sets - for example, if we wanted to know the average dollar amount of orders processed - or within subgroups of data, which is where the `GROUP BY` clause comes in.

The following query would help us determine what our total sales amount is.

```SQL
SELECT SUM(order_amount) AS total_order_amount
FROM orders;
```

And this query helps us count the total number of customers we have.

```SQL
SELECT COUNT(id) AS number_of_customers
FROM customers;
```

As mentioned above, `*` is a special character which represents all fields in a given table. We can count all the rows in a given table using `*` in the following way.

```SQL
SELECT COUNT(*) AS number_of_customers
FROM customers;
```

## GROUP BY clause

The `GROUP BY` clause is another one of SQL's powerful features. It allows users to specify the groups or subgroups they wish to use for aggregating data. We can use the `GROUP BY` clause to aggregate data by day of the week, by client, or by client **AND** by day of the week. The sky is the limit!

```SQL
-- Grouped by date only
SELECT 
    order_date,
    sum(order_amount) AS total_order_amount
FROM orders
GROUP BY order_date;

-- Grouped by customer only
SELECT
    customer_id,
    sum(order_amount) AS total_order_amount
FROM orders
GROUP BY order_date;

-- Grouped by customer AND date
SELECT
    customer_id,
    order_date,
    sum(order_amount) AS total_order_amount
FROM orders
GROUP BY customer_id, order_date;
```

# 5. Joining data from multiple database tables

One of the primary selling points of storing data in databases - as opposed to raw files or Excel spreadsheets - is the ability to **link data across tables**. SQL's `JOIN` clauses allows users to link data based on **keys** - a common field in two or more tables - as well as other, more generic join conditions. There are several different types of joins as well, which we'll explore more below. First, we'll look at the general structure of the `JOIN` clause

## JOIN ... ON clause

SQL's `JOIN` clause takes the following form.

```SQL
SELECT ... -- Put columns here
FROM table_1 t1 -- Table alias
JOIN table_2 t2 ON t1.join_field = t2.join_field -- Join on some condition or common field
```

The two tables are aliased and then connected by one or more fields in each table. **These fields are not required to have the same names.** For example, there might be a field named `id` in the `customers` table, but this field is called `customer_id` in the `orders` table.

One way of thinking about how joins work is by thinking of common sets of data between two tables. We'll walk through this in a few examples of different joins.

### INNER JOIN

If you have two tables - Table 1 and Table 2 (or A and B, as you like ) - an `INNER JOIN` only takes data that is common to both **based on the join condition**. 

With regards to our examples of customers and orders, we could use an inner join to only get information on customers who've made a purchase.

```
SELECT *
FROM customers c
INNER JOIN orders o ON c.id = o.customer_id
ORDER BY c.id;
``` 

In this query, we'll only pull customers from the `customers` table **if there's a matching customer ID in the `orders` table.** This is due to the condition `c.id = o.customer_id`. However, you should notice some duplicates. Why are they there? They're in our resulting table because there multiple rows where our join condition is true.

Below is an animation showing how this works with data on cities attacked by Godzilla!

![Inner join animation](https://raw.githubusercontent.com/bbig3831/intro-to-sql/master/inner-join.gif)

_Credit to Randy Au (https://towardsdatascience.com/can-we-stop-with-the-sql-joins-venn-diagrams-insanity-16791d9250c3)_

To get one row for each customer, we can use what's called a **subquery**, or a query within another query.

```
SELECT *
FROM customers c
INNER JOIN (
  SELECT DISTINCT customer_id
  FROM orders
  ) o ON c.id = o.customer_id
ORDER BY c.id;
``` 


### LEFT JOIN
A `LEFT JOIN` takes **all** data from the "left-hand table" (the one in the `FROM` clause) and any data from the table in the `JOIN` clause where the join condition is satisfied.

Continuing with our example above, if we joined `customers` and `orders` with a `LEFT JOIN`, we could see the paintings bought by each of our customers.

```
SELECT *
FROM customers c
LEFT JOIN (
  SELECT DISTINCT customer_id
  FROM orders
  ) o ON c.id = o.customer_id
ORDER BY c.id -- Just to format things nicely;
``` 

You should notice that some customers have values of `NULL` for fields that come from the `orders` table. This means that **no data matched our join condition.** The animation below shows another example of this going on.

![Animation of SQL's left join](https://raw.githubusercontent.com/bbig3831/intro-to-sql/master/left-join.gif)

_Credit to Randy Au (https://towardsdatascience.com/can-we-stop-with-the-sql-joins-venn-diagrams-insanity-16791d9250c3)_


You can also use `RIGHT JOIN` for a query clause - it works in the same way a `LEFT JOIN` statement does - but these are rarely seen in the wild. There are a few other types of joins - cross joins, outer joins, full joins, lateral joins - but these are more complex and outside the scope of this course.

# 6. Basic administrative tools

## EXPLAIN and EXPLAIN ANALYZE keywords

SQL is a **declarative** programming language. In other words, SQL is how you tell the database engine or software _what_ to do; the database engine figures out _how_ to execute the query under the hood. This can involve steps such as search, sorting, joining various tables. The "how" of query execution is referred to as the **query plan**. It lays out the process your database software will execute to return the results of your query.

The `EXPLAIN` keyword is used to return the query plan for a given statement. This can be particularly useful when debugging slow or inefficient queries. You can use it by putting it immediately before the query of interest.

```SQL
EXPLAIN
SELECT 
    c.first_name,
    SUM(o.order_amount) AS total_order_amount
FROM orders o
INNER JOIN customers c
    ON o.customer_id = c.id
WHERE c.first_name LIKE '%n'
GROUP BY c.first_name;
```

However, the `EXPLAIN` statement does not execute the query automatically. To execute the query in addition to returning its query plan, we can use the `ANALYZE` keyword modifier in our `EXPLAIN` statements.

```SQL
EXPLAIN ANALYZE
SELECT 
    c.first_name,
    SUM(o.order_amount) AS total_order_amount
FROM orders o
INNER JOIN customers c
    ON o.customer_id = c.id
WHERE c.first_name LIKE '%n'
GROUP BY c.first_name;
```

Query plans can be intimidating and difficult to understand at first. But there are tools available to help you make sense of them. [Depesz.com](https://explain.depesz.com/) allows you to copy and paste PostgreSQL query plans and it will translate them for you. Some SQL clients such as MySQL Workbench have visual `EXPLAIN` tools as well.

## information_schema schema - TABLES and COLUMNS tables

Sometimes you are dropped into a database environment with no help at all. You don't know which way is up and which way is down, which table is what, or what the heck is in all the different fields. The `information_schema` can be a roadmap for you as you explore a new database.

`information_schema` is a **metadata** schema - in other words, it contains data _about_ your data. It comes pre-baked with most SQL software and contains many useful tables. In particular, the `TABLES` table and the `COLUMNS` table can be quite handy. The `TABLES` table contains information about all the tables across the schemas contained in a database, including table names and relevant timestamps (e.g. when it was created or modified). Take a look for yourself! 

```SQL
SELECT *
FROM information_schema.TABLES;
```

The `COLUMNS` table contains information that's one level deeper, namely information about the columns across the tables in the database. This includes column names and data types.

```SQL
SELECT *
FROM information_schema.COLUMNS
```

# 7. Resources
## Library Resources
The library has a number of resources which you can use to continue to learn SQL. These include the following books:

* [SQL for Dummies](https://libcat.arlingtonva.us/Record/.b20616727?searchId=18156584&recordIndex=1&page=1)
* [SQL All-in-One for Dummies](https://libcat.arlingtonva.us/Record/.b20687874?searchId=18156647&recordIndex=2&page=1)
* [Sams Teach Yourself SQL in 24 Hours](https://libcat.arlingtonva.us/Record/.b16646903?searchId=18156647&recordIndex=3&page=1)
* [Practical SQL: a beginner's guide to storytelling with data](https://libcat.arlingtonva.us/Record/.b19900624?searchId=18156647&recordIndex=6&page=1)
* [Getting Started with SQL: a hands-on approach for beginners](https://libcat.arlingtonva.us/Record/.b16647014?searchId=18156647&recordIndex=7&page=1)

There are many SQL courses on [Lynda.com](http://library.arlingtonva.libguides.com/aboutlynda) as well.

## Internet Resources

You can execute SQL queries interactively in the online editors below.
* [W3 Schools SQL Tryit Editor](https://www.w3schools.com/sql/trysql.asp?filename=trysql_asc)
* [SQL Fiddle](http://sqlfiddle.com/)

## SQL Dialects

The following websites have information on getting set up with some of the various SQL dialects. **(This list is not exhaustive.)**

* [PostgreSQL](https://www.postgresql.org/)
* [MySQL](https://www.mysql.com/)
* [Microsoft SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-2017)
* [MariaDB](https://mariadb.org/)
* [MongoDB](https://www.mongodb.com/)
* [SQLite](https://sqlite.org/index.html)
* [Microsoft Access](https://products.office.com/en-us/access) - **Not free, but comes pre-installed with most Windows OSes**
* [Redis](https://redis.io/)
* [Oracle](https://www.oracle.com/database/) - **Not free**

## Query Editors

The following software/integrated development environments (IDEs) can be used to interact with databases via a graphiacal user interface (GUI).  **(This list is not exhaustive.)**

* [SQuirrel for SQL](http://www.squirrelsql.org/)
* [HeidiSQL](https://www.heidisql.com/)
* [DBeaver](https://dbeaver.io/)
* [MySQL Workbench](https://www.mysql.com/products/workbench/) - **Only supports MySQL**
* [SQL Workbench](http://www.sql-workbench.eu/)
* [Sequel Pro](https://sequelpro.com) - **Mac only; only supports MySQL**
* [DataGrip](https://www.jetbrains.com/datagrip/) - **Paid, but free options available**
