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
PASS token_name() [ext/tokenizer/tests/001.phpt] 
PASS token_get_all() [ext/tokenizer/tests/002.phpt] 
PASS token_get_all() and wrong parameters [ext/tokenizer/tests/003.phpt] 
PASS Bug #26463 (token_get_all() does not correctly handle semicolons after T_END_HEREDOC) [ext/tokenizer/tests/bug26463.phpt] 
PASS Bug #54089 (token_get_all() does not stop after __halt_compiler) [ext/tokenizer/tests/bug54089.phpt] 
PASS Bug 60097: token_get_all fails to lex nested heredoc [ext/tokenizer/tests/bug60097.phpt] 
PASS Bug 67395: token_name() does not return name for T_POW and T_POW_EQUAL token [ext/tokenizer/tests/bug67395.phpt] 
PASS Test token_get_all() function : basic functionality [ext/tokenizer/tests/token_get_all_basic.phpt] 
PASS Test token_get_all() function : error conditions [ext/tokenizer/tests/token_get_all_error.phpt] 
PASS Test token_get_all() function : usage variations - unexpected values for 'source' argument [ext/tokenizer/tests/token_get_all_variation1.phpt] 
PASS Test token_get_all() function : usage variations - with constant tokens [ext/tokenizer/tests/token_get_all_variation10.phpt] 
PASS Test token_get_all() function : usage variations - with control structure tokens [ext/tokenizer/tests/token_get_all_variation11.phpt] 
PASS Test token_get_all() function : usage variations - with predefined language constants [ext/tokenizer/tests/token_get_all_variation12.phpt] 
PASS Test token_get_all() function : usage variations - with class/object constructs [ext/tokenizer/tests/token_get_all_variation13.phpt] 
PASS Test token_get_all() function : usage variations - invalid token values [ext/tokenizer/tests/token_get_all_variation14.phpt] 
PASS Test token_get_all() function : usage variations - heredoc string for 'source' [ext/tokenizer/tests/token_get_all_variation15.phpt] 
PASS Test token_get_all() function : usage variations - with function constructs [ext/tokenizer/tests/token_get_all_variation16.phpt] 
PASS Test token_get_all() function : usage variations - with exception keywords [ext/tokenizer/tests/token_get_all_variation17.phpt] 
PASS Test token_get_all() function : usage variations - with HTML code [ext/tokenizer/tests/token_get_all_variation18.phpt] 
PASS Reconstructing a script using token_get_all() [ext/tokenizer/tests/token_get_all_variation19.phpt] 
PASS Test token_get_all() function : usage variations - with different arithmetic operators [ext/tokenizer/tests/token_get_all_variation2.phpt] 
PASS Test token_get_all() function : usage variations - with logical operators [ext/tokenizer/tests/token_get_all_variation3.phpt] 
PASS Test token_get_all() function : usage variations - with comparison operators [ext/tokenizer/tests/token_get_all_variation4.phpt] 
PASS Test token_get_all() function : usage variations - with assignment operators [ext/tokenizer/tests/token_get_all_variation5.phpt] 
PASS Test token_get_all() function : usage variations - with bitwise operators [ext/tokenizer/tests/token_get_all_variation6.phpt] 
PASS Test token_get_all() function : usage variations - with increment/decrement operators [ext/tokenizer/tests/token_get_all_variation7.phpt] 
PASS Test token_get_all() function : usage variations - with type casting operators [ext/tokenizer/tests/token_get_all_variation8.phpt] 
PASS Test token_get_all() function : usage variations - with different types of comments [ext/tokenizer/tests/token_get_all_variation9.phpt] 
=====================================================================
Number of tests :   28                28
Tests skipped   :    0 (  0.0%) --------
Tests warned    :    0 (  0.0%) (  0.0%)
Tests failed    :    0 (  0.0%) (  0.0%)
Expected fail   :    0 (  0.0%) (  0.0%)
Tests passed    :   28 (100.0%) (100.0%)
---------------------------------------------------------------------
Time taken      :    1 seconds
=====================================================================
```