# FROM

FROM is a crucial keyword used in MySQL queries to specify the tables from which you want to retrieve 
data. The FROM clause forms the foundation for querying and manipulating data in a database. The FROM 
keyword is important in constructing SQL queries by defining the data source for data retrieval, this allows 
data to be retrieved and filtered. Understanding how to use the FROM clause effectively is important for querying 
and manipulating data to meet your specific requirements.

# Using FROM

FROM is used together with other MySQL clauses, such as SELECT, JOIN, and WHERE, to construct meaningful queries. FROM
is one of the basic building blocks that can create simple queries or complex queries. In the following examples it will
outline how FROM is used in queries. 

#### Retrieving data using FROM 

 In this example it will use SELECT and FROM to choose all the columns using the asterisk (*) to retrieve data from a table.
```sql
SELECT * FROM table_name;
```
All the same the FROM clause can be used in conjunction with the WHERE clause. For example:
```sql
SELECT * FROM table_name WHERE conditions;
```
In this example it further extends the importance of FROM in query building. 

#### Using FORM in joins 

FORM clause is also used in join junctions to specify the table that is being joined. For example:
```sql
SELECT a.id, a.name, b.name statuss
FROM students a 
JOIN exampleSTU b on a.schoolID=b.schoolID;
```
























