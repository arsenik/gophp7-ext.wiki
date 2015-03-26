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
PASS abusing preg_match() [ext/pcre/tests/001.phpt] 
PASS preg_* with bogus vals [ext/pcre/tests/002.phpt] 
PASS abusing preg_match_all() [ext/pcre/tests/003.phpt] 
PASS abusing pcre [ext/pcre/tests/004.phpt] 
PASS abusing preg_match_all() #2 [ext/pcre/tests/005.phpt] 
PASS preg_replace() with array of failing regular expressions [ext/pcre/tests/006.phpt] 
PASS preg_replace_callback() with callback that modifies subject string [ext/pcre/tests/007.phpt] 
PASS Backtracking limit [ext/pcre/tests/backtrack_limit.phpt] 
PASS Bug #20528 (preg_split() drops characters (re-opens Bug #15413)) [ext/pcre/tests/bug20528.phpt] 
PASS Bug #21732 (preg_replace() segfaults with invalid parameters) [ext/pcre/tests/bug21732.phpt] 
PASS Bug #21758 (preg_replace_callback() not working with class methods) [ext/pcre/tests/bug21758.phpt] 
PASS Bug #26927 (preg_quote() does not escape \0) [ext/pcre/tests/bug26927.phpt] 
PASS Bug #27011 (segfault in preg_match_all()) [ext/pcre/tests/bug27011.phpt] 
PASS Bug #27103 (preg_split('//u') incorrectly splits UTF-8 strings into octets) [ext/pcre/tests/bug27103.phpt] 
PASS Bug #34790 (preg_match_all(), named capturing groups, variable assignment/return => crash) [ext/pcre/tests/bug34790.phpt] 
PASS Bug #37800 (preg_replace() limit parameter odd behaviour) [ext/pcre/tests/bug37800.phpt] 
PASS Bug #37911 (preg_replace_callback ignores named groups) [ext/pcre/tests/bug37911.phpt] 
PASS Bug #38600 (infinite loop in pcre with extended class) [ext/pcre/tests/bug38600.phpt] 
PASS Bug #40195 (pcre 6.7 regression) [ext/pcre/tests/bug40195.phpt] 
PASS Bug #40909 (pcre 7.0 regression) [ext/pcre/tests/bug40909.phpt] 
PASS Bug #41050 (pcre 7.0 regression) [ext/pcre/tests/bug41050.phpt] 
PASS Bug #41148 (pcre 7.0 regression) [ext/pcre/tests/bug41148.phpt] 
PASS Bug #41638 (pcre 7.0 regression) [ext/pcre/tests/bug41638.phpt] 
PASS Bug #42298 (pcre gives bogus results with /u) [ext/pcre/tests/bug42298.phpt] 
PASS Bug #42737 (preg_split('//u') triggers a E_NOTICE with newlines) [ext/pcre/tests/bug42737.phpt] 
PASS Bug #42945 (preg_split() swallows part of the string) [ext/pcre/tests/bug42945.phpt] 
PASS Bug #44191 (preg_grep messes up array index) [ext/pcre/tests/bug44191.phpt] 
PASS Bug #44214 (crash with preg_replace_callback() and global variable) [ext/pcre/tests/bug44214.phpt] 
PASS Bug #44214-2 (crash with preg_replace_callback() and global variable) [ext/pcre/tests/bug44214_2.phpt] 
PASS Bug #44925 (preg_grep() modifies input array) [ext/pcre/tests/bug44925.phpt] 
PASS Bug #47229 (preg_quote() doesn't escape -) [ext/pcre/tests/bug47229.phpt] 
PASS Bug #47662 (support more than 127 named subpatterns) [ext/pcre/tests/bug47662.phpt] 
PASS Bug #52732 (Docs say preg_match() returns FALSE on error, but it returns int(0)) [ext/pcre/tests/bug52732.phpt] 
PASS Bug #52971 (PCRE-Meta-Characters not working with utf-8) [ext/pcre/tests/bug52971.phpt] 
PASS Bug #63055 (Segfault in zend_gc with SF2 testsuite) [ext/pcre/tests/bug63055.phpt] 
PASS Bug #67238 Ungreedy and min/max quantifier bug in PCRE 8.34 upstream [ext/pcre/tests/bug67238.phpt] 
PASS Compiled regex cache limit [ext/pcre/tests/cache_limit.phpt] 
PASS Check for JIT enablement status [ext/pcre/tests/check_jit_enabled.phpt] 
PASS Delimiters crash test [ext/pcre/tests/delimiters.phpt] 
PASS D (PCRE_DOLLAR_ENDONLY) modififer [ext/pcre/tests/dollar_endonly.phpt] 
PASS preg_grep() [ext/pcre/tests/grep.phpt] 
PASS preg_grep() 2nd test [ext/pcre/tests/grep2.phpt] 
PASS preg_replace() and invalid UTF8 [ext/pcre/tests/invalid_utf8.phpt] 
PASS preg_replace() and invalid UTF8 offset [ext/pcre/tests/invalid_utf8_offset.phpt] 
SKIP Localized match [ext/pcre/tests/locales.phpt] reason: pt locale not available
PASS Test support for PCRE marks [ext/pcre/tests/marks.phpt] 
PASS preg_match_all() flags [ext/pcre/tests/match_flags.phpt] 
PASS preg_match() flags [ext/pcre/tests/match_flags2.phpt] 
PASS preg_match() flags 3 [ext/pcre/tests/match_flags3.phpt] 
PASS Multi-line match [ext/pcre/tests/multiline.phpt] 
PASS Zero byte test [ext/pcre/tests/null_bytes.phpt] 
PASS Test for pre-defined pcre constants [ext/pcre/tests/pcre.constants.phpt] 
PASS A (PCRE_ANCHORED) modififer [ext/pcre/tests/pcre_anchored.phpt] 
PASS preg_replace() fifth parameter - count [ext/pcre/tests/pcre_count.phpt] 
PASS x (PCRE_EXTENDED) modififer [ext/pcre/tests/pcre_extended.phpt] 
PASS X (PCRE_EXTRA) modififer [ext/pcre/tests/pcre_extra.phpt] 
PASS preg_filter() [ext/pcre/tests/preg_filter.phpt] 
PASS Test preg_grep() function : basic functionality [ext/pcre/tests/preg_grep_basic.phpt] 
PASS Test preg_grep() function : error conditions - wrong numbers of parameters [ext/pcre/tests/preg_grep_error.phpt] 
PASS Test preg_grep() function : error conditions - bad regular expressions [ext/pcre/tests/preg_grep_error1.phpt] 
PASS Test preg_grep() function : error conditions - wrong arg types [ext/pcre/tests/preg_grep_error2.phpt] 
PASS Test preg_grep() function : error conditions -  wrong numbers of parameters [ext/pcre/tests/preg_last_error_error.phpt] 
PASS Test preg_match_all() function : basic functionality [ext/pcre/tests/preg_match_all_basic.phpt] 
PASS Test preg_match_all() function : basic functionality [ext/pcre/tests/preg_match_all_edit_basic.phpt] 
PASS Test preg_match_all() function : error conditions - incorrect number of parameters [ext/pcre/tests/preg_match_all_error.phpt] 
PASS Test preg_match_all() function : error conditions - bad regular expressions [ext/pcre/tests/preg_match_all_error1.phpt] 
PASS Test preg_match_all() function : error conditions - wrong arg types [ext/pcre/tests/preg_match_all_error2.phpt] 
PASS Test preg_match_all() function : error conditions [ext/pcre/tests/preg_match_all_error3.phpt] 
PASS Test preg_match() function : basic functionality [ext/pcre/tests/preg_match_basic.phpt] 
PASS preg_match() single line match with multi-line input [ext/pcre/tests/preg_match_basic_002.phpt] 
PASS Test preg_match() function : basic functionality [ext/pcre/tests/preg_match_basic_edit.phpt] 
PASS Test preg_match() function : error conditions - wrong numbers of parameters [ext/pcre/tests/preg_match_error.phpt] 
PASS Test preg_match() function : error conditions - bad regular expressions [ext/pcre/tests/preg_match_error1.phpt] 
PASS Test preg_match() function : error conditions - wrong arg types [ext/pcre/tests/preg_match_error2.phpt] 
PASS Test preg_match() function : variation [ext/pcre/tests/preg_match_variation1.phpt] 
PASS Test preg_quote() function : basic functionality [ext/pcre/tests/preg_quote_basic.phpt] 
PASS Test preg_quote() function : error conditions  - wrong numbers of parameters [ext/pcre/tests/preg_quote_error.phpt] 
PASS Test preg_quote() function : error conditions - wrong arg types [ext/pcre/tests/preg_quote_error1.phpt] 
PASS preg_replace() [ext/pcre/tests/preg_replace.phpt] 
PASS preg_replace() [ext/pcre/tests/preg_replace2.phpt] 
PASS Test preg_replace() function : basic functionality [ext/pcre/tests/preg_replace_basic.phpt] 
PASS preg_replace_callback() [ext/pcre/tests/preg_replace_callback.phpt] 
PASS preg_replace_callback() 2 [ext/pcre/tests/preg_replace_callback2.phpt] 
PASS preg_replace_callback() 3 [ext/pcre/tests/preg_replace_callback3.phpt] 
PASS preg_replace_callback_array() basic functions [ext/pcre/tests/preg_replace_callback_array.phpt] 
PASS preg_replace_callback_array() errors [ext/pcre/tests/preg_replace_callback_array2.phpt] 
PASS Test preg_replace_callback() function : basic functionality [ext/pcre/tests/preg_replace_callback_basic.phpt] 
PASS Test preg_replace_callback() function : error [ext/pcre/tests/preg_replace_callback_error.phpt] 
PASS Test preg_replace_callback() function : error [ext/pcre/tests/preg_replace_callback_error1.phpt] 
PASS Test preg_replace() function : basic [ext/pcre/tests/preg_replace_edit_basic.phpt] 
PASS Test preg_replace() function : error - incorrect number of parameters [ext/pcre/tests/preg_replace_error.phpt] 
PASS Test preg_replace() function : error - bad regular expressions [ext/pcre/tests/preg_replace_error1.phpt] 
PASS Test preg_replace() function : error conditions - wrong arg types [ext/pcre/tests/preg_replace_error2.phpt] 
PASS Test preg_replace() function : variation both arguments are arrays [ext/pcre/tests/preg_replace_variation1.phpt] 
PASS Test preg_split() function : basic functionality [ext/pcre/tests/preg_split_basic.phpt] 
PASS Test preg_split() function : error conditions - incorrect number of parameters [ext/pcre/tests/preg_split_error.phpt] 
PASS Test preg_split() function : error conditions - bad regular expressions [ext/pcre/tests/preg_split_error1.phpt] 
PASS Test preg_split() function : error conditions - wrong arg types [ext/pcre/tests/preg_split_error2.phpt] 
PASS PCRE Recursion limit [ext/pcre/tests/recursion_limit.phpt] 
PASS preg_split() [ext/pcre/tests/split.phpt] 
PASS preg_split() 2nd test [ext/pcre/tests/split2.phpt] 
PASS Study regex [ext/pcre/tests/study.phpt] 
PASS U (PCRE_UNGREEDY) modififer [ext/pcre/tests/ungreedy.phpt] 
=====================================================================
Number of tests :  103               102
Tests skipped   :    1 (  1.0%) --------
Tests warned    :    0 (  0.0%) (  0.0%)
Tests failed    :    0 (  0.0%) (  0.0%)
Expected fail   :    0 (  0.0%) (  0.0%)
Tests passed    :  102 ( 99.0%) (100.0%)
---------------------------------------------------------------------
Time taken      :    4 seconds
=====================================================================
```