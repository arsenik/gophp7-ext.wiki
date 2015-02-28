Use the `phpng` branch.

### Maintainer(s)

- [Michael Wallner](http://pecl.php.net/user/mike)

### Build failure
```
$ php --version
PHP 7.0.0-dev (cli) (built: Feb 27 2015 20:41:42) (DEBUG)
Copyright (c) 1997-2015 The PHP Group
Zend Engine v3.0.0-dev, Copyright (c) 1998-2015 Zend Technologies
    with Zend OPcache v7.0.4-dev, Copyright (c) 1999-2015, by Zend Technologies
```

```
$ make
/bin/bash /home/vagrant/src/pecl_http/libtool --mode=compile cc  -I. -I/home/vagrant/src/pecl_http -DPHP_ATOM_INC -I/home/vagrant/src/pecl_http/include -I/home/vagrant/src/pecl_http/main -I/home/vagrant/src/pecl_http -I/usr/local/php70-debug/include/php -I/usr/local/php70-debug/include/php/main -I/usr/local/php70-debug/include/php/TSRM -I/usr/local/php70-debug/include/php/Zend -I/usr/local/php70-debug/include/php/ext -I/usr/local/php70-debug/include/php/ext/date/lib -I/usr/local/php70-debug/include/php/ext/raphf -I/usr/local/php70-debug/include/php/ext/propro -I/usr/local/php70-debug/include/php/ext/hash  -DHAVE_CONFIG_H  -g -O0   -c /home/vagrant/src/pecl_http/php_http_buffer.c -o php_http_buffer.lo
mkdir .libs
 cc -I. -I/home/vagrant/src/pecl_http -DPHP_ATOM_INC -I/home/vagrant/src/pecl_http/include -I/home/vagrant/src/pecl_http/main -I/home/vagrant/src/pecl_http -I/usr/local/php70-debug/include/php -I/usr/local/php70-debug/include/php/main -I/usr/local/php70-debug/include/php/TSRM -I/usr/local/php70-debug/include/php/Zend -I/usr/local/php70-debug/include/php/ext -I/usr/local/php70-debug/include/php/ext/date/lib -I/usr/local/php70-debug/include/php/ext/raphf -I/usr/local/php70-debug/include/php/ext/propro -I/usr/local/php70-debug/include/php/ext/hash -DHAVE_CONFIG_H -g -O0 -c /home/vagrant/src/pecl_http/php_http_buffer.c  -fPIC -DPIC -o .libs/php_http_buffer.o
/bin/bash /home/vagrant/src/pecl_http/libtool --mode=compile cc  -I. -I/home/vagrant/src/pecl_http -DPHP_ATOM_INC -I/home/vagrant/src/pecl_http/include -I/home/vagrant/src/pecl_http/main -I/home/vagrant/src/pecl_http -I/usr/local/php70-debug/include/php -I/usr/local/php70-debug/include/php/main -I/usr/local/php70-debug/include/php/TSRM -I/usr/local/php70-debug/include/php/Zend -I/usr/local/php70-debug/include/php/ext -I/usr/local/php70-debug/include/php/ext/date/lib -I/usr/local/php70-debug/include/php/ext/raphf -I/usr/local/php70-debug/include/php/ext/propro -I/usr/local/php70-debug/include/php/ext/hash  -DHAVE_CONFIG_H  -g -O0   -c /home/vagrant/src/pecl_http/php_http.c -o php_http.lo
 cc -I. -I/home/vagrant/src/pecl_http -DPHP_ATOM_INC -I/home/vagrant/src/pecl_http/include -I/home/vagrant/src/pecl_http/main -I/home/vagrant/src/pecl_http -I/usr/local/php70-debug/include/php -I/usr/local/php70-debug/include/php/main -I/usr/local/php70-debug/include/php/TSRM -I/usr/local/php70-debug/include/php/Zend -I/usr/local/php70-debug/include/php/ext -I/usr/local/php70-debug/include/php/ext/date/lib -I/usr/local/php70-debug/include/php/ext/raphf -I/usr/local/php70-debug/include/php/ext/propro -I/usr/local/php70-debug/include/php/ext/hash -DHAVE_CONFIG_H -g -O0 -c /home/vagrant/src/pecl_http/php_http.c  -fPIC -DPIC -o .libs/php_http.o
/bin/bash /home/vagrant/src/pecl_http/libtool --mode=compile cc  -I. -I/home/vagrant/src/pecl_http -DPHP_ATOM_INC -I/home/vagrant/src/pecl_http/include -I/home/vagrant/src/pecl_http/main -I/home/vagrant/src/pecl_http -I/usr/local/php70-debug/include/php -I/usr/local/php70-debug/include/php/main -I/usr/local/php70-debug/include/php/TSRM -I/usr/local/php70-debug/include/php/Zend -I/usr/local/php70-debug/include/php/ext -I/usr/local/php70-debug/include/php/ext/date/lib -I/usr/local/php70-debug/include/php/ext/raphf -I/usr/local/php70-debug/include/php/ext/propro -I/usr/local/php70-debug/include/php/ext/hash  -DHAVE_CONFIG_H  -g -O0   -c /home/vagrant/src/pecl_http/php_http_client.c -o php_http_client.lo
 cc -I. -I/home/vagrant/src/pecl_http -DPHP_ATOM_INC -I/home/vagrant/src/pecl_http/include -I/home/vagrant/src/pecl_http/main -I/home/vagrant/src/pecl_http -I/usr/local/php70-debug/include/php -I/usr/local/php70-debug/include/php/main -I/usr/local/php70-debug/include/php/TSRM -I/usr/local/php70-debug/include/php/Zend -I/usr/local/php70-debug/include/php/ext -I/usr/local/php70-debug/include/php/ext/date/lib -I/usr/local/php70-debug/include/php/ext/raphf -I/usr/local/php70-debug/include/php/ext/propro -I/usr/local/php70-debug/include/php/ext/hash -DHAVE_CONFIG_H -g -O0 -c /home/vagrant/src/pecl_http/php_http_client.c  -fPIC -DPIC -o .libs/php_http_client.o
/home/vagrant/src/pecl_http/php_http_client.c: In function ‘zim_HttpClient_getAvailableOptions’:
/home/vagrant/src/pecl_http/php_http_client.c:1166:84: error: lvalue required as unary ‘&’ operand
/home/vagrant/src/pecl_http/php_http_client.c: In function ‘zim_HttpClient_getAvailableConfiguration’:
/home/vagrant/src/pecl_http/php_http_client.c:1178:90: error: lvalue required as unary ‘&’ operand
make: *** [php_http_client.lo] Error 1
```