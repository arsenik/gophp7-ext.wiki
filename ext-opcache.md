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
PASS 001: O+ works in CLI [ext/opcache/tests/001_cli.phpt] 
SKIP Blacklist (with glob, quote and comments) [ext/opcache/tests/blacklist-win32.phpt] reason: only for Windows
PASS Blacklist (with glob, quote and comments) [ext/opcache/tests/blacklist.phpt] 
PASS Bug #64353 (Built-in classes can be unavailable with dynamic includes and OPcache) [ext/opcache/tests/bug64353.phpt] 
PASS Bug #64482 (Opcodes for dynamic includes should not be cached) [ext/opcache/tests/bug64482.phpt] 
PASS Bug #65510 (5.5.2 crashes in _get_zval_ptr_ptr_var) [ext/opcache/tests/bug65510.phpt] 
PASS Bug #65559 (cache not cleared if changes occur while running) [ext/opcache/tests/bug65559.phpt] 
PASS Bug #65665 (Exception not properly caught when opcache enabled) [ext/opcache/tests/bug65665.phpt] 
PASS Bug #65845 (Error when Zend Opcache Optimizer is fully enabled) [ext/opcache/tests/bug65845.phpt] 
PASS Bug #65915 (Inconsistent results with require return value) [ext/opcache/tests/bug65915.phpt] 
PASS Bug #66176 (Invalid constant substitution) [ext/opcache/tests/bug66176.phpt] 
PASS Bug #66251 (Constants get statically bound at compile time when Optimized) [ext/opcache/tests/bug66251.phpt] 
PASS Bug #66334 (Memory Leak in new pass1_5.c optimizations) [ext/opcache/tests/bug66334.phpt] 
PASS Bug #66338 (Optimization binding of class constants is not safely opcacheable) [ext/opcache/tests/bug66338.phpt] 
PASS Bug #66440 (Optimisation of conditional JMPs based on pre-evaluate constant function calls) [ext/opcache/tests/bug66440.phpt] 
PASS Bug #66461 (PHP crashes if opcache.interned_strings_buffer=0) [ext/opcache/tests/bug66461.phpt] 
PASS Bug #66474 (Optimizer bug in constant string to boolean conversion) [ext/opcache/tests/bug66474.phpt] 
PASS Bug #67215 (php-cgi work with opcache, may be segmentation fault happen) [ext/opcache/tests/bug67215.phpt] 
PASS Bug #68104 (Segfault while pre-evaluating a disabled function) [ext/opcache/tests/bug68104.phpt] 
PASS Bug #68252 (segfault in Zend/zend_hash.c in function _zend_hash_del_el) [ext/opcache/tests/bug68252.phpt] 
PASS Bug #68644 strlen incorrect : mbstring + func_overload=2 + UTF-8 + Opcache [ext/opcache/tests/bug68644.phpt] 
PASS Bug #69038 (switch(SOMECONSTANT) misbehaves) [ext/opcache/tests/bug69038.phpt] 
PASS Bug #69125 (Array numeric string as key) [ext/opcache/tests/bug69125.phpt] 
PASS Bug #69159 (Opcache causes problem when passing a variable variable to a function) [ext/opcache/tests/bug69159.phpt] 
PASS Test with compact literals [ext/opcache/tests/compact_literals.phpt] 
PASS Test that script cached info is correct [ext/opcache/tests/is_script_cached.phpt] 
PASS ISSUE #57 (segfaults in drupal7) [ext/opcache/tests/issue0057.phpt] 
PASS ISSUE #79 (Optimization Problem/Bug) [ext/opcache/tests/issue0079.phpt] 
PASS ISSUE #115 (path issue when using phar) [ext/opcache/tests/issue0115.phpt] 
PASS ISSUE #128 (opcache_invalidate segmentation fault) [ext/opcache/tests/issue0128.phpt] 
PASS Issue #140: "opcache.enable_file_override" doesn't respect "opcache.revalidate_freq" [ext/opcache/tests/issue0140.phpt] 
PASS ISSUE #149 (Phar mount points not working this OPcache enabled) [ext/opcache/tests/issue0149.phpt] 
PASS ISSUE #183 (TMP_VAR is not only used once) [ext/opcache/tests/issue0183.phpt] 
PASS Test with optimization of function calls [ext/opcache/tests/optimize_func_calls.phpt] 
PASS revalidate_path 01: OPCache must cache only resolved real paths when revalidate_path is set [ext/opcache/tests/revalidate_path_01.phpt] 
=====================================================================
Number of tests :   35                34
Tests skipped   :    1 (  2.9%) --------
Tests warned    :    0 (  0.0%) (  0.0%)
Tests failed    :    0 (  0.0%) (  0.0%)
Expected fail   :    0 (  0.0%) (  0.0%)
Tests passed    :   34 ( 97.1%) (100.0%)
---------------------------------------------------------------------
Time taken      :    5 seconds
=====================================================================
```