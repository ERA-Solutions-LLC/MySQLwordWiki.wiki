# OR

OR keyword is used to perform logical operations to combine multiple conditions in a query like a AND. However unlike the AND, it will return which ever condition is true. It's an essential tool for creating flexible queries that retrieve data based on different criteria. It allows for more flexible data retrieval based on multiple conditions. By providing the option to match at least one condition, it enhances your ability to tailor queries to specific data analysis needs.

## Using OR 
OR keyword is used to provide an option to match at least one of multiple conditions in a query. For example:
```sql
SELECT column1,
FROM table1
WHERE condition1 OR condition2;
```
This will return either condition if it is true. 
