# Primary Key

Primary key are used to uniquely identify individual records within a table. It's a fundamental concept that 
ensures data integrity, facilitates efficient data retrieval, and forms the basis for establishing relationships between 
tables. A primary key guarantees that each record in a table has a unique identifier. This eliminates duplication and 
ensures data integrity. It is also used for rapid data retrieval and acts as a reference point for queries. By providing 
uniqueness and efficient data retrieval, it ensures the accuracy and integrity of your data while enabling the establishment 
of meaningful relationships between tables.

## Making a Primary Key

To use a Primary Key in a table it must be established at the creation of a table. As shown:

```sql 
CREATE TABLE table1 (
  column1 datatype PRIMARY KEY,
  column2 datatype,
  column3 datatype
);
```
Calling the Primary Key right after the column creation will make this table have a uniquely identifiable record. A
table can have only have one PRIMARY KEY declaration because the primary key is a unique identifier for each row in 
the table.


