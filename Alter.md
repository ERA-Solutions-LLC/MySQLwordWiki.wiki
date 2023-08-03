# ALTER

ALTER refers to the action of modifying the structure of an existing tables or columns. 
ALTER statement allows you to make changes to the definition of these objects without 
dropping and recreating them. The ALTER statement is essential for adapting your database 
schema as your application evolves. It allows you to add new columns to an existing table,
change the attributes or data types of existing columns, remove columns from a table, apply constraints 
to columns and rename tables, columns. By using the ALTER statement, you can maintain and adapt your 
database schema without the need to recreate entire objects.

# Using ALTER in tables 

You can use ALTER to add a column, modify a column, dropping a column, and add constraints to columns or even change a table name in 
a table. In this example it show how the ALTER statement is used to alter a table by adding a column to it.
```sql
ALTER TABLE table_name
ADD COLUMN new_column_name datatype;
```














