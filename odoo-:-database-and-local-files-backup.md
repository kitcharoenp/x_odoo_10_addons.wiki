### Local Files and Database Backup
* Make the `odoo10_rsync_backup` script file in the `/etc/cron.daily`.

```
#!/bin/bash
# Get year-month-day from current date - 7 days
DATE_MINUS_7=`date +%Y-%m-%d -d "7 day ago"`
# Get year-month-day from current date
DATE=`date +%Y-%m-%d`

DIR=/opt/odoo10_backup/
DST=$DIR/${DATE}

DEL_DIR=$DIR/${DATE_MINUS_7}

# make the $DST directory if it's not exist
mkdir -p $DST

# delete all files in $DST if it's exist.
rm -rf $DST/*

# redirect stdout/stderr to a file
exec &> ${DST}/backup_log_${DATE}.log

# Backup postgres database

# Use pg_dump backup the productions170820 database in tar format
su - -c 'pg_dump -Ft productions170820 > /var/lib/postgresql/productions170820.tar' postgres

# Move the backup from postgres dir to bacup directory
mv /var/lib/postgresql/productions170820.tar $DST

# rsync command backup
rsync -azP --delete /opt/odoo $DST

rsync -azP --delete /opt/x_odoo_10_addons $DST

rsync -azP --delete /opt/from_odoo_app $DST

rsync -azP --delete /opt/from_odoo_oca $DST

# delete a directory which the directory name is current date - 7 days
rm -Rf $DEL_DIR
```

* Make A File Executable 
```
sudo chmod +x odoo10_rsync_backup
```
### Postgres Database Backup

* **Switch to postgres user**
```
$ sudo su postgres
```

* **Backup Database**

**-Ft** : specifies the output file tar format 

```
$ pg_dump -Ft productions170820 > productions170820.bak
```
### Restore a database with pg_restore
Create the `productions170820` database for restore
```
$ psl
psql (10.3 (Ubuntu 10.3-1.pgdg16.04+1), server 9.6.8)
Type "help" for help.

postgres=# CREATE DATABASE productions170820;

postgres=#\l
                                     List of databases
       Name        |  Owner   | Encoding |  Collate   |   Ctype    |   Access privileges   
-------------------+----------+----------+------------+------------+-----------------------
 postgres          | postgres | UTF8     | en_GB.utf8 | en_GB.utf8 | 
 productions       | odoo     | UTF8     | en_GB.utf8 | en_GB.utf8 | 
 productions170820 | odoo     | UTF8     | en_GB.utf8 | en_GB.utf8 | 
 template0         | postgres | UTF8     | en_GB.utf8 | en_GB.utf8 | =c/postgres          +
                   |          |          |            |            | postgres=CTc/postgres
 template1         | postgres | UTF8     | en_GB.utf8 | en_GB.utf8 | postgres=CTc/postgres+
                   |          |          |            |            | =c/postgres
(5 rows)

postgres=#\q
```
Restore databases using `pg_restore`
```
$ pg_restore --db_name productions170820 --verbose /opt/productions170820.bak
```
Change Owner Database to odoo user
```
postgres=# alter database productions170820 owner to odoo;
ALTER DATABASE
postgres=#
```
### Change the owner of source code
```
chown -R odoo:odoo from_odoo_app/ from_odoo_oca/ odoo/ x_odoo_10_addons/
```