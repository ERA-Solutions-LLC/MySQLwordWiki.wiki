# INNER JOIN

The INNER JOIN is used to combine rows from two or more tables based on a common column between them. It's a fundamental tool for retrieving data from related tables by matching their shared values. By establishing connections between tables based on common values, it enables you to retrieve comprehensive and meaningful information for analysis.

## Using INNER JOIN 

INNER JOIN keyword is used to retrieve data from multiple tables by combining rows that have matching values in a specified column. It's used to establish relationships between tables and obtain meaningful insights by retrieving related data. For example: 
```sql
SELECT table1.column1, table2.column1 table2.column2,
FROM table1
INNER JOIN table2 
ON table1.foreignColumn = table2.foreignColumn; # Here it is declaring the same column between the two tables otherwise the Foreign Key Column
```
This will return data that shows table1 column joined together with the columns of table2 using the foreign key column as reference.

Here is a real world example:
```sql
SELECT orders.order_id, customers.first_name, customers.last_name
FROM orders
INNER JOIN customers 
ON orders.customer_id = customers.customer_id; # The column "customer_id" is the FOREIGN KEY column that the tables share
```
This example shows how the order_id will match with the customers first and last name. This happens because of the relationship of the "customer_id" 
column between the two tables. By stating the relationship of the two columns, it is matching the "customer_id" with the "order_id" ; hence it is why the "order_id" column is receiving the first and last name and returning the combined columns of the tables. 






















