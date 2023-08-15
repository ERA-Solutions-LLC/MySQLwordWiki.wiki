# MIN

The MIN is used to retrieve the minimum value from a column. It's a powerful tool for finding the lowest value in a set of data. Opposite of it's counterpart of MAX. 

## Using MIN
MIN keyword is used to perform an aggregate operation that returns the minimum value in a specified column. Useful for identifying the lowest value in a dataset, such as the lowest stock price or the earliest date. For example:
```sql
SELECT column1, MIN(column_name)
FROM table1;
```
This will return the lowest value in column1 in table1.


