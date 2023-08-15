# IN

The IN keyword used to filter data based on a specified list of values. It allows the creation of more concise and readable queries when needed to match a value against multiple possibilities. It provides a concise and efficient way to filter data based on a list of specified values.

## Using IN

IN keyword is used to simplify queries that involve comparing a value to multiple other values. It provides a shorthand way to perform such comparisons and is especially useful when dealing with long lists of potential matches. For example:

```sql
SELECT *
FROM table1
WHERE column1 IN (value1, value2);
```
This will will select all the columns in table1, however it will only return column1 with the values. 


