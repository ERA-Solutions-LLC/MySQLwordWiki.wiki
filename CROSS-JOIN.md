# CROSS JOIN

CROSS JOIN is used to combine every row from two or more tables. It's a powerful operation that creates all possible combinations between the tables involved. Be mindful of its potential to create large result sets. Understanding when and how to use it effectively can contribute to efficient and meaningful database operations.

## Using CROSS JOIN
CROSS JOIN is used to create combinations of rows from different tables. It's often used when you need to generate all possible combinations, but it can lead to a large number of rows. For example: 
```sql
SELECT table1.column1, table2.column1
FROM table1
CROSS JOIN table2;
```
In this example it will combine the two tables and return all the matches and all that were not a match. Essentially returning very repetitive data.

However adding a condition to the CROSS JOIN where two tables share a relationship using FOREIGN KEY , the results will essentially be the same as using a INNER JOIN. For example: 
```sql
SELECT table1.column1, table2.column1
FROM table1
CROSS JOIN table2
WHERE table1.foreignkeyColumn1 = table2.foreignkeyColumn1;
```









