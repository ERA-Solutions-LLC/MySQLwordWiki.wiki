# BY

The keyword BY is an essential component in the ORDER BY and GROUP BY clauses. It plays a significant 
role in arranging and aggregating data retrieved from databases.

## BY uses

BY is used in two primary clauses:

ORDER BY: The ORDER BY clause is used to sort the result set of a SELECT query. The BY keyword is used to specify the column by which the sorting should be performed. For example:
```sql
SELECT column1 
FROM table1
ORDER BY column1 ASC;
```

GROUP BY: The GROUP BY clause is used to group rows with the same values in specified columns. The BY keyword is used to denote the columns by which the grouping should be done.
```sql
SELECT column1, column2
FROM table1
GROUP BY column1, column2;
```









