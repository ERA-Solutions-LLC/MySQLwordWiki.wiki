# Delete

DELETE refers to the action of removing specific records from a table based on specified 
conditions or removing all the data in a table. The DELETE statement allows data to selectively 
be eliminated from a table while leaving the table structure intact. The DELETE statement is necessary 
to maintain and cleaning data. Using DELETE can remove unwanted dated such as outdated data, or 
incorrect data, duplicated data, and can free up space by removing records that are no longer need.

# Using DELETE

DELETE can be used to remove all the data from tables or specific data in a table. In the following
example it will show how to remove all the data in a table using the DELETE statement and how to remove
specific data in a table.

```sql
# Deleting all the data in a table (This will not delete the table structure)

DELETE FROM table_name;

# Deleting specific data in a table

DELETE FROM table_name WHERE conditions;
```
It can look like something like this also:
```sql
# Deleting all the data in the table 'sellingProducts'
DELETE FROM sellingProducts;

# Deleting a specific data in the table 'sellingProducts' 
DELETE FROM products WHERE product_id = 3;
```
In the first example above it is deleting all the data in the table. In the second example it is only deleting all the 
data in the row that has the number 3 of "product_id". This can be further specific using more detailed conditions.
















