# Column

A column is a element within a table that holds data related to a specific attribute or property 
of the records stored in the table. Columns define the structure of the table and determine the type 
of data that can be stored. Columns play a crucial role in organizing and categorizing data within a 
table. Each column represents a unique attribute or property of the entity being stored. 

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
In the table creation it also contains the column creation where you have to define a name and a datatype.

### Making columns in a already defined table

You can also add/create a column in a already defined table without having to remake the table. This is
very useful because if you forget to add a column or need to add more columns to a table without the needing
to remake the whole table, you can use the ALTER TABLE with the ADD COLUMN syntax to add a column. For example:
```sql
ALTER TABLE table_name 
ADD COLUMN new_column_name datatype;
```
This will alter the table called "table_name" by adding a column named "new_column_name" with its datatype.










