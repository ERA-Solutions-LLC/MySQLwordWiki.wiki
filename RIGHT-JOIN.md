# RIGHT JOIN
RIGHT JOIN keyword is used to combine rows from two or more tables based on a specified condition, while also including all rows from the right (or second) table, regardless of whether there are matches in the left (or first) table. It's a powerful tool for retrieving data from related tables while ensuring that no data is excluded from the right table. By combining data from tables it allows you to create comprehensive datasets that include unmatched records from the right table. It is the opposite of the LEFT JOIN statement.

## Using RIGHT JOIN
RIGHT JOIN keyword is used to retrieve data from the right table and match it with rows from the left table. If no matching row is found in the left table, the result will still include the row from the right table, with null values in the left table columns. For example:
```sql
SELECT table1.column1, table2.column1 table2.column2,
FROM table1
RIGHT JOIN table2 
ON table1.foreignColumn = table2.foreignColumn; # Here it is declaring the same column between the two tables otherwise the Foreign Key Column
```
Here it will join all of table2 to table1 and if there is no matching rows of table1 to table2, it will still show all of table2 but null value for table1. The opposite of LEFT JOIN will happen.













