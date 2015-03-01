### Tests on PHP 5.6
```
=====================================================================
PHP         : /usr/local/php56-debug/bin/php
PHP_SAPI    : cli
PHP_VERSION : 5.6.6-dev
ZEND_VERSION: 2.6.0
PHP_OS      : Linux - Linux php7dev 3.2.0-4-amd64 #1 SMP Debian 3.2.65-1+deb7u2 x86_64
INI actual  : /home/vagrant/src/imagick/tmp-php.ini
More .INIs  :
CWD         : /home/vagrant/src/imagick
Extra dirs  :
VALGRIND    : Not used
=====================================================================
TEST RESULT SUMMARY
---------------------------------------------------------------------
Exts skipped    :    0
Exts tested     :   55
---------------------------------------------------------------------

Number of tests :   32                30
Tests skipped   :    2 (  6.2%) --------
Tests warned    :    0 (  0.0%) (  0.0%)
Tests failed    :    1 (  3.1%) (  3.3%)
Expected fail   :    0 (  0.0%) (  0.0%)
Tests passed    :   29 ( 90.6%) ( 96.7%)
---------------------------------------------------------------------
Time taken      :    4 seconds
=====================================================================

=====================================================================
FAILED TEST SUMMARY
---------------------------------------------------------------------
Test PECL bug #20636 [tests/bug20636.phpt]
=====================================================================

### Tests on PHP 7
```
=====================================================================
PHP         : /usr/local/php70-debug/bin/php
PHP_SAPI    : cli
PHP_VERSION : 7.0.0-dev
ZEND_VERSION: 3.0.0-dev
PHP_OS      : Linux - Linux php7dev 3.2.0-4-amd64 #1 SMP Debian 3.2.65-1+deb7u2 x86_64
INI actual  : /home/vagrant/src/imagick/tmp-php.ini
More .INIs  :
CWD         : /home/vagrant/src/imagick
Extra dirs  :
VALGRIND    : Not used
=====================================================================
TEST RESULT SUMMARY
---------------------------------------------------------------------
Exts skipped    :    0
Exts tested     :   55
---------------------------------------------------------------------

Number of tests :  242               101
Tests skipped   :  141 ( 58.3%) --------
Tests warned    :    0 (  0.0%) (  0.0%)
Tests failed    :    2 (  0.8%) (  2.0%)
Expected fail   :    0 (  0.0%) (  0.0%)
Tests passed    :   99 ( 40.9%) ( 98.0%)
---------------------------------------------------------------------
Time taken      :   23 seconds
=====================================================================

=====================================================================
FAILED TEST SUMMARY
---------------------------------------------------------------------
Test Imagick, getImageChannelStatistics [tests/126_Imagick_getImageChannelStats_basic.phpt]
Test PECL bug #20636 [tests/bug20636.phpt]
=====================================================================
```