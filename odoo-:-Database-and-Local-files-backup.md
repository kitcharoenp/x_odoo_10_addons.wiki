### Local Files Backup
Make the script file in the `/etc/cron.daily`.

```
#!/bin/bash
# Get year-month-day from current date - 3 days
DATE_MINUS_7=`date +%Y-%m-%d -d "7 day ago"`
# Get year-month-day from current date
DATE=`date +%Y-%m-%d`
```
