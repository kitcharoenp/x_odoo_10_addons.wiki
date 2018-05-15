### How to reload config settings without restarting database
1. From the command-line shell
```
su - postgres
/usr/bin/pg_ctl reload
```
2. Using SQL
```
SELECT pg_reload_conf();
```
### How to list user accounts?
use `\du[+]  [PATTERN]      list roles`
```
postgres=# \du
List of roles
-[ RECORD 1 ]----------------------------------------------------------
Role name  | odoo
Attributes | Create DB
Member of  | {}
-[ RECORD 2 ]----------------------------------------------------------
Role name  | postgres
Attributes | Superuser, Create role, Create DB, Replication, Bypass RLS
Member of  | {}
postgres=#
```
### Change owner
```
postgres=# alter database productions170820 owner to odoo;
ALTER DATABASE
postgres=#
```