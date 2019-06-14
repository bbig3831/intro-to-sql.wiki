Welcome to the **Introduction to SQL** wiki page! This page contains the syllabus used for the Arlington Public Library's introductory SQL course.

## 1. Basic database concepts

### What is a database?

A **database** is an organized collection of data, usually stored electronically on a desktop computer or a server. Databases can hold all sorts of data: weather data (daily temperature highs and lows), medical data (patients' blood pressure), business data (invoice numbers or sales). If you can think of a type of data, you can put it in a database!

## What is a database management system (DBMS)?

A **database management system (DBMS)** is a software system that allows users to interact with a database. With this software, users can typically perform four main types of operations, usually referred to as **CRUD**:

* `CREATE` - Users can create new data in the database. Let's say you have a website that someone signs up for. You'll want to create a new record for that user.
* `READ` - Users can read from existing data in the database. Who are your website's current users? A `READ` operation will help you check.
* `UPDATE` - Users can update or change existing data in the database. If John Doe wants to change his e-mail address on your website, an `UPDATE` operation can make that change
* `DELETE` - Users can delete existing data. You're going off the grid and want to delete all your Facebook data. That's where a `DELETE` operation comes in!

### What is a schema?

A **schema** defines the structures and rules inside a database. Think of a schema as like the blueprint of your house: you're not going to live in it, but it helps you see at a high level what your house looks like. Schemas define who has access to the data, what they can do, how the data is stored, and many other things.

### What is a table?

If you've seen a spreadsheet before, you've seen a table! A **table** is a structure that contains data across rows and columns (or fields). Tables are the most fundamental and useful of all database structures.

### What is SQL?

The **Structured Query Language**, or SQL, is a standardized programming language used for interacting with databases. SQL allows users to perform the CRUD operations mentioned above. Although there are formally defined standards for SQL, there are many different dialects or flavors of SQL which all behave slightly differently. Basic CRUD functionality will mostly be the same, but what works in one SQL dialect may not work in others

## 2. Selecting data from database tables

### SELECT keyword

### FROM keyword
### SELECT DISTINCT
### LIMIT keyword
### ORDER BY clause

## 3. Filtering data

### WHERE clause
### AND keyword
### OR keyword
### IN keyword
### LIKE keyword
### BETWEEN keyword

## 4. Aggregating data

### GROUP BY clause
### Aggregate functions, basic - MIN, MAX, SUM, COUNT, AVG

## 5. Joining data from multiple database tables

### JOIN ON clause
### Types of joins - LEFT, RIGHT, INNER, OUTER

## 6. Basic query optimization, administrative tools (if time allows)

### EXPLAIN keyword
### ANALYZE keyword
### information_schema schema - TABLES and COLUMNS tables
### Sub-queries, temporary tables, and common table expressions

## 7. Resources
### Library Resources
The library has a number of resources which you can use to continue to learn SQL. These include the following books:

* [SQL for Dummies](https://libcat.arlingtonva.us/Record/.b20616727?searchId=18156584&recordIndex=1&page=1)
* [SQL All-in-One for Dummies](https://libcat.arlingtonva.us/Record/.b20687874?searchId=18156647&recordIndex=2&page=1)
* [Sams Teach Yourself SQL in 24 Hours](https://libcat.arlingtonva.us/Record/.b16646903?searchId=18156647&recordIndex=3&page=1)
* [Practical SQL: a beginner's guide to storytelling with data](https://libcat.arlingtonva.us/Record/.b19900624?searchId=18156647&recordIndex=6&page=1)
* [Getting Started with SQL: a hands-on approach for beginners](https://libcat.arlingtonva.us/Record/.b16647014?searchId=18156647&recordIndex=7&page=1)

There are many SQL courses on [Lynda.com](http://library.arlingtonva.libguides.com/aboutlynda) as well.

### Internet Resources

You can execute SQL queries interactively in the online editors below.
* [W3 Schools SQL Tryit Editor](https://www.w3schools.com/sql/trysql.asp?filename=trysql_asc)
* [SQL Fiddle](http://sqlfiddle.com/)

### SQL Dialects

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

### Query Editors

The following software/integrated development environments (IDEs) can be used to interact with databases via a graphiacal user interface (GUI).  **(This list is not exhaustive.)**

* [SQuirrel for SQL](http://www.squirrelsql.org/)
* [HeidiSQL](https://www.heidisql.com/)
* [DBeaver](https://dbeaver.io/)
* [MySQL Workbench](https://www.mysql.com/products/workbench/) - **Only supports MySQL**
* [SQL Workbench](http://www.sql-workbench.eu/)
* [Sequel Pro](https://sequelpro.com) - **Mac only; only supports MySQL**
