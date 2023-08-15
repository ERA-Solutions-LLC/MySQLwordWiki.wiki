# LIKE

LIKE keyword is used to perform pattern matching within string values. It's a versatile tool for searching and retrieving data based on partial or similar values. By using wildcards and specifying patterns, it allows the retrieval of rows that match certain conditions, making data retrieval and analysis more flexible and efficient.

## Using LIKE
LIKE keyword is used to filter rows based on specific patterns in string columns. It's particularly useful when you want to search for data that matches a certain pattern or contains a particular substring. For example: 
```sql
SELECT customer_name
FROM customers
WHERE customer_name LIKE 'a%'; -- Finds any values that starts with "a"
```
Here it will only show any customer that starts with the letter a. 
