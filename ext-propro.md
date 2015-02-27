## PHP version
```
$ php --version
PHP 7.0.0-dev (cli) (built: Feb 27 2015 20:41:42) (DEBUG)
Copyright (c) 1997-2015 The PHP Group
Zend Engine v3.0.0-dev, Copyright (c) 1998-2015 Zend Technologies
    with Zend OPcache v7.0.4-dev, Copyright (c) 1999-2015, by Zend Technologies
```

## Build log
```
/bin/bash /home/vagrant/src/propro/libtool --mode=compile cc  -I. -I/home/vagrant/src/propro -DPHP_ATOM_INC -I/home/vagrant/src/propro/include -I/home/vagrant/src/propro/main -I/home/vagrant/src/propro -I/usr/local/php70-debug/include/php -I/usr/local/php70-debug/include/php/main -I/usr/local/php70-debug/include/php/TSRM -I/usr/local/php70-debug/include/php/Zend -I/usr/local/php70-debug/include/php/ext -I/usr/local/php70-debug/include/php/ext/date/lib  -DHAVE_CONFIG_H  -g -O0   -c /home/vagrant/src/propro/php_propro.c -o php_propro.lo
mkdir .libs
 cc -I. -I/home/vagrant/src/propro -DPHP_ATOM_INC -I/home/vagrant/src/propro/include -I/home/vagrant/src/propro/main -I/home/vagrant/src/propro -I/usr/local/php70-debug/include/php -I/usr/local/php70-debug/include/php/main -I/usr/local/php70-debug/include/php/TSRM -I/usr/local/php70-debug/include/php/Zend -I/usr/local/php70-debug/include/php/ext -I/usr/local/php70-debug/include/php/ext/date/lib -DHAVE_CONFIG_H -g -O0 -c /home/vagrant/src/propro/php_propro.c  -fPIC -DPIC -o .libs/php_propro.o
In file included from /home/vagrant/src/propro/php_propro.c:21:0:
/home/vagrant/src/propro/php_propro.h:101:2: error: unknown type name ‘zend_object_value’
/home/vagrant/src/propro/php_propro.h:143:1: error: unknown type name ‘zend_object_value’
/home/vagrant/src/propro/php_propro.h:153:1: error: unknown type name ‘zend_object_value’
/home/vagrant/src/propro/php_propro.c: In function ‘php_property_proxy_free’:
/home/vagrant/src/propro/php_propro.c:49:3: warning: passing argument 1 of ‘_zval_ptr_dtor’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:39:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_variables.h:110:15: note: expected ‘struct zval *’ but argument is of type ‘struct zval **’
/home/vagrant/src/propro/php_propro.c: At top level:
/home/vagrant/src/propro/php_propro.c:64:1: error: unknown type name ‘zend_object_value’
/home/vagrant/src/propro/php_propro.c: In function ‘php_property_proxy_object_free’:
/home/vagrant/src/propro/php_propro.c:81:56: error: request for member ‘handle’ in something not a structure or union
/home/vagrant/src/propro/php_propro.c:82:18: error: request for member ‘handlers’ in something not a structure or union
/home/vagrant/src/propro/php_propro.c: At top level:
/home/vagrant/src/propro/php_propro.c:89:1: error: unknown type name ‘zend_object_value’
/home/vagrant/src/propro/php_propro.c: In function ‘php_property_proxy_object_new_ex’:
/home/vagrant/src/propro/php_propro.c:103:7: error: request for member ‘handle’ in something not a structure or union
/home/vagrant/src/propro/php_propro.c:104:4: warning: passing argument 1 of ‘zend_objects_store_put’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend_globals.h:35:0,
                 from /usr/local/php70-debug/include/php/Zend/zend_compile.h:609,
                 from /usr/local/php70-debug/include/php/Zend/zend_modules.h:26,
                 from /usr/local/php70-debug/include/php/Zend/zend_API.h:26,
                 from /usr/local/php70-debug/include/php/main/php.h:39,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_objects_API.h:57:15: note: expected ‘struct zend_object *’ but argument is of type ‘struct php_property_proxy_object_t *’
/home/vagrant/src/propro/php_propro.c:104:4: error: too many arguments to function ‘zend_objects_store_put’
In file included from /usr/local/php70-debug/include/php/Zend/zend_globals.h:35:0,
                 from /usr/local/php70-debug/include/php/Zend/zend_compile.h:609,
                 from /usr/local/php70-debug/include/php/Zend/zend_modules.h:26,
                 from /usr/local/php70-debug/include/php/Zend/zend_API.h:26,
                 from /usr/local/php70-debug/include/php/main/php.h:39,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_objects_API.h:57:15: note: declared here
/home/vagrant/src/propro/php_propro.c:105:7: error: request for member ‘handlers’ in something not a structure or union
/home/vagrant/src/propro/php_propro.c: In function ‘get_parent_proxied_value’:
/home/vagrant/src/propro/php_propro.c:195:6: warning: assignment makes pointer from integer without a cast [enabled by default]
/home/vagrant/src/propro/php_propro.c:201:10: error: ‘zval’ has no member named ‘type’
/home/vagrant/src/propro/php_propro.c:202:22: warning: assignment makes pointer from integer without a cast [enabled by default]
/home/vagrant/src/propro/php_propro.c:204:21: error: request for member ‘handle’ in something not a structure or union
/home/vagrant/src/propro/php_propro.c:206:4: warning: passing argument 1 of ‘_zval_ptr_dtor’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:39:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_variables.h:110:15: note: expected ‘struct zval *’ but argument is of type ‘struct zval **’
/home/vagrant/src/propro/php_propro.c: In function ‘get_proxied_value’:
/home/vagrant/src/propro/php_propro.c:219:6: warning: assignment makes pointer from integer without a cast [enabled by default]
/home/vagrant/src/propro/php_propro.c:228:5: warning: passing argument 1 of ‘_zval_ptr_dtor’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:39:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_variables.h:110:15: note: expected ‘struct zval *’ but argument is of type ‘struct zval **’
/home/vagrant/src/propro/php_propro.c:236:6: error: too few arguments to function ‘zend_read_property’
In file included from /usr/local/php70-debug/include/php/main/php.h:39:0,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_API.h:338:16: note: declared here
/home/vagrant/src/propro/php_propro.c:242:6: warning: passing argument 2 of ‘zend_symtable_find’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:346:33: note: expected ‘struct zend_string *’ but argument is of type ‘char *’
/home/vagrant/src/propro/php_propro.c:242:6: error: too many arguments to function ‘zend_symtable_find’
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:346:33: note: declared here
/home/vagrant/src/propro/php_propro.c:240:7: warning: assignment makes integer from pointer without a cast [enabled by default]
/home/vagrant/src/propro/php_propro.c: In function ‘set_proxied_value’:
/home/vagrant/src/propro/php_propro.c:276:6: warning: assignment makes pointer from integer without a cast [enabled by default]
/home/vagrant/src/propro/php_propro.c:285:5: warning: passing argument 1 of ‘_zval_ptr_dtor’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:39:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_variables.h:110:15: note: expected ‘struct zval *’ but argument is of type ‘struct zval **’
/home/vagrant/src/propro/php_propro.c:301:6: warning: passing argument 2 of ‘zend_symtable_update’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:298:33: note: expected ‘struct zend_string *’ but argument is of type ‘char *’
/home/vagrant/src/propro/php_propro.c:301:6: warning: passing argument 3 of ‘zend_symtable_update’ makes pointer from integer without a cast [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:298:33: note: expected ‘struct zval *’ but argument is of type ‘size_t’
/home/vagrant/src/propro/php_propro.c:301:6: error: too many arguments to function ‘zend_symtable_update’
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:298:33: note: declared here
/home/vagrant/src/propro/php_propro.c:308:11: error: ‘zval’ has no member named ‘type’
/home/vagrant/src/propro/php_propro.c:309:23: warning: assignment makes pointer from integer without a cast [enabled by default]
/home/vagrant/src/propro/php_propro.c:311:21: error: request for member ‘handle’ in something not a structure or union
/home/vagrant/src/propro/php_propro.c:313:4: warning: passing argument 1 of ‘_zval_ptr_dtor’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:39:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_variables.h:110:15: note: expected ‘struct zval *’ but argument is of type ‘struct zval **’
/home/vagrant/src/propro/php_propro.c: In function ‘read_dimension’:
/home/vagrant/src/propro/php_propro.c:330:2: warning: passing argument 1 of ‘zval_get_type’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:31:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_types.h:238:38: note: expected ‘const struct zval *’ but argument is of type ‘struct zval **’
/home/vagrant/src/propro/php_propro.c:330:2: warning: initialization from incompatible pointer type [enabled by default]
/home/vagrant/src/propro/php_propro.c:330:2: warning: passing argument 1 of ‘zval_get_type’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:31:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_types.h:238:38: note: expected ‘const struct zval *’ but argument is of type ‘struct zval **’
/home/vagrant/src/propro/php_propro.c:330:2: warning: passing argument 1 of ‘_convert_to_string’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:336:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_operators.h:269:15: note: expected ‘struct zval *’ but argument is of type ‘struct zval **’
/home/vagrant/src/propro/php_propro.c:336:6: warning: passing argument 2 of ‘zend_symtable_find’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:346:33: note: expected ‘struct zend_string *’ but argument is of type ‘char *’
/home/vagrant/src/propro/php_propro.c:336:6: error: too many arguments to function ‘zend_symtable_find’
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:346:33: note: declared here
/home/vagrant/src/propro/php_propro.c:335:16: warning: initialization makes integer from pointer without a cast [enabled by default]
/home/vagrant/src/propro/php_propro.c:358:3: warning: passing argument 1 of ‘_zval_ptr_dtor’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:39:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_variables.h:110:15: note: expected ‘struct zval *’ but argument is of type ‘struct zval **’
/home/vagrant/src/propro/php_propro.c:361:8: error: ‘zval’ has no member named ‘type’
/home/vagrant/src/propro/php_propro.c:362:20: warning: assignment makes pointer from integer without a cast [enabled by default]
/home/vagrant/src/propro/php_propro.c:365:21: warning: assignment makes pointer from integer without a cast [enabled by default]
/home/vagrant/src/propro/php_propro.c:367:26: error: request for member ‘handle’ in something not a structure or union
/home/vagrant/src/propro/php_propro.c:370:3: warning: passing argument 1 of ‘_zval_ptr_dtor’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:39:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_variables.h:110:15: note: expected ‘struct zval *’ but argument is of type ‘struct zval **’
/home/vagrant/src/propro/php_propro.c: In function ‘has_dimension’:
/home/vagrant/src/propro/php_propro.c:392:3: warning: passing argument 1 of ‘zval_get_type’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:31:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_types.h:238:38: note: expected ‘const struct zval *’ but argument is of type ‘struct zval **’
/home/vagrant/src/propro/php_propro.c:392:3: warning: initialization from incompatible pointer type [enabled by default]
/home/vagrant/src/propro/php_propro.c:392:3: warning: passing argument 1 of ‘zval_get_type’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:31:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_types.h:238:38: note: expected ‘const struct zval *’ but argument is of type ‘struct zval **’
/home/vagrant/src/propro/php_propro.c:392:3: warning: passing argument 1 of ‘_convert_to_string’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:336:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_operators.h:269:15: note: expected ‘struct zval *’ but argument is of type ‘struct zval **’
/home/vagrant/src/propro/php_propro.c:396:4: warning: passing argument 2 of ‘zend_symtable_find’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:346:33: note: expected ‘struct zend_string *’ but argument is of type ‘char *’
/home/vagrant/src/propro/php_propro.c:396:4: error: too many arguments to function ‘zend_symtable_find’
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:346:33: note: declared here
/home/vagrant/src/propro/php_propro.c:396:16: warning: initialization makes integer from pointer without a cast [enabled by default]
/home/vagrant/src/propro/php_propro.c:410:4: warning: passing argument 1 of ‘_zval_ptr_dtor’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:39:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_variables.h:110:15: note: expected ‘struct zval *’ but argument is of type ‘struct zval **’
/home/vagrant/src/propro/php_propro.c: In function ‘write_dimension’:
/home/vagrant/src/propro/php_propro.c:436:3: warning: initialization from incompatible pointer type [enabled by default]
/home/vagrant/src/propro/php_propro.c:441:3: warning: passing argument 1 of ‘zval_get_type’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:31:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_types.h:238:38: note: expected ‘const struct zval *’ but argument is of type ‘struct zval **’
/home/vagrant/src/propro/php_propro.c:441:3: warning: initialization from incompatible pointer type [enabled by default]
/home/vagrant/src/propro/php_propro.c:441:3: warning: passing argument 1 of ‘zval_get_type’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:31:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_types.h:238:38: note: expected ‘const struct zval *’ but argument is of type ‘struct zval **’
/home/vagrant/src/propro/php_propro.c:441:3: warning: passing argument 1 of ‘_convert_to_string’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:336:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_operators.h:269:15: note: expected ‘struct zval *’ but argument is of type ‘struct zval **’
/home/vagrant/src/propro/php_propro.c:443:5: warning: passing argument 2 of ‘zend_symtable_update’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:298:33: note: expected ‘struct zend_string *’ but argument is of type ‘char *’
/home/vagrant/src/propro/php_propro.c:443:5: warning: passing argument 3 of ‘zend_symtable_update’ makes pointer from integer without a cast [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:298:33: note: expected ‘struct zval *’ but argument is of type ‘size_t’
/home/vagrant/src/propro/php_propro.c:443:5: error: too many arguments to function ‘zend_symtable_update’
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:298:33: note: declared here
/home/vagrant/src/propro/php_propro.c:446:25: error: macro "zend_hash_next_index_insert" passed 4 arguments, but takes just 2
/home/vagrant/src/propro/php_propro.c:445:3: error: ‘zend_hash_next_index_insert’ undeclared (first use in this function)
/home/vagrant/src/propro/php_propro.c:445:3: note: each undeclared identifier is reported only once for each function it appears in
/home/vagrant/src/propro/php_propro.c:450:3: warning: passing argument 1 of ‘_zval_ptr_dtor’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:39:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_variables.h:110:15: note: expected ‘struct zval *’ but argument is of type ‘struct zval **’
/home/vagrant/src/propro/php_propro.c:457:2: warning: passing argument 1 of ‘_zval_ptr_dtor’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:39:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_variables.h:110:15: note: expected ‘struct zval *’ but argument is of type ‘struct zval **’
/home/vagrant/src/propro/php_propro.c: In function ‘unset_dimension’:
/home/vagrant/src/propro/php_propro.c:472:3: warning: passing argument 1 of ‘zval_get_type’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:31:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_types.h:238:38: note: expected ‘const struct zval *’ but argument is of type ‘struct zval **’
/home/vagrant/src/propro/php_propro.c:472:3: warning: initialization from incompatible pointer type [enabled by default]
/home/vagrant/src/propro/php_propro.c:472:3: warning: passing argument 1 of ‘zval_get_type’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:31:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_types.h:238:38: note: expected ‘const struct zval *’ but argument is of type ‘struct zval **’
/home/vagrant/src/propro/php_propro.c:472:3: warning: passing argument 1 of ‘_convert_to_string’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:336:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_operators.h:269:15: note: expected ‘struct zval *’ but argument is of type ‘struct zval **’
/home/vagrant/src/propro/php_propro.c:474:5: warning: passing argument 2 of ‘zend_symtable_del’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:322:31: note: expected ‘struct zend_string *’ but argument is of type ‘char *’
/home/vagrant/src/propro/php_propro.c:474:5: error: too many arguments to function ‘zend_symtable_del’
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:322:31: note: declared here
/home/vagrant/src/propro/php_propro.c:481:4: warning: passing argument 1 of ‘_zval_ptr_dtor’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:39:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_variables.h:110:15: note: expected ‘struct zval *’ but argument is of type ‘struct zval **’
/home/vagrant/src/propro/php_propro.c: In function ‘zim_propro___construct’:
/home/vagrant/src/propro/php_propro.c:505:7: warning: assignment makes pointer from integer without a cast [enabled by default]
/home/vagrant/src/propro/php_propro.c:510:16: warning: assignment makes pointer from integer without a cast [enabled by default]
/home/vagrant/src/propro/php_propro.c: In function ‘zm_startup_propro’:
/home/vagrant/src/propro/php_propro.c:528:4: error: too many arguments to function ‘zend_register_internal_class_ex’
In file included from /usr/local/php70-debug/include/php/main/php.h:39:0,
                 from /home/vagrant/src/propro/php_propro.c:18:
/usr/local/php70-debug/include/php/Zend/zend_API.h:275:28: note: declared here
/home/vagrant/src/propro/php_propro.c:529:48: warning: assignment from incompatible pointer type [enabled by default]
/home/vagrant/src/propro/php_propro.c:531:46: error: ‘ZEND_ACC_FINAL_CLASS’ undeclared (first use in this function)
/home/vagrant/src/propro/php_propro.c:535:41: warning: assignment from incompatible pointer type [enabled by default]
/home/vagrant/src/propro/php_propro.c:536:41: warning: assignment from incompatible pointer type [enabled by default]
/home/vagrant/src/propro/php_propro.c:538:52: warning: assignment from incompatible pointer type [enabled by default]
make: *** [php_propro.lo] Error 1
```