This wiki get some infomatin from blog [Monitoring PostgreSQL VACUUM processes](https://www.datadoghq.com/blog/postgresql-vacuum-monitoring/). 

**Vacuuming** is a necessary aspect of maintaining a healthy and efficient PostgreSQL database. PostgreSQL’s built-in **autovacuuming** feature provides another benefit over manual vacuuming.  It periodically runs an ANALYZE process to gather the latest statistics about frequently updated tables.

### **VACUUM metrics to monitor**
* [**Dead rows**](https://www.datadoghq.com/blog/postgresql-vacuum-monitoring/#dead-rows) 
```
SELECT relname, n_dead_tup FROM pg_stat_user_tables;
```
* [**Table disk usage**](https://www.datadoghq.com/blog/postgresql-vacuum-monitoring/#table-disk-usage)

Query shows you the table that is using the most disk space in your database
```
SELECT 
       relname AS "table_name", 
       pg_size_pretty(pg_table_size(C.oid)) AS "table_size" 
FROM 
       pg_class C 
LEFT JOIN pg_namespace N ON (N.oid = C.relnamespace) 
WHERE nspname NOT IN ('pg_catalog', 'information_schema') AND nspname !~ '^pg_toast' AND relkind IN ('r') 
ORDER BY pg_table_size(C.oid) 
DESC LIMIT 1;
```
* [**Last time (auto)vacuum ran**](https://www.datadoghq.com/blog/postgresql-vacuum-monitoring/#last-time-autovacuum-ran)
In PostgreSQL 9.6 can use `pg_stat_progress_vacuum`, which gives some metrics about the ongoing vacuum process.
```
SELECT relname, last_vacuum, last_autovacuum FROM pg_stat_user_tables;
```

### Verify Autovacuuming Turned on
Read more details on [Investigating common VACUUM-related issues](https://www.datadoghq.com/blog/postgresql-vacuum-monitoring/#investigating-common-vacuum-related-issues)
* [The autovacuum process is disabled on your database](https://www.datadoghq.com/blog/postgresql-vacuum-monitoring/#is-autovacuum-running)
* [The autovacuum process is disabled on one or more tables](https://www.datadoghq.com/blog/postgresql-vacuum-monitoring/#autovacuum-may-be-disabled-on-certain-tables)
* [Autovacuuming settings aren’t keeping pace with updates](https://www.datadoghq.com/blog/postgresql-vacuum-monitoring/#autovacuuming-settings-aren-t-keeping-pace-with-updates)
* [Lock conflicts](https://www.datadoghq.com/blog/postgresql-vacuum-monitoring/#vacuums-are-running-into-lock-conflicts)
* [Long-running open transactions](https://www.datadoghq.com/blog/postgresql-vacuum-monitoring/#longrunning-open-transactions)
```
postgres=# SELECT name, setting FROM pg_settings WHERE name like '%autovacuum%';
                name                 |  setting  
-------------------------------------+-----------
 autovacuum                          | on
 autovacuum_analyze_scale_factor     | 0.1
 autovacuum_analyze_threshold        | 50
 autovacuum_freeze_max_age           | 200000000
 autovacuum_max_workers              | 3
 autovacuum_multixact_freeze_max_age | 400000000
 autovacuum_naptime                  | 60
 autovacuum_vacuum_cost_delay        | 20
 autovacuum_vacuum_cost_limit        | -1
 autovacuum_vacuum_scale_factor      | 0.2
 autovacuum_vacuum_threshold         | 50
 autovacuum_work_mem                 | -1
 log_autovacuum_min_duration         | -1
(13 rows)

```
### Verify Statistics Collector is enabled
```
postgres=# SELECT name, setting FROM pg_settings WHERE name like '%track%';
           name            | setting 
---------------------------+---------
 track_activities          | on
 track_activity_query_size | 1024
 track_commit_timestamp    | off
 track_counts              | on
 track_functions           | none
 track_io_timing           | off
(6 rows)
postgres=#
```
### Thresholds and Scale Factors Setting in `postgresql.conf`
Solution is disable the **scale factor** then trigger the cleanup after generating 5000 dead tuples. The cleanup is triggered whenever the number of dead tuples (see as **pg_stat_all_tables.n_dead_tup**) exceeds. This instruction from [Autovacuum Tuning Basics](https://blog.2ndquadrant.com/autovacuum-tuning-basics/)  
```
autovacuum_vacuum_scale_factor = 0
autovacuum_vacuum_threshold = 5000
autovacuum_analyze_scale_factor = 0
autovacuum_analyze_threshold = 5000
```
### Throttling
Further read on [Autovacuum Tuning Basics](https://blog.2ndquadrant.com/autovacuum-tuning-basics/)
> What we generally do is increasing the cost_limit parameter, e.g. to 1000 (or 2000), which increases the throughput by 5x (or 10x).

```
autovacuum_vacuum_cost_limit = 1000
```