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