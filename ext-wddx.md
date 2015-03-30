```
=====================================================================
PHP         : /usr/local/bin/php 
PHP_SAPI    : cli
PHP_VERSION : 7.0.0-dev
ZEND_VERSION: 3.0.0-dev
PHP_OS      : Linux - Linux php7dev 3.2.0-4-amd64 #1 SMP Debian 3.2.65-1+deb7u2 x86_64
INI actual  : /etc/php7/php-cli.ini
More .INIs  : /etc/php7/conf.d/wddx.ini 
CWD         : /home/vagrant/php-src
Extra dirs  : 
VALGRIND    : Not used
=====================================================================
Running selected tests.
PASS wddx deserialization test (64-bit) [ext/wddx/tests/001-64bit.phpt] 
SKIP wddx deserialization test (32-bit) [ext/wddx/tests/001.phpt] reason: 32-bit only
PASS wddx packet construction using wddx ressource [ext/wddx/tests/002.phpt] 
PASS wddx deserialize from ressource [ext/wddx/tests/003.phpt] 
PASS wddx session serializer handler (serialize) [ext/wddx/tests/004.phpt] 
PASS wddx session serializer handler (deserialize) [ext/wddx/tests/005.phpt] 
PASS Bug #27287 (segfault with deserializing object data) [ext/wddx/tests/bug27287.phpt] 
PASS #34306 (wddx_serialize_value() crashes with long array keys) [ext/wddx/tests/bug34306.phpt] 
SKIP #35410 (wddx_deserialize() doesn't handle large ints as keys properly) [ext/wddx/tests/bug35410.phpt] reason: this test is for 32bit platform only
PASS #35410 (wddx_deserialize() doesn't handle large ints as keys properly) [ext/wddx/tests/bug35410_64bit.phpt] 
PASS Bug #37569 (WDDX incorrectly encodes high-ascii characters) [ext/wddx/tests/bug37569.phpt] 
PASS Bug #37587 (var without attribute causes segfault) [ext/wddx/tests/bug37587.phpt] 
PASS Bug #41283 (Bug with serializing array key that are doubles or floats) [ext/wddx/tests/bug41283.phpt] 
PASS Bug #41527 (WDDX deserialize numeric string array keys) [ext/wddx/tests/bug41527.phpt] 
PASS Bug #45901 (wddx_serialize_value crash with SimpleXMLElement object) [ext/wddx/tests/bug45901.phpt] 
PASS Bug #48562 (Reference recursion causes segfault when used in wddx_serialize_vars()) [ext/wddx/tests/bug48562.phpt] 
PASS Bug #52468 (wddx_deserialize corrupts integer field value when left empty) [ext/wddx/tests/bug52468.phpt] 
SKIP Bug #68996 (Invalid free of CG(interned_empty_string)) [ext/wddx/tests/bug68996.phpt] reason: Need Zend MM disabled
=====================================================================
Number of tests :   18                15
Tests skipped   :    3 ( 16.7%) --------
Tests warned    :    0 (  0.0%) (  0.0%)
Tests failed    :    0 (  0.0%) (  0.0%)
Expected fail   :    0 (  0.0%) (  0.0%)
Tests passed    :   15 ( 83.3%) (100.0%)
---------------------------------------------------------------------
Time taken      :    0 seconds
=====================================================================
```