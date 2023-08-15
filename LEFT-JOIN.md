# LEFT JOIN

LEFT JOIN is used to combine rows from two or more tables based on a specified condition, while also including all rows from the left (or first) table, regardless of whether there are matches in the right (or second) table. It's a tool for retrieving data from related tables while ensuring that no data is excluded from the left table. By combining data from both tables based on a specified condition, it allows you to create comprehensive datasets that include unmatched records.

## Using LEFT JOIN

LEFT JOIN keyword is used to retrieve data from the left table and match it with rows from the right table based on a specified condition. If there is no matching row in the right table, the result will still include the row from the left table, with null values in the right table columns. For example: 
```sql
SELECT table1.column1, table2.column1 table2.column2,
FROM table1
LEFT JOIN table2 
ON table1.foreignColumn = table2.foreignColumn; # Here it is declaring the same column between the two tables otherwise the Foreign Key Column
```
Here it will join all of table1 to table2 and if there is no matching rows of table2 to table1, it will still show all of table1 but null value for table2.















