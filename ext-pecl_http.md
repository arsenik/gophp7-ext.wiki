Use the `phpng` branch.

### Maintainer(s)

- [Michael Wallner](http://pecl.php.net/user/mike)

### todo

- `$ php --ri http` to get the libcurl version
- Add the detailed test failure output with `$ run-tests.php --show-diff`

### Tests fail
```
$ TEST_PHP_EXECUTABLE=`which php` php run-tests.php

=====================================================================
PHP         : /usr/local/bin/php
PHP_SAPI    : cli
PHP_VERSION : 7.0.0-dev
ZEND_VERSION: 3.0.0-dev
PHP_OS      : Linux - Linux php7dev 3.2.0-4-amd64 #1 SMP Debian 3.2.65-1+deb7u2 x86_64
INI actual  : /etc/php7/php-cli.ini
More .INIs  :
CWD         : /home/vagrant/src/pecl_http
Extra dirs  :
VALGRIND    : Not used
=====================================================================
TEST RESULT SUMMARY
---------------------------------------------------------------------
Exts skipped    :    0
Exts tested     :   59
---------------------------------------------------------------------

Number of tests :  177               173
Tests skipped   :    4 (  2.3%) --------
Tests warned    :    0 (  0.0%) (  0.0%)
Tests failed    :   23 ( 13.0%) ( 13.3%)
Expected fail   :    1 (  0.6%) (  0.6%)
Tests passed    :  149 ( 84.2%) ( 86.1%)
---------------------------------------------------------------------
Time taken      :  897 seconds
=====================================================================

=====================================================================
EXPECTED FAILED TEST SUMMARY
---------------------------------------------------------------------
property proxy [tests/propertyproxy001.phpt]  XFAIL REASON: TBD
=====================================================================

=====================================================================
FAILED TEST SUMMARY
---------------------------------------------------------------------
Bug #66388 (Crash on POST with Content-Length:0 and untouched body) [tests/bug66388.phpt]
client observer [tests/client002.phpt]
client once & wait [tests/client003.phpt]
client reset [tests/client004.phpt]
client response callback [tests/client005.phpt]
client features [tests/client008.phpt]
client static cookies [tests/client009.phpt]
client upload [tests/client010.phpt]
client history [tests/client011.phpt]
client ssl [tests/client012.phpt]
client observers [tests/client013.phpt]
http client event base [tests/client015.phpt]
client once & wait with events [tests/client016.phpt]
client request gzip [tests/client017.phpt]
client pipelining [tests/client018.phpt]
client proxy - send proxy headers for a proxy request [tests/client019.phpt]
client proxy - don't send proxy headers for a standard request [tests/client020.phpt]
client cookies [tests/client021.phpt]
client seek [tests/client025.phpt]
client response cookie [tests/clientresponse001.phpt]
client response cookies [tests/clientresponse002.phpt]
client response transfer info [tests/clientresponse003.phpt]
env request message [tests/message002.phpt]
=====================================================================
```