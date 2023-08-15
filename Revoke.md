# Revoke

REVOKE is used to remove specific privileges or permissions that have been previously granted to a user or role. It's used for maintaining database security and access control. By allowing administrators to remove previously granted privileges, it ensures that only authorized users have the necessary permissions to interact with database objects.

## Using REVOKE 
REVOKE keyword is used to revoke privileges from users or roles that were previously granted using the GRANT statement. This ensures that only authorized users have access to specific database objects and operations. As it is for GRANT the REVOKE is used like:
```sql
REVOKE privileges
ON database_name.table_name
FROM user_name@host;
```
This will remove any privileges that were previously granted to the user.

