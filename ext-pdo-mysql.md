```
=====================================================================
PHP         : /home/rasmus/php-src/sapi/cli/php 
PHP_SAPI    : cli
PHP_VERSION : 7.0.0-dev
ZEND_VERSION: 3.0.0-dev
PHP_OS      : Linux - Linux debian 3.2.0-4-amd64 #1 SMP Debian 3.2.65-1+deb7u2 x86_64
INI actual  : /home/rasmus/php-src/tmp-php.ini
More .INIs  :  
CWD         : /home/rasmus/php-src
Extra dirs  : 
VALGRIND    : Not used
=====================================================================
Running selected tests.
PASS Bug #41125 (PDO mysql + quote() + prepare() can result in seg fault) [ext/pdo_mysql/tests/bug41125.phpt] 
PASS Bug #44327 (PDORow::queryString property & numeric offsets / Crash) [ext/pdo_mysql/tests/bug44327.phpt] 
PASS Bug #46292 (PDO::setFetchMode() shouldn't requires the 2nd arg when using FETCH_CLASSTYPE) [ext/pdo_mysql/tests/bug46292.phpt] 
PASS Bug #44327 (PDORow::queryString property & numeric offsets / Crash) [ext/pdo_mysql/tests/bug53551.phpt] 
PASS PDO MySQL Bug #53782 (foreach throws irrelevant exception) [ext/pdo_mysql/tests/bug53782.phpt] 
PASS Bug #54929 (Parse error with single quote in sql comment (pdo-mysql)) [ext/pdo_mysql/tests/bug54929.phpt] 
PASS Bug #63176 (Segmentation fault when instantiate 2 persistent PDO to the same db server) [ext/pdo_mysql/tests/bug63176.phpt] 
PASS Bug #66141 (mysqlnd quote function is wrong with NO_BACKSLASH_ESCAPES after failed query) [ext/pdo_mysql/tests/bug66141.phpt] 
PASS PDO MySQL Bug #38671 (PDO#getAttribute() cannot be called with platform-specific attribute names) [ext/pdo_mysql/tests/bug68371.phpt] 
PASS PDO MySQL Bug #33689 (query() execute() and fetch() return false on valid select queries) [ext/pdo_mysql/tests/bug_33689.phpt] 
PASS PDO MySQL Bug #37445 (Premature stmt object destruction) [ext/pdo_mysql/tests/bug_37445.phpt] 
PASS PDO MySQL Bug #39483 (Problem with handling of \ char in prepared statements) [ext/pdo_mysql/tests/bug_39483.phpt] 
XFAIL Bug #39858 (Lost connection to MySQL server during query by a repeated call stored proced) [ext/pdo_mysql/tests/bug_39858.phpt]   XFAIL REASON: nextRowset() problem with stored proc & emulation mode & mysqlnd
SKIP Bug #41125 (PDO mysql + quote() + prepare() can result in segfault) [ext/pdo_mysql/tests/bug_41125.phpt] reason: 56506
PASS PDO MySQL Bug #41698 (float parameters truncated to integer in prepared statements) [ext/pdo_mysql/tests/bug_41698.phpt] 
XFAIL PDO MySQL Bug #41997 (stored procedure call returning single rowset blocks future queries) [ext/pdo_mysql/tests/bug_41997.phpt]   XFAIL REASON: nextRowset() problem with stored proc & emulation mode & mysqlnd
PASS Bug #42499 (Multi-statement execution via PDO::exec() makes connection unusable) [ext/pdo_mysql/tests/bug_42499.phpt] 
PASS Bug #43371 (Memory errors in PDO constructor) [ext/pdo_mysql/tests/bug_43371.phpt] 
PASS Bug #44454 (Unexpected exception thrown in foreach() statement) [ext/pdo_mysql/tests/bug_44454.phpt] 
PASS Bug #44707 (The MySQL PDO driver resets variable content after bindParam on tinyint field) [ext/pdo_mysql/tests/bug_44707.phpt] 
PASS Bug #45120 (PDOStatement->execute() returns true then false for same statement) [ext/pdo_mysql/tests/bug_45120.phpt] 
PASS Bug #50323 (No ability to connect to database named 't;', no chance to escape semicolon) [ext/pdo_mysql/tests/bug_50323.phpt] 
PASS Bug #51670 (getColumnMeta causes segfault when re-executing query after calling nextRowset) [ext/pdo_mysql/tests/bug_51670.phpt] 
PASS PDO MySQL Bug #61207 (PDO::nextRowset() after a multi-statement query doesn't always work) [ext/pdo_mysql/tests/bug_61207.phpt] 
PASS Bug #61411 (PDO Segfaults with PERSISTENT == TRUE && EMULATE_PREPARES == FALSE) [ext/pdo_mysql/tests/bug_61411.phpt] 
PASS Bug #61755 (A parsing bug in the prepared statements can lead to access violations) [ext/pdo_mysql/tests/bug_61755.phpt] 
PASS PDO MySQL PECL bug #1295 (http://pecl.php.net/bugs/bug.php?id=12925) [ext/pdo_mysql/tests/bug_pecl_12925.phpt] 
XFAIL PECL Bug #7976 (Calling stored procedure several times) [ext/pdo_mysql/tests/bug_pecl_7976.phpt]   XFAIL REASON: Works with mysqlnd. It is not supported by libmysql. For libmysql is good enough to see no crash.
REDIRECT /home/rasmus/php-src/ext/pdo/tests (MySQL [ext/pdo_mysql/tests/common.phpt]) begin
PASS MySQL Bug #47769 (Strange extends PDO) [ext/pdo_mysql/tests/bug47769.phpt] 
PASS MySQL Bug #61292 (Segfault while calling a method on an overloaded PDO object) [ext/pdo_mysql/tests/bug61292.phpt] 
PASS MySQL Bug #65946 (pdo_sql_parser.c permanently converts values bound to strings) [ext/pdo_mysql/tests/bug65946.phpt] 
PASS MySQL PDO Common: Bug #34630 (inserting streams as LOBs) [ext/pdo_mysql/tests/bug_34630.phpt] 
PASS MySQL PDO Common: Bug #34687 (query doesn't return error information) [ext/pdo_mysql/tests/bug_34687.phpt] 
PASS MySQL PDO Common: Bug #35671 (binding by name breakage) [ext/pdo_mysql/tests/bug_35671.phpt] 
PASS MySQL PDO Common: Bug #36428 (Incorrect error message for PDO::fetchAll()) [ext/pdo_mysql/tests/bug_36428.phpt] 
PASS MySQL PDO Common: Bug #36798 (Error parsing named parameters with queries containing high-ascii chars) [ext/pdo_mysql/tests/bug_36798.phpt] 
PASS MySQL PDO Common: Bug #38253 (PDO produces segfault with default fetch mode) [ext/pdo_mysql/tests/bug_38253.phpt] 
PASS MySQL PDO Common: Bug #38394 (Prepared statement error stops subsequent statements) [ext/pdo_mysql/tests/bug_38394.phpt] 
PASS MySQL PDO Common: Bug #39398 (Booleans are not automatically translated to integers) [ext/pdo_mysql/tests/bug_39398.phpt] 
PASS MySQL PDO Common: Bug #39656 (Crash when calling fetch() on a PDO statement object after closeCursor()) [ext/pdo_mysql/tests/bug_39656.phpt] 
PASS MySQL PDO Common: Bug #40285 (The prepare parser goes into an infinite loop on ': or ":) [ext/pdo_mysql/tests/bug_40285.phpt] 
PASS MySQL PDO Common: Bug #42917 (PDO::FETCH_KEY_PAIR doesn't work with setFetchMode) [ext/pdo_mysql/tests/bug_42917.phpt] 
PASS MySQL PDO Common: Bug #43130 (Bound parameters cannot have - in their name) [ext/pdo_mysql/tests/bug_43130.phpt] 
PASS MySQL PDO Common: Bug #43139 (PDO ignore ATTR_DEFAULT_FETCH_MODE in some cases with fetchAll()) [ext/pdo_mysql/tests/bug_43139.phpt] 
PASS MySQL PDO Common: Bug #43663 (__call on classes derived from PDO) [ext/pdo_mysql/tests/bug_43663.phpt] 
PASS MySQL Bug #44159 (Crash: $pdo->setAttribute(PDO::STATEMENT_ATTR_CLASS, NULL)) [ext/pdo_mysql/tests/bug_44159.phpt] 
PASS MySQL PDO Common: Bug #44173 (PDO->query() parameter parsing/checking needs an update) [ext/pdo_mysql/tests/bug_44173.phpt] 
PASS MySQL PDO Common: Bug #44409 (PDO::FETCH_SERIALIZE calls __construct()) [ext/pdo_mysql/tests/bug_44409.phpt] 
SKIP MySQL PDO Common: Bug #44861 (scrollable cursor don't work with pgsql) [ext/pdo_mysql/tests/bug_44861.phpt] reason: Scrollable cursors not supported
PASS MySQL PDO Common: Bug #50458 (PDO::FETCH_FUNC fails with Closures) [ext/pdo_mysql/tests/bug_50458.phpt] 
PASS MySQL PDO Common: PDO::FETCH_ASSOC [ext/pdo_mysql/tests/pdo_001.phpt] 
PASS MySQL PDO Common: PDO::FETCH_NUM [ext/pdo_mysql/tests/pdo_002.phpt] 
PASS MySQL PDO Common: PDO::FETCH_BOTH [ext/pdo_mysql/tests/pdo_003.phpt] 
PASS MySQL PDO Common: PDO::FETCH_OBJ [ext/pdo_mysql/tests/pdo_004.phpt] 
PASS MySQL PDO Common: PDO::FETCH_CLASS [ext/pdo_mysql/tests/pdo_005.phpt] 
PASS MySQL PDO Common: PDO::FETCH_GROUP [ext/pdo_mysql/tests/pdo_006.phpt] 
PASS MySQL PDO Common: PDO::FETCH_UNIQUE [ext/pdo_mysql/tests/pdo_007.phpt] 
PASS MySQL PDO Common: PDO::FETCH_UNIQUE conflict [ext/pdo_mysql/tests/pdo_008.phpt] 
PASS MySQL PDO Common: PDO::FETCH_CLASSTYPE [ext/pdo_mysql/tests/pdo_009.phpt] 
PASS MySQL PDO Common: PDO::FETCH_CLASSTYPE and GROUP/UNIQUE [ext/pdo_mysql/tests/pdo_010.phpt] 
PASS MySQL PDO Common: PDO::FETCH_FUNC and statement overloading [ext/pdo_mysql/tests/pdo_011.phpt] 
PASS MySQL PDO Common: PDOStatement::setFetchMode [ext/pdo_mysql/tests/pdo_012.phpt] 
PASS MySQL PDO Common: PDOStatement iterator [ext/pdo_mysql/tests/pdo_013.phpt] 
PASS MySQL PDO Common: PDOStatement SPL iterator [ext/pdo_mysql/tests/pdo_014.phpt] 
PASS MySQL PDO Common: PDO::FETCH_COLUMN [ext/pdo_mysql/tests/pdo_015.phpt] 
PASS MySQL PDO Common: PDO::FETCH_BOUND [ext/pdo_mysql/tests/pdo_016.phpt] 
PASS MySQL PDO Common: PDO::FETCH_BOUND w/o : [ext/pdo_mysql/tests/pdo_016a.phpt] 
PASS MySQL PDO Common: transactions [ext/pdo_mysql/tests/pdo_017.phpt] 
PASS MySQL PDO Common: serializing [ext/pdo_mysql/tests/pdo_018.phpt] 
PASS MySQL PDO Common: fetch() and while() [ext/pdo_mysql/tests/pdo_019.phpt] 
PASS MySQL PDO Common: PDOStatement::columnCount [ext/pdo_mysql/tests/pdo_020.phpt] 
PASS MySQL PDO Common: PDOStatement::execute with parameters [ext/pdo_mysql/tests/pdo_021.phpt] 
SKIP MySQL PDO Common: PDOStatement::getColumnMeta [ext/pdo_mysql/tests/pdo_022.phpt] reason: this feature is not yet finalized, no test makes sense
PASS MySQL PDO Common: extending PDO [ext/pdo_mysql/tests/pdo_023.phpt] 
PASS MySQL PDO Common: assert that bindParam does not modify parameter [ext/pdo_mysql/tests/pdo_024.phpt] 
PASS MySQL PDO Common: PDO::FETCH_INTO [ext/pdo_mysql/tests/pdo_025.phpt] 
PASS MySQL PDO Common: extending PDO (2) [ext/pdo_mysql/tests/pdo_026.phpt] 
PASS MySQL PDO Common: PDO::FETCH_LAZY [ext/pdo_mysql/tests/pdo_027.phpt] 
PASS MySQL PDO Common: bindValue [ext/pdo_mysql/tests/pdo_028.phpt] 
PASS MySQL PDO Common: extending PDO (3) [ext/pdo_mysql/tests/pdo_029.phpt] 
PASS MySQL PDO Common: extending PDO (4) [ext/pdo_mysql/tests/pdo_030.phpt] 
PASS MySQL PDO Common: PDOStatement SPL iterator [ext/pdo_mysql/tests/pdo_031.phpt] 
PASS MySQL PDO Common: PDO::ATTR_CASE [ext/pdo_mysql/tests/pdo_032.phpt] 
PASS MySQL PDO Common: PDO::quote() [ext/pdo_mysql/tests/pdo_033.phpt] 
PASS MySQL PDO Common: PDO::FETCH_KEY_PAIR fetch mode test [ext/pdo_mysql/tests/pdo_034.phpt] 
PASS MySQL PDO Common: PDORow + get_parent_class() [ext/pdo_mysql/tests/pdo_035.phpt] 
PASS MySQL Testing PDORow and PDOStatement instances with Reflection [ext/pdo_mysql/tests/pdo_036.phpt] 
PASS MySQL Crash when calling a method of a class that inherits PDOStatement [ext/pdo_mysql/tests/pdo_037.phpt] 
PASS MySQL Trying instantiate a PDORow object manually [ext/pdo_mysql/tests/pdorow.phpt] 
PASS MySQL PDO Common: PECL Bug #5217 (serialize/unserialze safety) [ext/pdo_mysql/tests/pecl_bug_5217.phpt] 
PASS MySQL PDO Common: PECL Bug #5772 (PDO::FETCH_FUNC breaks on mixed case func name) [ext/pdo_mysql/tests/pecl_bug_5772.phpt] 
PASS MySQL PDO Common: PECL Bug #5809 (PDOStatement::execute(array()) changes param) [ext/pdo_mysql/tests/pecl_bug_5809.phpt] 
REDIRECT /home/rasmus/php-src/ext/pdo/tests (MySQL [ext/pdo_mysql/tests/common.phpt]) done
PASS PDO MySQL auto_increment / last insert id [ext/pdo_mysql/tests/last_insert_id.phpt] 
PASS MySQL PDO->__construct() - Generic + DSN [ext/pdo_mysql/tests/pdo_mysql___construct.phpt] 
SKIP MySQL PDO->__construct() - URI [ext/pdo_mysql/tests/pdo_mysql___construct_ini.phpt] reason: Fix test to run in other environments as well!
PASS MySQL PDO->__construct(), options [ext/pdo_mysql/tests/pdo_mysql___construct_options.phpt] 
SKIP MySQL PDO->__construct(), libmysql only options [ext/pdo_mysql/tests/pdo_mysql___construct_options_libmysql.phpt] reason: libmysql only options
PASS MySQL PDO->__construct() - URI [ext/pdo_mysql/tests/pdo_mysql___construct_uri.phpt] 
PASS PDO::ATTR_AUTOCOMMIT [ext/pdo_mysql/tests/pdo_mysql_attr_autocommit.phpt] 
PASS PDO::ATTR_CASE [ext/pdo_mysql/tests/pdo_mysql_attr_case.phpt] 
PASS PDO::ATTR_CLIENT_VERSION [ext/pdo_mysql/tests/pdo_mysql_attr_client_version.phpt] 
PASS PDO::ATTR_CONNECTION_STATUS [ext/pdo_mysql/tests/pdo_mysql_attr_connection_status.phpt] 
PASS PDO::ATTR_DRIVER_NAME [ext/pdo_mysql/tests/pdo_mysql_attr_driver_name.phpt] 
PASS PDO::ATTR_ERRMODE [ext/pdo_mysql/tests/pdo_mysql_attr_errmode.phpt] 
PASS PDO::ATTR_FETCH_TABLE_NAMES [ext/pdo_mysql/tests/pdo_mysql_attr_fetch_table_names.phpt] 
PASS PDO::MYSQL_ATTR_INIT_COMMAND [ext/pdo_mysql/tests/pdo_mysql_attr_init_command.phpt] 
SKIP MySQL PDO->__construct(), PDO::MYSQL_ATTR_MAX_BUFFER_SIZE [ext/pdo_mysql/tests/pdo_mysql_attr_max_buffer_size.phpt] reason: PDO::MYSQL_ATTR_MAX_BUFFER_SIZE not supported with mysqlnd
PASS PDO::MYSQL_ATTR_MULTI_STATEMENTS [ext/pdo_mysql/tests/pdo_mysql_attr_multi_statements.phpt] 
PASS PDO::ATTR_ORACLE_NULLS [ext/pdo_mysql/tests/pdo_mysql_attr_oracle_nulls.phpt] 
PASS PDO::ATTR_PREFETCH [ext/pdo_mysql/tests/pdo_mysql_attr_prefetch.phpt] 
PASS PDO::ATTR_SERVER_INFO [ext/pdo_mysql/tests/pdo_mysql_attr_server_info.phpt] 
PASS PDO::ATTR_SERVER_VERSION [ext/pdo_mysql/tests/pdo_mysql_attr_server_version.phpt] 
PASS PDO::ATTR_STATEMENT_CLASS [ext/pdo_mysql/tests/pdo_mysql_attr_statement_class.phpt] 
PASS PDO->beginTransaction() [ext/pdo_mysql/tests/pdo_mysql_begintransaction.phpt] 
SKIP MySQL PDO->exec(), BIT columns - remove after fix! [ext/pdo_mysql/tests/pdo_mysql_bit.phpt] reason: Known bug - mysqlnd handles BIT incorrectly!
PASS PDO MySQL specific class constants [ext/pdo_mysql/tests/pdo_mysql_class_constants.phpt] 
PASS MySQL PDO->commit() [ext/pdo_mysql/tests/pdo_mysql_commit.phpt] 
PASS PDO_MYSQL: Defining a connection charset in the DSN [ext/pdo_mysql/tests/pdo_mysql_connect_charset.phpt] 
PASS MySQL PDO->errorCode() [ext/pdo_mysql/tests/pdo_mysql_errorcode.phpt] 
PASS MySQL PDO->errorInfo() [ext/pdo_mysql/tests/pdo_mysql_errorinfo.phpt] 
FAIL MySQL PDO->exec(), affected rows [ext/pdo_mysql/tests/pdo_mysql_exec.phpt] 
PASS MySQL PDO->exec(), affected rows [ext/pdo_mysql/tests/pdo_mysql_exec_ddl.phpt] 
PASS MySQL PDO->exec(), affected rows [ext/pdo_mysql/tests/pdo_mysql_exec_load_data.phpt] 
PASS MySQL PDO->exec(), SELECT [ext/pdo_mysql/tests/pdo_mysql_exec_select.phpt] 
PASS MySQL PDOStatement->fetch() [ext/pdo_mysql/tests/pdo_mysql_fetch_both.phpt] 
PASS MySQL PDO->getAttribute() [ext/pdo_mysql/tests/pdo_mysql_get_attribute.phpt] 
PASS MySQL PDO class interface [ext/pdo_mysql/tests/pdo_mysql_interface.phpt] 
PASS MySQL PDO->lastInsertId() [ext/pdo_mysql/tests/pdo_mysql_last_insert_id.phpt] 
PASS MySQL PDOStatement->nextRowSet() with PDO::MYSQL_ATTR_MULTI_STATEMENTS either true or false [ext/pdo_mysql/tests/pdo_mysql_multi_stmt_nextrowset.phpt] 
PASS MySQL PDO->__construct(), PDO::ATTR_PERSISTENT [ext/pdo_mysql/tests/pdo_mysql_pconnect.phpt] 
PASS MySQL PDO phpinfo() output [ext/pdo_mysql/tests/pdo_mysql_phpinfo.phpt] 
WARN MySQL PDO->prepare(), emulated PS [ext/pdo_mysql/tests/pdo_mysql_prepare_emulated.phpt]  (warn: XFAIL section but test passes)
PASS MySQL PDO->prepare(), emulated PS, anonymous placeholder [ext/pdo_mysql/tests/pdo_mysql_prepare_emulated_anonymous.phpt] 
PASS MySQL PDO->prepare(), emulated PS, anonymous placeholder [ext/pdo_mysql/tests/pdo_mysql_prepare_emulated_placeholder_everywhere.phpt] 
PASS MySQL PDO->prepare() and 1295 (ER_UNSUPPORTED_PS) [ext/pdo_mysql/tests/pdo_mysql_prepare_load_data.phpt] 
PASS Bug #41876 (bindParam() and bindValue() do not work with MySQL MATCH () AGAINST ()) [ext/pdo_mysql/tests/pdo_mysql_prepare_match_against.phpt] 
PASS MySQL PDO->prepare(), native PS [ext/pdo_mysql/tests/pdo_mysql_prepare_native.phpt] 
PASS MySQL PDO->prepare(), native PS, clear line after error [ext/pdo_mysql/tests/pdo_mysql_prepare_native_clear_error.phpt] 
PASS MySQL PDO->prepare(), native PS, named placeholder [ext/pdo_mysql/tests/pdo_mysql_prepare_native_column.phpt] 
PASS MySQL PDO->prepare(), native PS, named placeholder II [ext/pdo_mysql/tests/pdo_mysql_prepare_native_dup_named_placeholder.phpt] 
PASS MySQL PDO->prepare(), native PS, mixed, wired style [ext/pdo_mysql/tests/pdo_mysql_prepare_native_mixed_style.phpt] 
PASS MySQL PDO->prepare(), native PS, named placeholder [ext/pdo_mysql/tests/pdo_mysql_prepare_native_named_placeholder.phpt] 
PASS MySQL PDO->prepare(),native PS, anonymous placeholder [ext/pdo_mysql/tests/pdo_mysql_prepare_native_placeholder_everywhere.phpt] 
PASS PDO::rollBack() [ext/pdo_mysql/tests/pdo_mysql_rollback.phpt] 
PASS MySQL PDOStatement->bindColumn() [ext/pdo_mysql/tests/pdo_mysql_stmt_bindcolumn.phpt] 
PASS MySQL PDOStatement->bindParam() [ext/pdo_mysql/tests/pdo_mysql_stmt_bindparam.phpt] 
PASS MySQL PDOStatement->bindParam() - SQL column types [ext/pdo_mysql/tests/pdo_mysql_stmt_bindparam_types.phpt] 
PASS MySQL PDOStatement->bindValue() [ext/pdo_mysql/tests/pdo_mysql_stmt_bindvalue.phpt] 
PASS MySQL PDOStatement - inserting BLOB from stream [ext/pdo_mysql/tests/pdo_mysql_stmt_blobfromsteam.phpt] 
PASS MySQL Prepared Statements and BLOBs [ext/pdo_mysql/tests/pdo_mysql_stmt_blobs.phpt] 
PASS MySQL PDOStatement->closeCursor() [ext/pdo_mysql/tests/pdo_mysql_stmt_closecursor.phpt] 
PASS MySQL PDOStatement->closeCursor() [ext/pdo_mysql/tests/pdo_mysql_stmt_closecursor_empty.phpt] 
PASS MySQL PDOStatement->columnCount() [ext/pdo_mysql/tests/pdo_mysql_stmt_columncount.phpt] 
PASS MySQL PDOStatement->errorCode(); [ext/pdo_mysql/tests/pdo_mysql_stmt_errorcode.phpt] 
PASS MySQL PDOStatement->errorInfo(); [ext/pdo_mysql/tests/pdo_mysql_stmt_errorinfo.phpt] 
PASS MySQL PDOStatement->execute()/fetch(), Non-SELECT [ext/pdo_mysql/tests/pdo_mysql_stmt_fetch_non_select.phpt] 
PASS MySQL PDOStatement->fetch(), PDO::FETCH_SERIALIZE [ext/pdo_mysql/tests/pdo_mysql_stmt_fetch_serialize.phpt] 
PASS MySQL PDOStatement->fetch(), PDO::FETCH_SERIALIZE [ext/pdo_mysql/tests/pdo_mysql_stmt_fetch_serialize_simple.phpt] 
PASS MySQL PDO: PDOStatement->fetchObject() [ext/pdo_mysql/tests/pdo_mysql_stmt_fetchobject.phpt] 
FAIL MySQL: PDOStatement->getColumnMeta() [ext/pdo_mysql/tests/pdo_mysql_stmt_getcolumnmeta.phpt] 
PASS PDOStatements and multi query [ext/pdo_mysql/tests/pdo_mysql_stmt_multiquery.phpt] 
XFAIL MySQL PDOStatement->nextRowSet() [ext/pdo_mysql/tests/pdo_mysql_stmt_nextrowset.phpt]   XFAIL REASON: nextRowset() problem with stored proc & emulation mode & mysqlnd
PASS MySQL PDOStatement->rowCount() @ SELECT [ext/pdo_mysql/tests/pdo_mysql_stmt_rowcount.phpt] 
SKIP MySQL PDO:query() vs. PDO::prepare() and MySQL error 2050 [ext/pdo_mysql/tests/pdo_mysql_stmt_unbuffered_2050.phpt] reason: libmysql only test
XFAIL MySQL Prepared Statements and different column counts [ext/pdo_mysql/tests/pdo_mysql_stmt_variable_columncount.phpt]   XFAIL REASON: nextRowset() problem with stored proc & emulation mode & mysqlnd
PASS MySQL PDOStatement->execute()/fetch(), Non-SELECT [ext/pdo_mysql/tests/pdo_mysql_subclass.phpt] 
PASS MySQL PDO->exec(), native types wo ZEROFILL [ext/pdo_mysql/tests/pdo_mysql_types.phpt] 
PASS MySQL PDO->exec(), native types - ZEROFILL [ext/pdo_mysql/tests/pdo_mysql_types_zerofill.phpt] 
PASS PDO MySQL PECL Bug #5200 (Describe table gives unexpected result mysql and type enum) [ext/pdo_mysql/tests/pecl_bug_5200.phpt] 
PASS PDO MySQL PECL Bug #5780 (Failure to produce an error when one is expected) [ext/pdo_mysql/tests/pecl_bug_5780.phpt] 
PASS PDO MySQL PECL Bug #5802 (bindParam/bindValue retain the is_null flag) [ext/pdo_mysql/tests/pecl_bug_5802.phpt] 
PASS PDO MySQL SHOW TABLES [ext/pdo_mysql/tests/show_tables.phpt] 
=====================================================================
Number of tests :  172               164
Tests skipped   :    8 (  4.7%) --------
Tests warned    :    1 (  0.6%) (  0.6%)
Tests failed    :    2 (  1.2%) (  1.2%)
Expected fail   :    5 (  2.9%) (  3.0%)
Tests passed    :  156 ( 90.7%) ( 95.1%)
---------------------------------------------------------------------
Time taken      :   14 seconds
=====================================================================

=====================================================================
EXPECTED FAILED TEST SUMMARY
---------------------------------------------------------------------
Bug #39858 (Lost connection to MySQL server during query by a repeated call stored proced) [ext/pdo_mysql/tests/bug_39858.phpt]  XFAIL REASON: nextRowset() problem with stored proc & emulation mode & mysqlnd
PDO MySQL Bug #41997 (stored procedure call returning single rowset blocks future queries) [ext/pdo_mysql/tests/bug_41997.phpt]  XFAIL REASON: nextRowset() problem with stored proc & emulation mode & mysqlnd
PECL Bug #7976 (Calling stored procedure several times) [ext/pdo_mysql/tests/bug_pecl_7976.phpt]  XFAIL REASON: Works with mysqlnd. It is not supported by libmysql. For libmysql is good enough to see no crash.
MySQL PDOStatement->nextRowSet() [ext/pdo_mysql/tests/pdo_mysql_stmt_nextrowset.phpt]  XFAIL REASON: nextRowset() problem with stored proc & emulation mode & mysqlnd
MySQL Prepared Statements and different column counts [ext/pdo_mysql/tests/pdo_mysql_stmt_variable_columncount.phpt]  XFAIL REASON: nextRowset() problem with stored proc & emulation mode & mysqlnd
=====================================================================

=====================================================================
FAILED TEST SUMMARY
---------------------------------------------------------------------
MySQL PDO->exec(), affected rows [ext/pdo_mysql/tests/pdo_mysql_exec.phpt]
MySQL: PDOStatement->getColumnMeta() [ext/pdo_mysql/tests/pdo_mysql_stmt_getcolumnmeta.phpt]
=====================================================================

=====================================================================
WARNED TEST SUMMARY
---------------------------------------------------------------------
MySQL PDO->prepare(), emulated PS [ext/pdo_mysql/tests/pdo_mysql_prepare_emulated.phpt] (warn: XFAIL section but test passes)
=====================================================================
```
Failed tests are not PHP7-specific