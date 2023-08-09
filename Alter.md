# ALTER

[ALTER](https://github.com/ERA-Solutions-LLC/MySQLwordWiki/wiki/Alter) refers to the action of modifying the structure of an existing [table](https://github.com/ERA-Solutions-LLC/MySQLwordWiki/wiki/Table) or [column](https://github.com/ERA-Solutions-LLC/MySQLwordWiki/wiki/Column). 
ALTER statement allows to make changes to the definition of these objects without 
dropping and recreating them. The ALTER statement is essential for adapting database 
schemas as the application evolves. It allows the addition of new columns to an existing [table](https://github.com/ERA-Solutions-LLC/MySQLwordWiki/wiki/Table),
change the attributes or datatypes of existing columns, remove columns from a table, apply constraints 
to columns and rename tables, columns. By using the ALTER statement, it can maintain and adapt 
database schemas without the need to recreate entire objects.

# Using ALTER in tables 

ALTER can be used to add a [column](https://github.com/ERA-Solutions-LLC/MySQLwordWiki/wiki/Column), modify a column, dropping a column, and add constraints to columns or even change a table name in 
a [table](https://github.com/ERA-Solutions-LLC/MySQLwordWiki/wiki/Table). In this example it show how the ALTER statement is used to alter a table by adding a column to it.
```sql
ALTER TABLE table_name
ADD COLUMN new_column_name datatype;
```














