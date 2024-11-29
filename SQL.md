SQL, Structured Query Language, is a programming language designed to manage data stored in these relational databases. SQL operates through simple, declarative statements. This keeps data accurate and secure, and it helps maintain the integrity of databases, regardless of size. We live in a data-informed world, and there are many businesses that store their information inside large, relational databases. This makes SQL a great skill not only for data scientists and engineers, but for anyone wanting to be data-literate.
[SQL] is a programming language designed to manipulate and manage data stored in relational databases.

A relational database is a database that organizes information into one or more tables.
A table is a collection of data organized into rows and columns.
A statement is a string of characters that the database recognizes as a valid command.


[CREATE TABLE] creates a new table.

[INSERT INTO] adds a new row to a table.

Every SQL query will begin with the SELECT command to fetch data from one or more tables.
[SELECT] queries data from a table.
Preview: Docs Adds, deletes, modifies or changes the data type of a column in a table.
[ALTER TABLE](https://www.codecademy.com/resources/docs/sql/commands/alter-table?page_ref=catalog)
 changes an existing table.
Preview: Docs Loading link description
[UPDATE](https://www.codecademy.com/resources/docs/sql/commands/update?page_ref=catalog)
 edits a row in a table.
Preview: Docs Loading link description
[DELETE FROM](https://www.codecademy.com/resources/docs/sql/commands/delete?page_ref=catalog)
 deletes rows from a table.
Preview: Docs Loading link description
[Constraints](https://www.codecademy.com/resources/docs/sql/constraints?page_ref=catalog)
 add information about how a column can be used.

Comparison operators used with the WHERE clause are:
```
= equal to
!= not equal to
> greater than
< less than
>= greater than or equal to
<= less than or equal to
```

% is a wildcard character that matches zero or more missing characters in the pattern. For example:
```
A% matches all movies with names that begin with letter ‘A’
%a matches all movies that end with ‘a’
```

Preview: Docs Returns `TRUE` if its first text argument matches the wildcard pattern in its second argument.
[LIKE](https://www.codecademy.com/resources/docs/sql/operators/like?page_ref=catalog)
 can be a useful operator when you want to compare similar values.

The movies table contains two films with similar titles, ‘Se7en’ and ‘Seven’.

How could we select all movies that start with ‘Se’ and end with ‘en’ and have exactly one character in the middle?

```
SELECT * 
FROM movies
WHERE name LIKE 'Se_en';

```
to Clipboard

LIKE is a special operator used with the 
Preview: Docs Loading link description
[WHERE](https://www.codecademy.com/resources/docs/sql/commands/where)
 clause to search for a specific pattern in a column.

```name LIKE 'Se_en'``` is a condition evaluating the name column for a specific pattern.

Se_en represents a pattern with a wildcard character.

The ```_``` means you can substitute any individual character here without breaking the pattern. The names Seven and Se7en both match this pattern.

Similar to AND, the OR operator can also be used to combine multiple conditions in [WHERE], but there is a fundamental difference:


[AND] operator displays a row if all the conditions are true.
[OR] operator displays a row if any condition is true.

Let’s summarize what we’ve learned so far:

Preview: Docs Returns all rows that have matching values in both tables and omits non-matching rows.
[JOIN](https://www.codecademy.com/resources/docs/sql/commands/inner-join?page_ref=catalog)
 will combine rows from different tables if the join condition is true.

Preview: Docs Combines matching rows with rows from the left-side table.
[LEFT JOIN](https://www.codecademy.com/resources/docs/sql/commands/left-join?page_ref=catalog)
 will return every row in the left table, and if the join condition is not met, NULL values are used to fill in the columns from the right table.

Preview: Docs Primary keys are special columns used to uniquely identify each row of a table in SQL.
[Primary key](https://www.codecademy.com/resources/docs/sql/primary-keys?page_ref=catalog)
 is a column that serves a unique identifier for the rows in the table.

Preview: Docs Primary keys are special columns used to uniquely identify each row of a table in SQL.
[Foreign key](https://www.codecademy.com/resources/docs/sql/primary-keys?page_ref=catalog)
 is a column that contains the primary key to another table.

Preview: Docs Loading link description
[CROSS JOIN](https://www.codecademy.com/resources/docs/sql/joins?page_ref=catalog)
 lets us combine all rows of one table with all rows of another table.

Preview: Docs Loading link description
[UNION](https://www.codecademy.com/resources/docs/sql/commands/union?page_ref=catalog)
 stacks one dataset on top of another.

Preview: Docs Loading link description
[WITH](https://www.codecademy.com/resources/docs/sql/commands/with?page_ref=catalog)
 allows us to define one or more temporary tables that can be used in the final query.