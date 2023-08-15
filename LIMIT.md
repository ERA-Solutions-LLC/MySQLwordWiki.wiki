# LIMIT

LIMIT is used to restrict the number of rows returned by a query. It's a handy tool for controlling the amount of data displayed in the result set.
By setting a maximum number of rows, it makes it easier to manage data retrieval efficiently, whether for displaying data to users or working with manageable subsets for analysis. 

## Using LIMIT

LIMIT keyword is used to set an upper limit on the number of rows that a query retrieves. This is especially useful when working with large datasets, as it allows you to focus on a subset of the data. For example: 
```sql
SELECT column1
FROM table1
LIMIT number_of_rows_to_retrieve; # If the "number_of_rows" was replaced with 3 it will only show 3 rows from column1
```
This will only return the specified number of rows of column1 in table1. 

### Offset and Count
LIMIT can also specify an offset to skip a certain number of rows before starting to retrieve data as seen here:
```sql
SELECT column1
FROM table1
LIMIT rows_to_skip, number_of_rows_to_retrieve; # For example if it was "LIMIT 5, 10;" it will skip five rows before retrieving 10 rows
```











