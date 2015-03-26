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
PASS PDO SQLite Bug #33841 (rowCount() does not work on prepared statements) [ext/pdo_sqlite/tests/bug33841.phpt] 
PASS Bug #35336 (crash on PDO::FETCH_CLASS + __set()) [ext/pdo_sqlite/tests/bug35336.phpt] 
PASS Bug #43831 ($this gets mangled when extending PDO with persistent connection) [ext/pdo_sqlite/tests/bug43831.phpt] 
PASS Bug #44327.2 (PDORow::queryString property & numeric offsets / Crash) [ext/pdo_sqlite/tests/bug44327_2.phpt] 
PASS Bug #44327.3 (PDORow::queryString property & numeric offsets / Crash) [ext/pdo_sqlite/tests/bug44327_3.phpt] 
PASS Bug #46139 (PDOStatement->setFetchMode() forgets FETCH_PROPS_LATE) [ext/pdo_sqlite/tests/bug46139.phpt] 
PASS Bug #46542 Extending PDO class with a __call() function [ext/pdo_sqlite/tests/bug46542.phpt] 
PASS Bug #48773 (Incorrect error when setting PDO::ATTR_STATEMENT_CLASS with ctor_args) [ext/pdo_sqlite/tests/bug48773.phpt] 
PASS Bug #50728 (All PDOExceptions hardcode 'code' property to 0) [ext/pdo_sqlite/tests/bug50728.phpt] 
PASS Bug #52487 (PDO::FETCH_INTO leaks memory) [ext/pdo_sqlite/tests/bug52487.phpt] 
PASS Bug #60104 (Segmentation Fault in pdo_sqlite when using sqliteCreateFunction()) [ext/pdo_sqlite/tests/bug60104.phpt] 
PASS Bug #66033 (Segmentation Fault when constructor of PDO statement throws an exception) [ext/pdo_sqlite/tests/bug66033.phpt] 
PASS PDO SQLite Feature Request #42589 (getColumnMeta() should also return table name) [ext/pdo_sqlite/tests/bug_42589.phpt] 
SKIP Bug #63916 PDO::PARAM_INT casts to 32bit int internally even on 64bit builds in pdo_sqlite [ext/pdo_sqlite/tests/bug_63916-2.phpt] 
PASS Bug #63916 PDO::PARAM_INT casts to 32bit int internally even on 64bit builds in pdo_sqlite [ext/pdo_sqlite/tests/bug_63916.phpt] 
REDIRECT ext/pdo/tests (SQLite [ext/pdo_sqlite/tests/common.phpt]) begin
PASS SQLite Bug #47769 (Strange extends PDO) [ext/pdo_sqlite/tests/bug47769.phpt] 
PASS SQLite Bug #61292 (Segfault while calling a method on an overloaded PDO object) [ext/pdo_sqlite/tests/bug61292.phpt] 
PASS SQLite Bug #65946 (pdo_sql_parser.c permanently converts values bound to strings) [ext/pdo_sqlite/tests/bug65946.phpt] 
PASS SQLite PDO Common: Bug #34630 (inserting streams as LOBs) [ext/pdo_sqlite/tests/bug_34630.phpt] 
PASS SQLite PDO Common: Bug #34687 (query doesn't return error information) [ext/pdo_sqlite/tests/bug_34687.phpt] 
PASS SQLite PDO Common: Bug #35671 (binding by name breakage) [ext/pdo_sqlite/tests/bug_35671.phpt] 
PASS SQLite PDO Common: Bug #36428 (Incorrect error message for PDO::fetchAll()) [ext/pdo_sqlite/tests/bug_36428.phpt] 
PASS SQLite PDO Common: Bug #36798 (Error parsing named parameters with queries containing high-ascii chars) [ext/pdo_sqlite/tests/bug_36798.phpt] 
PASS SQLite PDO Common: Bug #38253 (PDO produces segfault with default fetch mode) [ext/pdo_sqlite/tests/bug_38253.phpt] 
PASS SQLite PDO Common: Bug #38394 (Prepared statement error stops subsequent statements) [ext/pdo_sqlite/tests/bug_38394.phpt] 
PASS SQLite PDO Common: Bug #39398 (Booleans are not automatically translated to integers) [ext/pdo_sqlite/tests/bug_39398.phpt] 
PASS SQLite PDO Common: Bug #39656 (Crash when calling fetch() on a PDO statement object after closeCursor()) [ext/pdo_sqlite/tests/bug_39656.phpt] 
PASS SQLite PDO Common: Bug #40285 (The prepare parser goes into an infinite loop on ': or ":) [ext/pdo_sqlite/tests/bug_40285.phpt] 
PASS SQLite PDO Common: Bug #42917 (PDO::FETCH_KEY_PAIR doesn't work with setFetchMode) [ext/pdo_sqlite/tests/bug_42917.phpt] 
SKIP SQLite PDO Common: Bug #43130 (Bound parameters cannot have - in their name) [ext/pdo_sqlite/tests/bug_43130.phpt] reason: not relevant for sqlite driver
PASS SQLite PDO Common: Bug #43139 (PDO ignore ATTR_DEFAULT_FETCH_MODE in some cases with fetchAll()) [ext/pdo_sqlite/tests/bug_43139.phpt] 
PASS SQLite PDO Common: Bug #43663 (__call on classes derived from PDO) [ext/pdo_sqlite/tests/bug_43663.phpt] 
PASS SQLite Bug #44159 (Crash: $pdo->setAttribute(PDO::STATEMENT_ATTR_CLASS, NULL)) [ext/pdo_sqlite/tests/bug_44159.phpt] 
PASS SQLite PDO Common: Bug #44173 (PDO->query() parameter parsing/checking needs an update) [ext/pdo_sqlite/tests/bug_44173.phpt] 
PASS SQLite PDO Common: Bug #44409 (PDO::FETCH_SERIALIZE calls __construct()) [ext/pdo_sqlite/tests/bug_44409.phpt] 
SKIP SQLite PDO Common: Bug #44861 (scrollable cursor don't work with pgsql) [ext/pdo_sqlite/tests/bug_44861.phpt] reason: Scrollable cursors not supported
PASS SQLite PDO Common: Bug #50458 (PDO::FETCH_FUNC fails with Closures) [ext/pdo_sqlite/tests/bug_50458.phpt] 
PASS SQLite PDO Common: PDO::FETCH_ASSOC [ext/pdo_sqlite/tests/pdo_001.phpt] 
PASS SQLite PDO Common: PDO::FETCH_NUM [ext/pdo_sqlite/tests/pdo_002.phpt] 
PASS SQLite PDO Common: PDO::FETCH_BOTH [ext/pdo_sqlite/tests/pdo_003.phpt] 
PASS SQLite PDO Common: PDO::FETCH_OBJ [ext/pdo_sqlite/tests/pdo_004.phpt] 
PASS SQLite PDO Common: PDO::FETCH_CLASS [ext/pdo_sqlite/tests/pdo_005.phpt] 
PASS SQLite PDO Common: PDO::FETCH_GROUP [ext/pdo_sqlite/tests/pdo_006.phpt] 
PASS SQLite PDO Common: PDO::FETCH_UNIQUE [ext/pdo_sqlite/tests/pdo_007.phpt] 
PASS SQLite PDO Common: PDO::FETCH_UNIQUE conflict [ext/pdo_sqlite/tests/pdo_008.phpt] 
PASS SQLite PDO Common: PDO::FETCH_CLASSTYPE [ext/pdo_sqlite/tests/pdo_009.phpt] 
PASS SQLite PDO Common: PDO::FETCH_CLASSTYPE and GROUP/UNIQUE [ext/pdo_sqlite/tests/pdo_010.phpt] 
PASS SQLite PDO Common: PDO::FETCH_FUNC and statement overloading [ext/pdo_sqlite/tests/pdo_011.phpt] 
PASS SQLite PDO Common: PDOStatement::setFetchMode [ext/pdo_sqlite/tests/pdo_012.phpt] 
PASS SQLite PDO Common: PDOStatement iterator [ext/pdo_sqlite/tests/pdo_013.phpt] 
PASS SQLite PDO Common: PDOStatement SPL iterator [ext/pdo_sqlite/tests/pdo_014.phpt] 
PASS SQLite PDO Common: PDO::FETCH_COLUMN [ext/pdo_sqlite/tests/pdo_015.phpt] 
PASS SQLite PDO Common: PDO::FETCH_BOUND [ext/pdo_sqlite/tests/pdo_016.phpt] 
PASS SQLite PDO Common: PDO::FETCH_BOUND w/o : [ext/pdo_sqlite/tests/pdo_016a.phpt] 
PASS SQLite PDO Common: transactions [ext/pdo_sqlite/tests/pdo_017.phpt] 
PASS SQLite PDO Common: serializing [ext/pdo_sqlite/tests/pdo_018.phpt] 
PASS SQLite PDO Common: fetch() and while() [ext/pdo_sqlite/tests/pdo_019.phpt] 
PASS SQLite PDO Common: PDOStatement::columnCount [ext/pdo_sqlite/tests/pdo_020.phpt] 
PASS SQLite PDO Common: PDOStatement::execute with parameters [ext/pdo_sqlite/tests/pdo_021.phpt] 
SKIP SQLite PDO Common: PDOStatement::getColumnMeta [ext/pdo_sqlite/tests/pdo_022.phpt] reason: this feature is not yet finalized, no test makes sense
PASS SQLite PDO Common: extending PDO [ext/pdo_sqlite/tests/pdo_023.phpt] 
PASS SQLite PDO Common: assert that bindParam does not modify parameter [ext/pdo_sqlite/tests/pdo_024.phpt] 
PASS SQLite PDO Common: PDO::FETCH_INTO [ext/pdo_sqlite/tests/pdo_025.phpt] 
PASS SQLite PDO Common: extending PDO (2) [ext/pdo_sqlite/tests/pdo_026.phpt] 
PASS SQLite PDO Common: PDO::FETCH_LAZY [ext/pdo_sqlite/tests/pdo_027.phpt] 
PASS SQLite PDO Common: bindValue [ext/pdo_sqlite/tests/pdo_028.phpt] 
PASS SQLite PDO Common: extending PDO (3) [ext/pdo_sqlite/tests/pdo_029.phpt] 
PASS SQLite PDO Common: extending PDO (4) [ext/pdo_sqlite/tests/pdo_030.phpt] 
PASS SQLite PDO Common: PDOStatement SPL iterator [ext/pdo_sqlite/tests/pdo_031.phpt] 
PASS SQLite PDO Common: PDO::ATTR_CASE [ext/pdo_sqlite/tests/pdo_032.phpt] 
PASS SQLite PDO Common: PDO::quote() [ext/pdo_sqlite/tests/pdo_033.phpt] 
PASS SQLite PDO Common: PDO::FETCH_KEY_PAIR fetch mode test [ext/pdo_sqlite/tests/pdo_034.phpt] 
PASS SQLite PDO Common: PDORow + get_parent_class() [ext/pdo_sqlite/tests/pdo_035.phpt] 
PASS SQLite Testing PDORow and PDOStatement instances with Reflection [ext/pdo_sqlite/tests/pdo_036.phpt] 
PASS SQLite Crash when calling a method of a class that inherits PDOStatement [ext/pdo_sqlite/tests/pdo_037.phpt] 
PASS SQLite Trying instantiate a PDORow object manually [ext/pdo_sqlite/tests/pdorow.phpt] 
PASS SQLite PDO Common: PECL Bug #5217 (serialize/unserialze safety) [ext/pdo_sqlite/tests/pecl_bug_5217.phpt] 
PASS SQLite PDO Common: PECL Bug #5772 (PDO::FETCH_FUNC breaks on mixed case func name) [ext/pdo_sqlite/tests/pecl_bug_5772.phpt] 
PASS SQLite PDO Common: PECL Bug #5809 (PDOStatement::execute(array()) changes param) [ext/pdo_sqlite/tests/pecl_bug_5809.phpt] 
REDIRECT ext/pdo/tests (SQLite [ext/pdo_sqlite/tests/common.phpt]) done
PASS Testing PDOStatement::debugDumpParams() with bound params [ext/pdo_sqlite/tests/debugdumpparams_001.phpt] 
PASS Testing several callbacks using PDO::FETCH_FUNC [ext/pdo_sqlite/tests/pdo_fetch_func_001.phpt] 
PASS PDO_sqlite: Testing sqliteCreateAggregate() [ext/pdo_sqlite/tests/pdo_sqlite_createaggregate.phpt] 
PASS PDO_sqlite: Testing invalid callback for sqliteCreateAggregate() [ext/pdo_sqlite/tests/pdo_sqlite_createaggregate_002.phpt] 
PASS PDO_sqlite: Testing sqliteCreateCollation() [ext/pdo_sqlite/tests/pdo_sqlite_createcollation.phpt] 
PASS PDO_sqlite: Testing sqliteCreateFunction() [ext/pdo_sqlite/tests/pdo_sqlite_createfunction.phpt] 
PASS PDO_sqlite: Testing sqliteCreateFunction() produces warning when
un-callable function passed [ext/pdo_sqlite/tests/pdo_sqlite_createfunction_002.phpt] 
PASS PDO_sqlite: Testing getAttribute() [ext/pdo_sqlite/tests/pdo_sqlite_get_attribute.phpt] 
PASS PDO_sqlite: Testing lastInsertId() [ext/pdo_sqlite/tests/pdo_sqlite_lastinsertid.phpt] 
PASS PDO_sqlite: Testing transaction [ext/pdo_sqlite/tests/pdo_sqlite_transaction.phpt] 
=====================================================================
Number of tests :   89                85
Tests skipped   :    4 (  4.5%) --------
Tests warned    :    0 (  0.0%) (  0.0%)
Tests failed    :    0 (  0.0%) (  0.0%)
Expected fail   :    0 (  0.0%) (  0.0%)
Tests passed    :   85 ( 95.5%) (100.0%)
---------------------------------------------------------------------
Time taken      :    3 seconds
=====================================================================
```