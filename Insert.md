# Insert

INSERT is a statement in MySQL that is a fundamental command that allows you to add new records(rows) 
to a table. It's a crucial operation for populating databases with fresh data. By providing the values that need 
to be inserted, MySQL then takes care of placing them into the appropriate columns. By understanding its syntax and 
usage, it can efficiently populate the databases with the necessary information.

## Using Insert

While using insert, the values being declared must match the number of columns in the table. For example
if table1 has three columns and data needs to be inserted into table1 you will use the following: 

```sql
INSERT INTO table1 VALUES (value1, value2, value3);

# column1 will have value1 , column2 will have value2, column3 will have value3
```
In this example it is using the syntax INSERT INTO followed by the table that needs the new data in which this 
case is table1, then it's followed by the declaration of VALUES. As shown it has three values being inserted matching
the number of columns of table1. 














