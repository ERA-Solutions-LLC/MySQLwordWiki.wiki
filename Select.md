# Select

SELECT is one of the core components of SQL and a cornerstone of working with relational 
databases. It allows you to retrieve data from one or more tables based on specific criteria.
SELECT is an essential tool for querying and retrieving data from MySQL databases. Understanding its 
syntax and various clauses enables you to efficiently extract the information you need for analysis, reporting, and other operations.

## Using SELECT

SELECT allows you to retrieve data from columns in a table. It is used in conjunction with FROM to retrieve 
data from tables. It can also be followed by the WHERE clause to further specify the data retrieval. SELECT can 
also be followed by the asterisk(*) to select all the columns in a table. In the first example 
it will show how the SELECT statement is used with FROM to retrieve data from a table, as shown: 

```sql
SELECT column1 FROM table1;

# This will just retrieve column1 data in table1
```

However the second example here will just select all the columns in the table:
```sql
SELECT * FROM table1;
```

This third example will show how the WHERE clause can be stated after to further specify the data retrieval with the stated conditions: 

```sql
SELECT column1 FROM table1 WHERE condition; 
# Brings back data from column1 with the specified conditions

SELECT * FROM table1 WHERE condition;
# Brings back data from all the columns that fits the specified condition 
```











