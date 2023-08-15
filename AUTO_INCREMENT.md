# AUTO_INCREMENT

AUTO_INCREMENT is a attribute used to automatically generate unique values for a column, typically used for primary keys. It simplifies the process of assigning unique identifiers to records, ensuring data integrity and efficiency in database operations. 

## Using AUTO_INCREMENT

The primary use of the AUTO_INCREMENT keyword is to generate sequential and unique values for a column. It's most 
commonly applied to primary key columns while making a table. For example:
```sql
CREATE TABLE table_name (
  column_name INT AUTO_INCREMENT PRIMARY KEY,
  ...
);
```