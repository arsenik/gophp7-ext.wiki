So I think these means it works on php7?:

```
vagrant@php7dev:~/php-src$ $TEST_PHP_EXECUTABLE ./run-tests.php ./ext/calendar/tests/

=====================================================================
PHP         : /usr/local/php70/bin/php 
PHP_SAPI    : cli
PHP_VERSION : 7.0.0-dev
ZEND_VERSION: 3.0.0-dev
PHP_OS      : Linux - Linux php7dev 3.2.0-4-amd64 #1 SMP Debian 3.2.65-1+deb7u1 x86_64
INI actual  : /etc/php7/php-cli.ini
More .INIs  :  
---------------------------------------------------------------------
PHP         : /usr/local/php70/bin/php-cgi 
PHP_SAPI    : cgi-fcgi
PHP_VERSION : 7.0.0-dev
ZEND_VERSION: 3.0.0-dev
PHP_OS      : Linux - Linux php7dev 3.2.0-4-amd64 #1 SMP Debian 3.2.65-1+deb7u1 x86_64
INI actual  : /etc/php7/php.ini
More .INIs  : 
---------------------------------------------------------------------
CWD         : /home/vagrant/php-src
Extra dirs  : 
VALGRIND    : Not used
=====================================================================
Running selected tests.
PASS Bug #52744 (cal_days_in_month incorrect for December 1 BCE) [ext/calendar/tests/bug52744.phpt] 
SKIP Bug #53574 (Integer overflow in SdnToJulian; leads to segfault) [ext/calendar/tests/bug53574_1.phpt] reason: this test is for 32bit platform only
PASS Bug #53574 (Integer overflow in SdnToJulian; leads to segfault) [ext/calendar/tests/bug53574_2.phpt] 
PASS Bug #54254 (cal_days_in_month incompatible with jdtojewish in non-leap-years) [ext/calendar/tests/bug54254.phpt] 
SKIP Bug #55797: Integer overflow in SdnToGregorian leads to segfault (in optimized builds) [ext/calendar/tests/bug55797_1.phpt] reason: this test is for 32bit platform only
PASS Bug #55797: Integer overflow in SdnToGregorian leads to segfault (in optimized builds) [ext/calendar/tests/bug55797_2.phpt] 
PASS cal_days_in_month() [ext/calendar/tests/cal_days_in_month.phpt] 
PASS cal_from_jd() [ext/calendar/tests/cal_from_jd.phpt] 
PASS cal_info() [ext/calendar/tests/cal_info.phpt] 
PASS cal_to_jd() [ext/calendar/tests/cal_to_jd.phpt] 
PASS easter_date() [ext/calendar/tests/easter_date.phpt] 
PASS easter_days() [ext/calendar/tests/easter_days.phpt] 
PASS frenchtojd() [ext/calendar/tests/frenchtojd.phpt] 
PASS gregoriantojd() [ext/calendar/tests/gregoriantojd.phpt] 
PASS jddayofweek() [ext/calendar/tests/jddayofweek.phpt] 
PASS jdmonthname() [ext/calendar/tests/jdmonthname.phpt] 
PASS jdtofrench() [ext/calendar/tests/jdtofrench.phpt] 
PASS jdtogregorian() [ext/calendar/tests/jdtogregorian.phpt] 
PASS jdtojewish() function [ext/calendar/tests/jdtojewish.phpt] 
PASS Bug #64895: Integer overflow in SndToJewish [ext/calendar/tests/jdtojewish64.phpt] 
PASS jdtojulian() [ext/calendar/tests/jdtojulian.phpt] 
PASS jdtomonthname() test [ext/calendar/tests/jdtomonthname.phpt] 
PASS jdtounix() [ext/calendar/tests/jdtounix.phpt] 
PASS jewishtojd() [ext/calendar/tests/jewishtojd.phpt] 
PASS juliantojd() [ext/calendar/tests/juliantojd.phpt] 
PASS unixtojd() [ext/calendar/tests/unixtojd.phpt] 
=====================================================================
Number of tests :   26                24
Tests skipped   :    2 (  7.7%) --------
Tests warned    :    0 (  0.0%) (  0.0%)
Tests failed    :    0 (  0.0%) (  0.0%)
Expected fail   :    0 (  0.0%) (  0.0%)
Tests passed    :   24 ( 92.3%) (100.0%)
---------------------------------------------------------------------
Time taken      :    1 seconds
=====================================================================
```
