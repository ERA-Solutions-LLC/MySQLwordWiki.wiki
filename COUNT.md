# COUNT

The COUNT keyword is a powerful aggregate function used to calculate the number of rows that match a specific condition or are present in a result set. It's a fundamental tool for obtaining counts and understanding data distribution. By providing a effective way to obtain counts based on specified conditions, it aids in data analysis, reporting, and decision-making processes. 

## Using COUNT

COUNT is used to retrieve the count of rows that meet a certain condition. It's often used to get insights into the size of a dataset or the frequency of certain occurrences. Like a aggregate function it will be declared after a SELECT statement then followed by the column names in parenthesis, for example
```sql
SELECT COUNT(column1) FROM table1 WHERE condition;
```
This will return the number of rows that fit the condition.
However to get a count of all the rows without any condition to just keep count, it will be used like: 
```sql
SELECT COUNT(*) FROM table1;
```
Using the * asterisk it will include all the columns and count all the rows in the table. 









