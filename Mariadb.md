**NETWORKING**
- max_allowed_packet default on mariadb > v10

**CACHING**
- innodb_buffer_pool_size 
- innodb_buffer_pool_chunk_size
- innodb_buffer_pool_instances        = 1
- innodb_change_buffer_max_size       =25-40
- innodb_max_dirty_pages_pct          = 90
- innodb_strict_mode                  = on
- innodb_io_capacity                  = 200
- innodb_flush_sync                   = off
- innodb_buffer_pool_dump_at_shutdown = off

**THREADING**
- thread_handling set to conncetion
- innodb_read_io_threads

**QUERYING**
- Group multiple query together 
- log_output = 'TABLE';
- slow_query_log                      = on
- long_query_time

**INDEXING**
- Match Against
- Like

**TABLESPACE**
- Defragment
- Stict mode

**USEFUL SQL COMMAND**
mysql -u root -prodarorada
sudo service mariadb restart

SHOW GLOBAL STATUS LIKE 'Innodb_buffer_pool_pages_free'
SHOW GLOBAL VARIABLES