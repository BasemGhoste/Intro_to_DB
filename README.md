# Book Store Database

A MySQL learning project demonstrating a relational schema for a book store and SQL exercises against it.

## Data model

| Table | Purpose | Relationships |
| --- | --- | --- |
| `Authors` | Author records | One author can have many books |
| `Books` | Book titles, prices, and publication dates | References `Authors` |
| `Customers` | Customer records | One customer can have many orders |
| `Orders` | Customer orders | References `Customers` |
| `Order_Details` | Books and quantities in each order | References `Orders` and `Books` |

The schema uses primary keys, foreign keys, and a unique customer email constraint.

## Repository guide

- `alx_book_store.sql` creates the database and tables.
- `task_2.sql` contains an additional schema exercise.
- `task_3.sql` and `task_4.sql` demonstrate table and column inspection.
- `task_5.sql` and `task_6.sql` contain example inserts.
- `MySQLServer.py` is a Python connection exercise with placeholder connection settings.

## Getting started

Install MySQL and use an account permitted to create a database. From the repository directory, run the schema against a **fresh** database environment.

```bash
mysql -u YOUR_USER -p < alx_book_store.sql
mysql -u YOUR_USER -p -e "USE alx_book_store; SHOW TABLES;"
```

The table creation statements are not idempotent. Review the task files before running them against an existing database. On systems with case-sensitive table names, match the capitalization used in the schema when running the insert exercises.

## Scope

This is a database design and SQL practice repository. The Python connection example requires local credentials and the MySQL Connector package before use.
