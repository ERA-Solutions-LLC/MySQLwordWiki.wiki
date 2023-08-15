# GRANT

The GRANT keyword in MySQL is used to provide specific privileges and permissions to users or roles for accessing and performing operations on database objects. It's a critical tool for controlling access and maintaining security within a MySQL database. Carefully consider the privileges of granting to users or roles, giving too many permissions can compromise security. By controlling access to database objects, it ensures that users have the appropriate permissions for their tasks while maintaining data integrity and security. 

## Using GRANT 

GRANT keyword is used to define what actions users or roles are allowed to perform within a database. It allows administrators to manage access rights to database objects. For example:
```sql
GRANT privileges # Privileges represent the specific operations (SELECT, INSERT, UPDATE, DELETE) that are being granted.
ON database1.table1
TO user_name@host;
```
GRANT is first used then is followed by the type of privileges. After the ON statement it will declare where the user will be granted access to and in this example it will be giving the permission for database1 in table1. Lastly the TO statement is declared followed by the name of the user being granted the access. 




