### Local Files Backup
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
```
$ pg_restore -d db_name /path/to/your/file/dump_name.tar -c -U db_user
```
