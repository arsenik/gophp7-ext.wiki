```
=====================================================================
PHP         : /home/rasmus/php-7.0.0-dev/sapi/cli/php 
PHP_SAPI    : cli
PHP_VERSION : 7.0.0-dev
ZEND_VERSION: 3.0.0-dev
PHP_OS      : Linux - Linux debian 3.2.0-4-amd64 #1 SMP Debian 3.2.65-1+deb7u2 x86_64
INI actual  : /home/rasmus/php-7.0.0-dev/tmp-php.ini
More .INIs  :  
CWD         : /home/rasmus/php-7.0.0-dev
Extra dirs  : 
VALGRIND    : Not used
=====================================================================
Running selected tests.
PASS mysql connect [ext/mysql/tests/001.phpt] 
PASS mysql_fetch_array [ext/mysql/tests/002.phpt] 
PASS mysql_fetch_object [ext/mysql/tests/003.phpt] 
PASS Bug #47438 (mysql_fetch_field ignores zero offset) [ext/mysql/tests/bug47438.phpt] 
PASS Bug #48754 (mysql_close() crash php when no handle specified) [ext/mysql/tests/bug48754.phpt] 
SKIP Bug #51242 (Empty mysql.default_port does not default to 3306 anymore, but 0) [ext/mysql/tests/bug51242.phpt] reason: mysqlnd extension not available
PASS Bug #53649 (mysql_query with "load data" unable to save result set) [ext/mysql/tests/bug53649.phpt] 
SKIP Bug #5547 (mysql_pconnect leaks file descriptors on reconnect) [ext/mysql/tests/bug55473.phpt] reason: mysqlnd only, libmysql does not warning about server gone away
PASS mysql_affected_rows() [ext/mysql/tests/mysql_affected_rows.phpt] 
PASS mysql_client_encoding() [ext/mysql/tests/mysql_client_encoding.phpt] 
PASS mysql_close() [ext/mysql/tests/mysql_close.phpt] 
PASS mysql_connect() [ext/mysql/tests/mysql_connect.phpt] 
PASS Constants exported by ext/mysql [ext/mysql/tests/mysql_constants.phpt] 
SKIP mysql_create_db() [ext/mysql/tests/mysql_create_db.phpt] reason: mysql_create_db() exists only in old versions of the libmysql.
PASS mysql_data_seek() [ext/mysql/tests/mysql_data_seek.phpt] 
PASS mysql_db_name() [ext/mysql/tests/mysql_db_name.phpt] 
PASS mysql_db_query() [ext/mysql/tests/mysql_db_query.phpt] 
PASS Check if deprecated API calls bail out [ext/mysql/tests/mysql_deprecated_api.phpt] 
SKIP mysql_drop_db() [ext/mysql/tests/mysql_drop_db.phpt] reason: function is deprecated and not available
PASS mysql_errno() [ext/mysql/tests/mysql_errno.phpt] 
PASS mysql_error() [ext/mysql/tests/mysql_error.phpt] 
PASS mysql_escape_string() [ext/mysql/tests/mysql_escape_string.phpt] 
PASS mysql_fetch_array() [ext/mysql/tests/mysql_fetch_array.phpt] 
PASS mysql_fetch_assoc() [ext/mysql/tests/mysql_fetch_assoc.phpt] 
PASS mysql_fetch_field() [ext/mysql/tests/mysql_fetch_field.phpt] 
PASS mysql_fetch_lengths() [ext/mysql/tests/mysql_fetch_lengths.phpt] 
PASS mysql_fetch_object() [ext/mysql/tests/mysql_fetch_object.phpt] 
PASS mysql_fetch_row() [ext/mysql/tests/mysql_fetch_row.phpt] 
FAIL mysql_field_flags() [ext/mysql/tests/mysql_field_flags.phpt] 
PASS mysql_field_len() [ext/mysql/tests/mysql_field_len.phpt] 
PASS mysql_field_name() [ext/mysql/tests/mysql_field_name.phpt] 
PASS mysql_field_seek() [ext/mysql/tests/mysql_field_seek.phpt] 
PASS mysql_field_table() [ext/mysql/tests/mysql_field_table.phpt] 
PASS mysql_field_type() [ext/mysql/tests/mysql_field_type.phpt] 
PASS mysql_free_result() [ext/mysql/tests/mysql_free_result.phpt] 
PASS mysql_get_client_info() [ext/mysql/tests/mysql_get_client_info.phpt] 
PASS mysql_get_host_info() [ext/mysql/tests/mysql_get_host_info.phpt] 
PASS mysql_get_proto_info() [ext/mysql/tests/mysql_get_proto_info.phpt] 
PASS mysql_get_server_info() [ext/mysql/tests/mysql_get_server_info.phpt] 
PASS mysql_info() [ext/mysql/tests/mysql_info.phpt] 
PASS mysql_insert_id() [ext/mysql/tests/mysql_insert_id.phpt] 
PASS mysql_list_dbs() [ext/mysql/tests/mysql_list_dbs.phpt] 
PASS mysql_list_fields() [ext/mysql/tests/mysql_list_fields.phpt] 
PASS mysql_list_processes() [ext/mysql/tests/mysql_list_processes.phpt] 
PASS mysql_list_tables() [ext/mysql/tests/mysql_list_tables.phpt] 
PASS mysql_[p]connect() - max_links/max_persistent [ext/mysql/tests/mysql_max_links.phpt] 
PASS mysql_[p]connect() - max_links/max_persistent [ext/mysql/tests/mysql_max_persistent.phpt] 
PASS mysqlnd.net_read_timeout > default_socket_timeout [ext/mysql/tests/mysql_mysqlnd_read_timeout_long.phpt] 
PASS mysql_num_fields() [ext/mysql/tests/mysql_num_fields.phpt] 
PASS mysql_num_rows() [ext/mysql/tests/mysql_num_rows.phpt] 
PASS mysql_pconnect() - disabling feature [ext/mysql/tests/mysql_pconn_disable.phpt] 
PASS mysql_pconnect() - killing persitent connection [ext/mysql/tests/mysql_pconn_kill.phpt] 
PASS Persistent connections and mysql.max_persistent [ext/mysql/tests/mysql_pconn_max_links.phpt] 
PASS mysql_pconnect() - disabling feature [ext/mysql/tests/mysql_pconn_reuse.phpt] 
PASS mysql_pconnect() [ext/mysql/tests/mysql_pconnect.phpt] 
PASS phpinfo() mysql section [ext/mysql/tests/mysql_phpinfo.phpt] 
PASS mysql_ping() [ext/mysql/tests/mysql_ping.phpt] 
PASS mysql_query() [ext/mysql/tests/mysql_query.phpt] 
SKIP LOAD DATA INFILE - open_basedir [ext/mysql/tests/mysql_query_load_data_openbasedir.phpt] reason: mysqlnd only, libmysql does not know about open_basedir restrictions
PASS mysql_real_escape_string() [ext/mysql/tests/mysql_real_escape_string.phpt] 
PASS ReflectionExtension basics to check API [ext/mysql/tests/mysql_reflection_extension.phpt] 
PASS ReflectionFunction to check API [ext/mysql/tests/mysql_reflection_functions.phpt] 
PASS mysql_result() [ext/mysql/tests/mysql_result.phpt] 
PASS mysql_select_db() [ext/mysql/tests/mysql_select_db.phpt] 
SKIP mysql_set_charset() - STUB, function usage not recommended [ext/mysql/tests/mysql_set_charset.phpt] reason: set character set not functional with PHP 6 (fomerly PHP 6 && unicode.semantics=On)
SKIP mysql_[p]connect() - safe_mode [ext/mysql/tests/mysql_sql_safe_mode.phpt] reason: Can't connect to MySQL Server - [1045] Access denied for user 'rasmus'@'localhost' (using password: NO)
PASS mysql_stat() [ext/mysql/tests/mysql_stat.phpt] 
PASS mysql_tablename() [ext/mysql/tests/mysql_tablename.phpt] 
PASS mysql_thread_id() [ext/mysql/tests/mysql_thread_id.phpt] 
PASS mysql.trace_mode=1 [ext/mysql/tests/mysql_trace_mode.phpt] 
PASS mysql_unbuffered_query() [ext/mysql/tests/mysql_unbuffered_query.phpt] 
=====================================================================
Number of tests :   71                64
Tests skipped   :    7 (  9.9%) --------
Tests warned    :    0 (  0.0%) (  0.0%)
Tests failed    :    1 (  1.4%) (  1.6%)
Expected fail   :    0 (  0.0%) (  0.0%)
Tests passed    :   63 ( 88.7%) ( 98.4%)
---------------------------------------------------------------------
Time taken      :   12 seconds
=====================================================================

=====================================================================
FAILED TEST SUMMARY
---------------------------------------------------------------------
mysql_field_flags() [ext/mysql/tests/mysql_field_flags.phpt]
=====================================================================
```
Failed test is not PHP7-specific