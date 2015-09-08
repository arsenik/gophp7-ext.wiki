```
=====================================================================
PHP         : ../../sapi/cli/php 
PHP_SAPI    : cli
PHP_VERSION : 7.0.0RC2
ZEND_VERSION: 3.0.0-dev
PHP_OS      : Linux - Linux handy 4.1.6-1-ARCH #1 SMP PREEMPT Mon Aug 17 08:52:28 CEST 2015 x86_64
INI actual  : /home/sanpi/sources/php/ext/pgsql
More .INIs  :  
CWD         : /home/sanpi/sources/php/ext/pgsql
Extra dirs  : 
VALGRIND    : Not used
=====================================================================
TIME START 2015-09-08 18:32:00
=====================================================================
TEST 1/64 [tests/00version.phpt]
PASS PostgreSQL version [tests/00version.phpt] 
TEST 2/64 [tests/01createdb.phpt]
PASS PostgreSQL create db [tests/01createdb.phpt] 
TEST 3/64 [tests/02connection.phpt]
PASS PostgreSQL connection [tests/02connection.phpt] 
TEST 4/64 [tests/03sync_query.phpt]
PASS PostgreSQL sync query [tests/03sync_query.phpt] 
TEST 5/64 [tests/04async_query.phpt]
PASS PostgreSQL async query [tests/04async_query.phpt] 
TEST 6/64 [tests/05large_object.phpt]
PASS PostgreSQL large object [tests/05large_object.phpt] 
TEST 7/64 [tests/06copy.phpt]
PASS PostgreSQL copy functions [tests/06copy.phpt] 
TEST 8/64 [tests/07optional.phpt]
PASS PostgreSQL optional functions [tests/07optional.phpt] 
TEST 9/64 [tests/08escape.phpt]
PASS PostgreSQL escape functions [tests/08escape.phpt] 
TEST 10/64 [tests/09notice.phpt]
PASS PostgreSQL notice function [tests/09notice.phpt] 
TEST 11/64 [tests/10pg_convert.phpt]
SKIP PostgreSQL pg_convert() [tests/10pg_convert.phpt] reason: libpq or backend >= 9.0
TEST 12/64 [tests/10pg_convert_9.phpt]
PASS PostgreSQL pg_convert() (9.0+) [tests/10pg_convert_9.phpt] 
TEST 13/64 [tests/10pg_convert_json_array.phpt]
PASS PostgreSQL pg_convert() and JSON/Array [tests/10pg_convert_json_array.phpt] 
TEST 14/64 [tests/11pg_meta_data.phpt]
PASS PostgreSQL pg_metadata() [tests/11pg_meta_data.phpt] 
TEST 15/64 [tests/12pg_insert.phpt]
SKIP PostgreSQL pg_insert() [tests/12pg_insert.phpt] reason: libpq or backend >= 9.0
TEST 16/64 [tests/12pg_insert_9.phpt]
PASS PostgreSQL pg_insert() (9.0+) [tests/12pg_insert_9.phpt] 
TEST 17/64 [tests/13pg_select.phpt]
SKIP PostgreSQL pg_select() [tests/13pg_select.phpt] reason: Server version 9.4.4 is >= 8.5dev
TEST 18/64 [tests/13pg_select_9.phpt]
PASS PostgreSQL pg_select() (9.0+) [tests/13pg_select_9.phpt] 
TEST 19/64 [tests/14pg_update.phpt]
SKIP PostgreSQL pg_update() [tests/14pg_update.phpt] reason: libpq or backend >= 9.0
TEST 20/64 [tests/14pg_update_9.phpt]
PASS PostgreSQL pg_update() (9.0+) [tests/14pg_update_9.phpt] 
TEST 21/64 [tests/15pg_delete.phpt]
PASS PostgreSQL pg_delete() [tests/15pg_delete.phpt] 
TEST 22/64 [tests/16pg_result_status.phpt]
PASS PostgreSQL pg_result_status() [tests/16pg_result_status.phpt] 
TEST 23/64 [tests/17result.phpt]
PASS PostgreSQL pg_fetch_*() functions [tests/17result.phpt] 
TEST 24/64 [tests/18pg_escape_bytea_before.phpt]
PASS PostgreSQL pg_escape_bytea() functions (before connection) [tests/18pg_escape_bytea_before.phpt] 
TEST 25/64 [tests/18pg_escape_bytea_esc.phpt]
PASS PostgreSQL pg_escape_bytea() functions (escape format) [tests/18pg_escape_bytea_esc.phpt] 
TEST 26/64 [tests/18pg_escape_bytea_hex.phpt]
PASS PostgreSQL pg_escape_bytea() functions (hex format) [tests/18pg_escape_bytea_hex.phpt] 
TEST 27/64 [tests/19pg_ping.phpt]
PASS PostgreSQL pg_ping() functions [tests/19pg_ping.phpt] 
TEST 28/64 [tests/20pg_get_pid.phpt]
PASS PostgreSQL pg_get_pid() functions [tests/20pg_get_pid.phpt] 
TEST 29/64 [tests/21pg_get_notify.phpt]
PASS PostgreSQL pg_get_notify() functions [tests/21pg_get_notify.phpt] 
TEST 30/64 [tests/22pg_fetch_object.phpt]
PASS PostgreSQL pg_fetch_object() [tests/22pg_fetch_object.phpt] 
TEST 31/64 [tests/23sync_query_params.phpt]
PASS PostgreSQL sync query params [tests/23sync_query_params.phpt] 
TEST 32/64 [tests/24sync_query_prepared.phpt]
PASS PostgreSQL sync prepared queries [tests/24sync_query_prepared.phpt] 
TEST 33/64 [tests/25async_query_params.phpt]
PASS PostgreSQL async query params [tests/25async_query_params.phpt] 
TEST 34/64 [tests/26async_query_prepared.phpt]
PASS PostgreSQL async prepared queries [tests/26async_query_prepared.phpt] 
TEST 35/64 [tests/27large_object_oid.phpt]
PASS PostgreSQL create large object with given oid [tests/27large_object_oid.phpt] 
TEST 36/64 [tests/28large_object_import_oid.phpt]
PASS PostgreSQL import large object with given oid [tests/28large_object_import_oid.phpt] 
TEST 37/64 [tests/29nb_async_connect.phpt]
PASS PostgreSQL non-blocking async connect [tests/29nb_async_connect.phpt] 
TEST 38/64 [tests/30nb_async_query_params.phpt]
PASS PostgreSQL non-blocking async query params [tests/30nb_async_query_params.phpt] 
TEST 39/64 [tests/31nb_async_query_prepared.phpt]
PASS PostgreSQL non-blocking async prepared queries [tests/31nb_async_query_prepared.phpt] 
TEST 40/64 [tests/32nb_async_query.phpt]
PASS PostgreSQL non-blocking async queries [tests/32nb_async_query.phpt] 
TEST 41/64 [tests/80_bug14383.phpt]
SKIP Bug #14383 (8.0+) (using postgres with DBA causes DBA not to be able to find any keys) [tests/80_bug14383.phpt] reason: dba extension not available
TEST 42/64 [tests/80_bug24499.phpt]
PASS Bug #24499 (Notice: Undefined property: stdClass::) [tests/80_bug24499.phpt] 
TEST 43/64 [tests/80_bug27597.phpt]
PASS Bug #27597 (pg_fetch_array not returning false) [tests/80_bug27597.phpt] 
TEST 44/64 [tests/80_bug32223.phpt]
PASS Bug #32223 (weird behaviour of pg_last_notice) [tests/80_bug32223.phpt] 
TEST 45/64 [tests/80_bug32223b.phpt]
PASS Bug #32223 (weird behaviour of pg_last_notice using define) [tests/80_bug32223b.phpt] 
TEST 46/64 [tests/80_bug36625.phpt]
PASS Bug #36625 (8.0+) (pg_trace() does not work) [tests/80_bug36625.phpt] 
TEST 47/64 [tests/80_bug39971.phpt]
PASS Bug #39971 (8.0+) (pg_insert/pg_update do not allow now() to be used for timestamp fields) [tests/80_bug39971.phpt] 
TEST 48/64 [tests/80_bug42783.phpt]
PASS Bug #42783 (pg_insert() does not support an empty value array) [tests/80_bug42783.phpt] 
TEST 49/64 [tests/98old_api.phpt]
PASS PostgreSQL old api [tests/98old_api.phpt] 
TEST 50/64 [tests/9999dropdb.phpt]
PASS PostgreSQL drop db [tests/9999dropdb.phpt] 
TEST 51/64 [tests/bug37100.phpt]
SKIP Bug #37100 (data is returned truncated with BINARY CURSOR) [tests/bug37100.phpt] reason: libpq or backend >= 9.0
TEST 52/64 [tests/bug37100_9.phpt]
PASS Bug #37100 (data is returned truncated with BINARY CURSOR) (9.0+) [tests/bug37100_9.phpt] 
TEST 53/64 [tests/bug46408.phpt]
SKIP Bug #46408 (Locale number format settings can cause pg_query_params to break with numerics) [tests/bug46408.phpt] reason: Locale hr_HR.utf-8 not present
TEST 54/64 [tests/bug47199.phpt]
PASS Bug #47199 (pg_delete fails on NULL) [tests/bug47199.phpt] 
TEST 55/64 [tests/bug60244.phpt]
PASS Bug #60244 (pg_fetch_* functions do not validate that row param is >0) [tests/bug60244.phpt] 
TEST 56/64 [tests/bug64609.phpt]
PASS Bug #64609 (pg_convert enum type support) [tests/bug64609.phpt] 
TEST 57/64 [tests/bug65119.phpt]
PASS Bug #65119 (pg_copy_from() modifies input array variable) [tests/bug65119.phpt] 
TEST 58/64 [tests/bug68638.phpt]
PASS Bug #68638 pg_update() fails to store infinite values [tests/bug68638.phpt] 
TEST 59/64 [tests/pg_delete_001.phpt]
PASS PostgreSQL pg_delete() - basic test using schema [tests/pg_delete_001.phpt] 
TEST 60/64 [tests/pg_insert_001.phpt]
PASS PostgreSQL pg_select() - basic test using schema [tests/pg_insert_001.phpt] 
TEST 61/64 [tests/pg_insert_002.phpt]
PASS PostgreSQL pg_insert() - test for CVE-2015-1532 [tests/pg_insert_002.phpt] 
TEST 62/64 [tests/pg_meta_data_001.phpt]
PASS PostgreSQL pg_meta_data() - basic test using schema [tests/pg_meta_data_001.phpt] 
TEST 63/64 [tests/pg_select_001.phpt]
PASS PostgreSQL pg_select() - basic test using schema [tests/pg_select_001.phpt] 
TEST 64/64 [tests/pg_update_001.phpt]
PASS PostgreSQL pg_update() - basic test using schema [tests/pg_update_001.phpt] 
=====================================================================
TIME END 2015-09-08 18:32:03

=====================================================================
TEST RESULT SUMMARY
---------------------------------------------------------------------
Exts skipped    :    0
Exts tested     :   26
---------------------------------------------------------------------

Number of tests :   64                57
Tests skipped   :    7 ( 10.9%) --------
Tests warned    :    0 (  0.0%) (  0.0%)
Tests failed    :    0 (  0.0%) (  0.0%)
Expected fail   :    0 (  0.0%) (  0.0%)
Tests passed    :   57 ( 89.1%) (100.0%)
---------------------------------------------------------------------
Time taken      :    3 seconds
=====================================================================
```