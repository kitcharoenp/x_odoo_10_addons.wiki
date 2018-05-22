This wiki get some infomatin from blog [Monitoring PostgreSQL VACUUM processes](https://www.datadoghq.com/blog/postgresql-vacuum-monitoring/). 

**Vacuuming** is a necessary aspect of maintaining a healthy and efficient PostgreSQL database. PostgreSQL’s built-in **autovacuuming** feature provides another benefit over manual vacuuming.  It periodically runs an ANALYZE process to gather the latest statistics about frequently updated tables.

### Verify Autovacuuming Turned on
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
```
autovacuum_vacuum_scale_factor = 0
autovacuum_vacuum_threshold = 5000
autovacuum_analyze_scale_factor = 0
autovacuum_analyze_threshold = 5000
``