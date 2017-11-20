### ERROR: could not obtain lock on row in relation "ir_cron"
```
max_cron_threads = 1
```

### Killing idle transactions automatically
The default value of idle_in_transaction_session_timeout is 0, which means disabled:
```
[postgres] > show idle_in_transaction_session_timeout;
 idle_in_transaction_session_timeout 
-------------------------------------
 0
(1 row)
```
set it to one minute…
```
[postgres] > alter system set idle_in_transaction_session_timeout='1min';
ALTER SYSTEM
```
