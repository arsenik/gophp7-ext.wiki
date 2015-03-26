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
PASS Check for tidy presence [ext/tidy/tests/001.phpt] 
PASS tidy_parse_string() [ext/tidy/tests/002.phpt] 
PASS tidy_clean_repair() [ext/tidy/tests/003.phpt] 
PASS tidy_diagnose() [ext/tidy/tests/004.phpt] 
PASS tidy_parse_file() [ext/tidy/tests/005.phpt] 
PASS Verbose tidy_get_error_buffer() [ext/tidy/tests/006.phpt] 
PASS Verbose  tidy_getopt() [ext/tidy/tests/007.phpt] 
PASS Accessing the error buffer via $obj->error_buf... [ext/tidy/tests/008.phpt] 
PASS tidy_doc object overloading [ext/tidy/tests/009.phpt] 
PASS Accessing root, body, html, and head nodes.. [ext/tidy/tests/010.phpt] 
PASS Accessing attributes of a node [ext/tidy/tests/011.phpt] 
PASS Accessing children nodes [ext/tidy/tests/012.phpt] 
PASS Parsing a file using constructor [ext/tidy/tests/013.phpt] 
PASS Passing configuration options through tidy_parse_string(). [ext/tidy/tests/014.phpt] 
PASS Passing configuration options through tidy_parse_file(). [ext/tidy/tests/015.phpt] 
PASS Passing configuration file through tidy_parse_file() (may fail with buggy libtidy) [ext/tidy/tests/016.phpt] 
PASS The Tidy Output Buffer Filter [ext/tidy/tests/017.phpt] 
PASS binary safety [ext/tidy/tests/018.phpt] 
PASS tidy_repair_*() and invalid parameters [ext/tidy/tests/019.phpt] 
PASS OO API [ext/tidy/tests/020.phpt] 
PASS tidy_get_opt_doc() [ext/tidy/tests/021.phpt] 
PASS tidy_repair_*() and invalid parameters [ext/tidy/tests/022.phpt] 
PASS tidy and tidyNode OO [ext/tidy/tests/023.phpt] 
PASS libtidy handling of 'new-blocklevel-tags' [ext/tidy/tests/024.phpt] 
PASS tidyNode tests [ext/tidy/tests/025.phpt] 
PASS tidy.clean_output test [ext/tidy/tests/026.phpt] 
PASS Bug: tidy segfaults with markup=false [ext/tidy/tests/027.phpt] 
PASS tidyNode::getParent() [ext/tidy/tests/028.phpt] 
PASS tidy_get_body() crash [ext/tidy/tests/029.phpt] 
PASS getConfig() method - basic test for getConfig() [ext/tidy/tests/030.phpt] 
PASS tidy_config_count() function - basic test for tidy_config_count() [ext/tidy/tests/031.phpt] 
PASS tidy_error_count() function - basic test for tidy_error_count() [ext/tidy/tests/032.phpt] 
PASS tidy_warning_count() function - basic test for tidy_warning_count() [ext/tidy/tests/033.phpt] 
PASS tidy_access_count() function - basic test for tidy_access_count() [ext/tidy/tests/034.phpt] 
PASS tidyNode::__construct() [ext/tidy/tests/035.phpt] 
PASS Tidy::diagnose() NULL pointer dereference [ext/tidy/tests/bug54682.phpt] 
PASS Bug #50558 - Broken object model when extending tidy [ext/tidy/tests/bug_50558.phpt] 
PASS Ensure tidy_get_status() returns correct status [ext/tidy/tests/tidy_error.phpt] 
PASS Notice triggered by invalid configuration options [ext/tidy/tests/tidy_error1.phpt] 
=====================================================================
Number of tests :   39                39
Tests skipped   :    0 (  0.0%) --------
Tests warned    :    0 (  0.0%) (  0.0%)
Tests failed    :    0 (  0.0%) (  0.0%)
Expected fail   :    0 (  0.0%) (  0.0%)
Tests passed    :   39 (100.0%) (100.0%)
---------------------------------------------------------------------
Time taken      :    1 seconds
=====================================================================
```