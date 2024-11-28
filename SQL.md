Preview: Docs SQL, Structured Query Language, is a programming language designed to manage data stored in these relational databases. SQL operates through simple, declarative statements. This keeps data accurate and secure, and it helps maintain the integrity of databases, regardless of size. We live in a data-informed world, and there are many businesses that store their information inside large, relational databases. This makes SQL a great skill not only for data scientists and engineers, but for anyone wanting to be data-literate.
[SQL](https://www.codecademy.com/resources/docs/sql?page_ref=catalog)
 is a programming language designed to manipulate and manage data stored in relational databases.

A relational database is a database that organizes information into one or more tables.
A table is a collection of data organized into rows and columns.
A statement is a string of characters that the database recognizes as a valid command.

Preview: Docs Loading link description
[CREATE TABLE](https://www.codecademy.com/resources/docs/sql/commands/create-table?page_ref=catalog)
 creates a new table.
Preview: Docs Loading link description
[INSERT INTO](https://www.codecademy.com/resources/docs/sql/commands/insert-into?page_ref=catalog)
 adds a new row to a table.
Preview: Docs Every SQL query will begin with the SELECT command to fetch data from one or more tables.
[SELECT](https://www.codecademy.com/resources/docs/sql/commands/select?page_ref=catalog)
 queries data from a table.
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