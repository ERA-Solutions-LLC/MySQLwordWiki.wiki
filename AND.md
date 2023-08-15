# AND

AND is a powerful logical operator in MySQL that allows combinations of multiple conditions 
in a WHERE clause to filter data from a table. It can also be used to create a compound condition, where both conditions must be true for a row 
to be included in the result set. It allows to narrow down query results by specifying multiple conditions 
that must all be true. This allows precise data to be filter based on multiple criteria, enabling it to retrieve 
information needed from a database.

## Using AND 
The AND operator is used to create multiple conditions that must be true to retrieve data. In the following example it will show the
creation of two conditions which must be true to retrieve data : 
```sql
SELECT column1, column2, ...
FROM table_name
WHERE condition1 AND condition2 AND ...;
```
This shows the first condition being declared after the WHERE statement, however using the AND operator will add another condition which must be 
fulfilled to retrieve data. 

