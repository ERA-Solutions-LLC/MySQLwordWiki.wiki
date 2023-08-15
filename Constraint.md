# Constraint

The CONSTRAINT keyword in MySQL is a fundamental element used to define rules or conditions that enforce data integrity within a database. It's a crucial tool for maintaining the accuracy, consistency, and relationships of data. While making a table CONSTRAINTS will be used to define rules or conditions for that column.

## Using Constraints

Constraints are used when making a table. Some examples of constraints are PRIMARY KEY and FOREIGN KEY. For example
```sql
CREATE TABLE table1 (
  column1 datatype PRIMARY KEY, # A constraint is being used in the form of PRIMARY KEY
  column2 datatype,
  column3 datatype
);
```