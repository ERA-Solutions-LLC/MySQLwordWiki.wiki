# Column

A [column](https://github.com/ERA-Solutions-LLC/MySQLwordWiki/wiki/Column) is a element within a [table](https://github.com/ERA-Solutions-LLC/MySQLwordWiki/wiki/Table) that holds data related to a specific attribute or property 
of the records stored in the table. Columns define the structure of the [table](https://github.com/ERA-Solutions-LLC/MySQLwordWiki/wiki/Table) and determine the type of data that can be stored. Columns play a crucial role in organizing and categorizing data within a 
[table](https://github.com/ERA-Solutions-LLC/MySQLwordWiki/wiki/Table). Each [column](https://github.com/ERA-Solutions-LLC/MySQLwordWiki/wiki/Column) represents a unique attribute or property of the entity being stored. 

# Creating Columns

Columns are created while making a table. Tables are made of columns that are defined in the creation 
of a table. For example:
```sql
CREATE TABLE table_name (
    column1 datatype,
    column2 datatype,
    ...
);
```
In the table creation it also contains the column creation where it must have a defined name and datatype.

### Making columns in a already defined table

A column can also be added in a already defined table without having to remake the table. This is
very useful when a column has not been added yet or forgetting to add a column into a table. In this example the 
ALTER TABLE is used with the ADD COLUMN syntax to add a column: 
```sql
ALTER TABLE table_name 
ADD COLUMN new_column_name datatype;
```
This will alter the table called "table_name" by adding a column named "new_column_name" with its datatype.










