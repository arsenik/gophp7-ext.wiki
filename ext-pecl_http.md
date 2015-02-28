Use the `phpng` branch.

### Maintainer(s)

- [Michael Wallner](http://pecl.php.net/user/mike)

### Module load failure
```
$ php --version
PHP Warning:  PHP Startup: Unable to load dynamic library '/usr/local/php70-debug/lib/php/extensions/debug-non-zts-20141001/http.so' - /usr/local/php70-debug/lib/php/extensions/debug-non-zts-20141001/http.so: undefined symbol: php_persistent_handle_abandon in Unknown on line 0

Warning: PHP Startup: Unable to load dynamic library '/usr/local/php70-debug/lib/php/extensions/debug-non-zts-20141001/http.so' - /usr/local/php70-debug/lib/php/extensions/debug-non-zts-20141001/http.so: undefined symbol: php_persistent_handle_abandon in Unknown on line 0
PHP 7.0.0-dev (cli) (built: Feb 28 2015 20:36:56) (DEBUG)
Copyright (c) 1997-2015 The PHP Group
Zend Engine v3.0.0-dev, Copyright (c) 1998-2015 Zend Technologies
    with Zend OPcache v7.0.4-dev, Copyright (c) 1999-2015, by Zend Technologies
```