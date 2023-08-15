# Drop

The DROP keyword is used to remove database objects such as tables and even entire databases. It's a powerful operation that permanently deletes the specified object and its associated data. Ensure that backups are made and that it's certain about the objects that need to be drop. By allowing the removal of tables and databases, it helps maintain a well-organized and efficient database structure. 

## Using DROP 

The DROP keyword is used to remove database objects that are no longer needed or to perform necessary maintenance tasks. It will be first declared alone and then the name of the object. In the following example it will be a database that is being removed:
```sql
DROP DATABASE database_name; # Remember this will remove all the data and the structure of everything in the database permanently 
```
As such, this can be done to a specific table as seen here: 
```sql
DROP TABLE table_name; # This will delete the whole table and its data permanetly
```





