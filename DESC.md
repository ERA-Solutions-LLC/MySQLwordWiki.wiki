# DESC

The DESC keyword means descending and is used together with the ORDER BY clause to specify the descending order for sorting data results. It's a fundamental keyword for arranging data in descending order based on the values in a specified column. By using it together with the ORDER BY clause, it can arrange query results in a structured and organized manner, making data analysis and presentation more effective.

## Using DESC 

DESC keyword is used to arrange data in descending order during result retrieval. It complements the ASC keyword. While using DESC it is declared after the GROUP BY statement and column name, for example: 
```sql
SELECT column1,
FROM table1
ORDER BY column1 DESC;
```
This will place column1 in descending order. 