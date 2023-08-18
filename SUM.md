# SUM
SUM is aggregate function used to calculate the total sum of values in a specific column. It's a powerful tool for performing mathematical operations on numeric data in a database. It enables you to quickly retrieve insights about cumulative data in your database.

## Using SUM 
SUM is to aggregate and calculate the sum of numeric values in a column. It's often used to retrieve the total of values such as sales, quantities, or scores. For example:
```sql
SELECT SUM(column1) FROM table1;
```
This will calculate the sum of all of column1 from table1.

A real world situation can include finding the total amount of products ordered for example:
```sql
SELECT SUM(number_of_orders)
FROM products;
```
Here it will calculate the sum of the column "number_of_orders" from the table "products" allowing to see how much products have been ordered. 










