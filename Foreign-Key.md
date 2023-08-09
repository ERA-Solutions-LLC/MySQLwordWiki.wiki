# Foreign Key

Foreign key establishes a connection between two tables, making data relationships and enforcing 
referential integrity. It is very important for maintaining consistent and meaningful data across interconnected 
tables. Foreign keys are fundamental in database design. By creating links between tables, they uphold data integrity, 
support complex queries, and provide a solid foundation for maintaining structured and meaningful datasets.

## Using Foreign Key

In the following example it will show how a foreign key is made and how a PRIMARY KEY is needed 
to make a foreign key. The reference table must also have a PRIMARY KEY to be called upon by the table making 
the reference. Making a the table is as follows:

```sql
CREATE TABLE table1 (
  column1 datatype PRIMARY KEY,
  column2 datatype,
  column3 datatype ,
  FOREIGN KEY (column2) REFERENCES table2(column5)
);
```
While making the foreign key you must declare the column that will be making the reference as shown in parenthesis, 
then it will be followed by the REFERENCE keyword. This will signify the table getting referenced, as shown it is followed
by the reference table and in the parenthesis the column it will be taking information from and putting it into the column making
the reference and in this case will be the column2. So the information in table2 in column5 will be put into table1 in column2 making
a relationship between the to tables. 








