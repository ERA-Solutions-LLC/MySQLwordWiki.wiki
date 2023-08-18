# UPDATE 
UPDATE is used to modify existing records in a table. It's a powerful tool for changing data values in one or more columns based on specified conditions. By allowing you to change values in specified columns while applying conditions, it enables efficient data correction, updates, and maintenance.

## Using UPDATE
UPDATE is used to modify data in a table by changing the values of one or more columns. It's commonly used to correct errors, update outdated information, or implement changes in a database. For example:
```sql
UPDATE table1
SET column1 = new_value1
WHERE condition;
```
Here it will update table1 and set the new value of column1 to the new_value1. 

### CAUTION
Be cautious when using the UPDATE keyword, especially without a proper WHERE clause. Without a condition, it can modify all rows in the table, leading to unintended changes.


