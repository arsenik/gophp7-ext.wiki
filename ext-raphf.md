## PHP Version
```
$ php --version
PHP 7.0.0-dev (cli) (built: Feb 27 2015 20:41:42) (DEBUG)
Copyright (c) 1997-2015 The PHP Group
Zend Engine v3.0.0-dev, Copyright (c) 1998-2015 Zend Technologies
    with Zend OPcache v7.0.4-dev, Copyright (c) 1999-2015, by Zend Technologies
```

## Build log
```
$ make
/bin/bash /home/vagrant/src/raphf/libtool --mode=compile cc  -I. -I/home/vagrant/src/raphf -DPHP_ATOM_INC -I/home/vagrant/src/raphf/include -I/home/vagrant/src/raphf/main -I/home/vagrant/src/raphf -I/usr/local/php70-debug/include/php -I/usr/local/php70-debug/include/php/main -I/usr/local/php70-debug/include/php/TSRM -I/usr/local/php70-debug/include/php/Zend -I/usr/local/php70-debug/include/php/ext -I/usr/local/php70-debug/include/php/ext/date/lib  -DHAVE_CONFIG_H  -g -O0   -c /home/vagrant/src/raphf/php_raphf.c -o php_raphf.lo
mkdir .libs
 cc -I. -I/home/vagrant/src/raphf -DPHP_ATOM_INC -I/home/vagrant/src/raphf/include -I/home/vagrant/src/raphf/main -I/home/vagrant/src/raphf -I/usr/local/php70-debug/include/php -I/usr/local/php70-debug/include/php/main -I/usr/local/php70-debug/include/php/TSRM -I/usr/local/php70-debug/include/php/Zend -I/usr/local/php70-debug/include/php/ext -I/usr/local/php70-debug/include/php/ext/date/lib -DHAVE_CONFIG_H -g -O0 -c /home/vagrant/src/raphf/php_raphf.c  -fPIC -DPIC -o .libs/php_raphf.o
/home/vagrant/src/raphf/php_raphf.c: In function ‘php_persistent_handle_list_init’:
/home/vagrant/src/raphf/php_raphf.c:132:2: error: void value not ignored as it ought to be
/home/vagrant/src/raphf/php_raphf.c: In function ‘php_persistent_handle_apply_stat’:
/home/vagrant/src/raphf/php_raphf.c:153:31: error: ‘zend_hash_key’ has no member named ‘arKey’
/home/vagrant/src/raphf/php_raphf.c:153:43: error: ‘zend_hash_key’ has no member named ‘nKeyLength’
/home/vagrant/src/raphf/php_raphf.c: In function ‘php_persistent_handle_apply_statall’:
/home/vagrant/src/raphf/php_raphf.c:169:4: warning: passing argument 2 of ‘zend_hash_apply_with_arguments’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/raphf/php_raphf.c:17:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:134:15: note: expected ‘apply_func_args_t’ but argument is of type ‘int (*)(void *, int,  struct __va_list_tag *, struct zend_hash_key *)’
/home/vagrant/src/raphf/php_raphf.c:170:30: error: ‘zend_hash_key’ has no member named ‘arKey’
/home/vagrant/src/raphf/php_raphf.c:170:42: error: ‘zend_hash_key’ has no member named ‘nKeyLength’
/home/vagrant/src/raphf/php_raphf.c:171:4: error: too many arguments to function ‘zend_symtable_update’
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/raphf/php_raphf.c:17:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:298:33: note: declared here
/home/vagrant/src/raphf/php_raphf.c: In function ‘php_persistent_handle_apply_cleanup’:
/home/vagrant/src/raphf/php_raphf.c:194:4: warning: passing argument 2 of ‘zend_hash_apply_with_argument’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/raphf/php_raphf.c:17:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:133:15: note: expected ‘apply_func_arg_t’ but argument is of type ‘int (*)(void *, void *)’
/home/vagrant/src/raphf/php_raphf.c: In function ‘php_persistent_handle_list_dtor’:
/home/vagrant/src/raphf/php_raphf.c:215:4: warning: passing argument 2 of ‘zend_hash_apply_with_argument’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/raphf/php_raphf.c:17:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:133:15: note: expected ‘apply_func_arg_t’ but argument is of type ‘int (*)(void *, void *)’
/home/vagrant/src/raphf/php_raphf.c: In function ‘php_persistent_handle_list_find’:
/home/vagrant/src/raphf/php_raphf.c:244:4: warning: passing argument 2 of ‘zend_symtable_find’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/raphf/php_raphf.c:17:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:346:33: note: expected ‘struct zend_string *’ but argument is of type ‘const char *’
/home/vagrant/src/raphf/php_raphf.c:244:4: error: too many arguments to function ‘zend_symtable_find’
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/raphf/php_raphf.c:17:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:346:33: note: declared here
/home/vagrant/src/raphf/php_raphf.c:243:14: warning: initialization makes integer from pointer without a cast [enabled by default]
/home/vagrant/src/raphf/php_raphf.c:256:5: warning: passing argument 2 of ‘zend_symtable_update’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/raphf/php_raphf.c:17:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:298:33: note: expected ‘struct zend_string *’ but argument is of type ‘const char *’
/home/vagrant/src/raphf/php_raphf.c:256:5: warning: passing argument 3 of ‘zend_symtable_update’ makes pointer from integer without a cast [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/raphf/php_raphf.c:17:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:298:33: note: expected ‘struct zval *’ but argument is of type ‘size_t’
/home/vagrant/src/raphf/php_raphf.c:256:5: error: too many arguments to function ‘zend_symtable_update’
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/raphf/php_raphf.c:17:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:298:33: note: declared here
/home/vagrant/src/raphf/php_raphf.c:254:6: warning: assignment makes integer from pointer without a cast [enabled by default]
/home/vagrant/src/raphf/php_raphf.c: In function ‘php_persistent_handle_apply_cleanup_all’:
/home/vagrant/src/raphf/php_raphf.c:282:6: warning: passing argument 2 of ‘zend_hash_apply_with_argument’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/raphf/php_raphf.c:17:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:133:15: note: expected ‘apply_func_arg_t’ but argument is of type ‘int (*)(void *, void *)’
/home/vagrant/src/raphf/php_raphf.c:286:5: warning: passing argument 2 of ‘zend_hash_apply_with_argument’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/raphf/php_raphf.c:17:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:133:15: note: expected ‘apply_func_arg_t’ but argument is of type ‘int (*)(void *, void *)’
/home/vagrant/src/raphf/php_raphf.c: In function ‘php_persistent_handle_hash_dtor’:
/home/vagrant/src/raphf/php_raphf.c:299:4: warning: passing argument 2 of ‘zend_hash_apply_with_argument’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/raphf/php_raphf.c:17:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:133:15: note: expected ‘apply_func_arg_t’ but argument is of type ‘int (*)(void *, void *)’
/home/vagrant/src/raphf/php_raphf.c: In function ‘php_persistent_handle_provide’:
/home/vagrant/src/raphf/php_raphf.c:319:6: warning: passing argument 2 of ‘zend_symtable_update’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/raphf/php_raphf.c:17:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:298:33: note: expected ‘struct zend_string *’ but argument is of type ‘const char *’
/home/vagrant/src/raphf/php_raphf.c:319:6: warning: passing argument 3 of ‘zend_symtable_update’ makes pointer from integer without a cast [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/raphf/php_raphf.c:17:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:298:33: note: expected ‘struct zval *’ but argument is of type ‘size_t’
/home/vagrant/src/raphf/php_raphf.c:319:6: error: too many arguments to function ‘zend_symtable_update’
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/raphf/php_raphf.c:17:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:298:33: note: declared here
/home/vagrant/src/raphf/php_raphf.c:317:11: warning: assignment makes integer from pointer without a cast [enabled by default]
/home/vagrant/src/raphf/php_raphf.c: In function ‘php_persistent_handle_concede’:
/home/vagrant/src/raphf/php_raphf.c:344:4: warning: passing argument 2 of ‘zend_symtable_find’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/raphf/php_raphf.c:17:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:346:33: note: expected ‘struct zend_string *’ but argument is of type ‘const char *’
/home/vagrant/src/raphf/php_raphf.c:344:4: error: too many arguments to function ‘zend_symtable_find’
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/raphf/php_raphf.c:17:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:346:33: note: declared here
/home/vagrant/src/raphf/php_raphf.c:343:9: warning: assignment makes integer from pointer without a cast [enabled by default]
/home/vagrant/src/raphf/php_raphf.c: In function ‘php_persistent_handle_acquire’:
/home/vagrant/src/raphf/php_raphf.c:400:63: error: macro "zend_hash_get_current_key" passed 4 arguments, but takes just 3
/home/vagrant/src/raphf/php_raphf.c:400:9: error: ‘zend_hash_get_current_key’ undeclared (first use in this function)
/home/vagrant/src/raphf/php_raphf.c:400:9: note: each undeclared identifier is reported only once for each function it appears in
/home/vagrant/src/raphf/php_raphf.c:401:68: error: macro "zend_hash_get_current_data" passed 2 arguments, but takes just 1
/home/vagrant/src/raphf/php_raphf.c:401:8: error: ‘zend_hash_get_current_data’ undeclared (first use in this function)
/home/vagrant/src/raphf/php_raphf.c:402:7: error: ‘HASH_KEY_NON_EXISTANT’ undeclared (first use in this function)
/home/vagrant/src/raphf/php_raphf.c: In function ‘php_persistent_handle_release’:
/home/vagrant/src/raphf/php_raphf.c:463:26: error: macro "zend_hash_next_index_insert" passed 4 arguments, but takes just 2
/home/vagrant/src/raphf/php_raphf.c:462:4: error: ‘zend_hash_next_index_insert’ undeclared (first use in this function)
/home/vagrant/src/raphf/php_raphf.c: In function ‘php_persistent_handle_cleanup’:
/home/vagrant/src/raphf/php_raphf.c:480:5: warning: passing argument 2 of ‘zend_symtable_find’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/raphf/php_raphf.c:17:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:346:33: note: expected ‘struct zend_string *’ but argument is of type ‘const char *’
/home/vagrant/src/raphf/php_raphf.c:480:5: error: too many arguments to function ‘zend_symtable_find’
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/raphf/php_raphf.c:17:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:346:33: note: declared here
/home/vagrant/src/raphf/php_raphf.c:479:6: warning: assignment makes integer from pointer without a cast [enabled by default]
/home/vagrant/src/raphf/php_raphf.c:489:8: warning: passing argument 2 of ‘zend_hash_apply_with_argument’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/raphf/php_raphf.c:17:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:133:15: note: expected ‘apply_func_arg_t’ but argument is of type ‘int (*)(void *, void *)’
/home/vagrant/src/raphf/php_raphf.c:494:7: warning: passing argument 2 of ‘zend_hash_apply_with_argument’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/raphf/php_raphf.c:17:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:133:15: note: expected ‘apply_func_arg_t’ but argument is of type ‘int (*)(void *, void *)’
/home/vagrant/src/raphf/php_raphf.c:501:5: warning: passing argument 2 of ‘zend_hash_apply_with_arguments’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/raphf/php_raphf.c:17:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:134:15: note: expected ‘apply_func_args_t’ but argument is of type ‘int (*)(void *, int,  struct __va_list_tag *, struct zend_hash_key *)’
/home/vagrant/src/raphf/php_raphf.c: In function ‘php_persistent_handle_statall’:
/home/vagrant/src/raphf/php_raphf.c:514:5: warning: passing argument 2 of ‘zend_hash_apply_with_arguments’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/raphf/php_raphf.c:17:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:134:15: note: expected ‘apply_func_args_t’ but argument is of type ‘int (*)(void *, int,  struct __va_list_tag *, struct zend_hash_key *)’
/home/vagrant/src/raphf/php_raphf.c: In function ‘zm_globals_ctor_raphf’:
/home/vagrant/src/raphf/php_raphf.c:585:2: warning: passing argument 3 of ‘_zend_hash_init’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/raphf/php_raphf.c:17:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:58:15: note: expected ‘dtor_func_t’ but argument is of type ‘void (*)(void *)’
/home/vagrant/src/raphf/php_raphf.c:590:5: error: too many arguments to function ‘zend_hash_copy’
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/raphf/php_raphf.c:17:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:201:15: note: declared here
/home/vagrant/src/raphf/php_raphf.c: In function ‘php_persistent_handle_apply_info_ex’:
/home/vagrant/src/raphf/php_raphf.c:623:39: error: ‘zend_hash_key’ has no member named ‘arKey’
/home/vagrant/src/raphf/php_raphf.c:623:51: error: ‘zend_hash_key’ has no member named ‘arKey’
/home/vagrant/src/raphf/php_raphf.c: In function ‘php_persistent_handle_apply_info’:
/home/vagrant/src/raphf/php_raphf.c:634:4: warning: passing argument 2 of ‘zend_hash_apply_with_arguments’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/raphf/php_raphf.c:17:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:134:15: note: expected ‘apply_func_args_t’ but argument is of type ‘int (*)(void *, int,  struct __va_list_tag *, struct zend_hash_key *)’
/home/vagrant/src/raphf/php_raphf.c: In function ‘zm_info_raphf’:
/home/vagrant/src/raphf/php_raphf.c:658:4: warning: passing argument 2 of ‘zend_hash_apply_with_arguments’ from incompatible pointer type [enabled by default]
In file included from /usr/local/php70-debug/include/php/Zend/zend.h:34:0,
                 from /usr/local/php70-debug/include/php/main/php.h:35,
                 from /home/vagrant/src/raphf/php_raphf.c:17:
/usr/local/php70-debug/include/php/Zend/zend_hash.h:134:15: note: expected ‘apply_func_args_t’ but argument is of type ‘int (*)(void *, int,  struct __va_list_tag *, struct zend_hash_key *)’
make: *** [php_raphf.lo] Error 1
```