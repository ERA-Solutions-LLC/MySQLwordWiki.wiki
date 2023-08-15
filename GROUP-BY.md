# GROUP BY

The GROUP BY clause is used to aggregate data and group rows based on the values in one or more columns. It is a important tool for summarizing and analyzing data. By grouping rows based on specific columns and performing aggregate functions, it facilitates the generation of meaningful insights from data.

## Using GROUP BY 
GROUP BY keyword is used  to combine rows with similar values in specified columns and aggregate data within those groups.
For example in where columns will be grouped together: 
```sql
SELECT column1, column2
FROM table_name
GROUP BY column1, column2;
```
However aggregated functions can be used for example:
```sql
SELECT column1, aggregate_function(column_name) # The "column_name" will be a new name for the column that will show the aggregated function
FROM table_name
GROUP BY column1;
```
For a real world situation it will look like this: 
```sql
SELECT category, AVG(price) # Here a new column of "price" will be shown with the average of the category column
FROM products
GROUP BY category;
```
Here in this example, it will group the "category" column with the average "price" for each "category". 




















