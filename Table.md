# Table
A table is a core component for storing and organizing data in a structured manner. Tables are used to represent 
entities, and each row in a table represents a single record or instance of that entity. Columns in the table 
correspond to attributes or properties of the entity. Tables are the building blocks of data storage and manipulation 
in MySQL. By designing tables that reflect real-world entities and relationships it creates a structured foundation 
for efficient data management, analysis, and retrieval. 

# Creating a Table

To create a table the CREATE TABLE syntax is used with the table name. When making a table, it is a **must** to 
declare a column or multiple columns with their respective datatypes. For example creating a table will look like this:
```sql
CREATE TABLE table_name (
    column1 datatype,
    column2 datatype,
    ...
);

#  A complete table can look like this 

CREATE TABLE students (
    student_id INT,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    age INT,
    email VARCHAR(100)
);
``` 
The first example demonstrates the way tables are made. While the second example shows how it is put into practice, 
first it comes with the CREATE TABLE syntax with the respective table name. Then comes a column name with a defined datatype. After the
table is followed by multiple columns with their datatypes. 











