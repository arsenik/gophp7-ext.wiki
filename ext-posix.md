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
PASS posix_access() with bogus paths [ext/posix/tests/001.phpt] 
SKIP Test posix_access() function test [ext/posix/tests/posix_access.phpt] reason: Safe mode is no longer available.
SKIP Test posix_access() function test error conditions [ext/posix/tests/posix_access_error_modes.phpt] reason: Safe mode is no longer available.
SKIP Test posix_access() function : parameter validation [ext/posix/tests/posix_access_error_wrongparams.phpt] reason: Safe mode is no longer available.
SKIP Test posix_access() with safe_mode enabled. [ext/posix/tests/posix_access_safemode.phpt] reason: Safe mode is no longer available.
PASS Test posix_ctermid() [ext/posix/tests/posix_ctermid.phpt] 
PASS Test function posix_ctermid() by calling it with its expected arguments [ext/posix/tests/posix_ctermid_basic.phpt] 
PASS Test function posix_ctermid() by calling it more than or less than its expected arguments [ext/posix/tests/posix_ctermid_error.phpt] 
PASS Test function posix_errno() by calling it with its expected arguments [ext/posix/tests/posix_errno_basic.phpt] 
PASS Test function posix_errno() by calling it with its expected arguments [ext/posix/tests/posix_errno_error.phpt] 
PASS Test function posix_errno() by calling it with with permission error [ext/posix/tests/posix_errno_variation1.phpt] 
PASS Test function posix_errno() by calling it with its expected arguments [ext/posix/tests/posix_errno_variation2.phpt] 
PASS Test posix_get_last_error() function : error conditions [ext/posix/tests/posix_get_last_error_error.phpt] 
PASS posix_getcwd(): Basic tests [ext/posix/tests/posix_getcwd.phpt] 
PASS posix_getcwd(): Basic tests [ext/posix/tests/posix_getcwd_basic.phpt] 
PASS Test function posix_getegid() by calling it with its expected arguments [ext/posix/tests/posix_getegid_basic.phpt] 
PASS Test function posix_geteuid() by calling it with its expected arguments [ext/posix/tests/posix_geteuid_basic.phpt] 
PASS Test function posix_geteuid() by calling it more than or less than its expected arguments [ext/posix/tests/posix_geteuid_error1.phpt] 
PASS Test posix_getgid() function : error conditions [ext/posix/tests/posix_getgid_error.phpt] 
PASS Test posix_getgrgid(). [ext/posix/tests/posix_getgrgid.phpt] 
PASS Test posix_getgrgid() function : basic functionality [ext/posix/tests/posix_getgrgid_basic.phpt] 
PASS Test posix_getgrgid() function : error conditions [ext/posix/tests/posix_getgrgid_error.phpt] 
SKIP Test return values of posix_getgrgid() on MacOSX. [ext/posix/tests/posix_getgrgid_macosx.phpt] reason: This test requires MacOSX/Darwin.
SKIP Test posix_getgrgid() function : usage variations  - parameter types [ext/posix/tests/posix_getgrgid_variation.phpt] reason: - 32-bit only
PASS Test parameters on posix_getgrgid(). [ext/posix/tests/posix_getgrgid_wrongparams.phpt] 
PASS Test posix_getgroups() function : basic functionality [ext/posix/tests/posix_getgroups_basic.phpt] 
PASS Test posix_getpgid() function : basic functionality [ext/posix/tests/posix_getpgid_basic.phpt] 
PASS Test posix_getpgid() function : error conditions [ext/posix/tests/posix_getpgid_error.phpt] 
SKIP Test posix_getpgid() function : variation [ext/posix/tests/posix_getpgid_variation.phpt] reason: - 32-bit only
PASS Test posix_getpgrp() function : basic functionality [ext/posix/tests/posix_getpgrp_basic.phpt] 
PASS Test posix_getpgrp() function : error conditions [ext/posix/tests/posix_getpgrp_error.phpt] 
PASS Test posix_getpid() function : basic functionality [ext/posix/tests/posix_getpid_basic.phpt] 
PASS Test posix_getpid() function : error conditions [ext/posix/tests/posix_getpid_error.phpt] 
PASS Test posix_getppid() function : basic functionality [ext/posix/tests/posix_getppid_basic.phpt] 
PASS Test posix_getppid() function : error conditions [ext/posix/tests/posix_getppid_error.phpt] 
PASS Test posix_getpwuid() function : basic functionality [ext/posix/tests/posix_getpwuid_basic.phpt] 
PASS Test posix_getpwuid() function : error conditions [ext/posix/tests/posix_getpwuid_error.phpt] 
SKIP Test posix_getpwuid() function : usage variations  - parameter types [ext/posix/tests/posix_getpwuid_variation.phpt] reason: - 32-bit only
PASS posix_getrlimit(): Basic tests [ext/posix/tests/posix_getrlimit.phpt] 
PASS posix_getrlimit(): Basic tests [ext/posix/tests/posix_getrlimit_basic.phpt] 
PASS Test posix_getsid() function test [ext/posix/tests/posix_getsid.phpt] 
PASS Test posix_getsid() function : basic functionality [ext/posix/tests/posix_getsid_basic.phpt] 
PASS Test posix_getsid() function : error conditions [ext/posix/tests/posix_getsid_error.phpt] 
PASS Test posix_getuid() function : error conditions [ext/posix/tests/posix_getuid_error.phpt] 
PASS posix_initgroups(): Basic tests [ext/posix/tests/posix_initgroups.phpt] 
PASS posix_initgroups(): Basic tests [ext/posix/tests/posix_initgroups_basic.phpt] 
PASS posix_isatty(): Basic tests [ext/posix/tests/posix_isatty.phpt] 
PASS Test posix_kill(), posix_get_last_error and posix_strerror() functions : basic functionality [ext/posix/tests/posix_kill_basic.phpt] 
PASS Test posix_kill() function : error conditions [ext/posix/tests/posix_kill_error.phpt] 
SKIP Test posix_kill() function : usage variations  - first parameter type [ext/posix/tests/posix_kill_variation1.phpt] reason: - 32-bit only
SKIP Test posix_kill() function : usage variations  - second parameter type [ext/posix/tests/posix_kill_variation2.phpt] reason: - 32-bit only
SKIP Test posix_mkfifo() with safe_mode. [ext/posix/tests/posix_mkfifo_safemode.phpt] reason: Safe mode is no longer available.
PASS Test parameter validation in posix_mkfifo(). [ext/posix/tests/posix_mkfifo_wrongparams.phpt] 
PASS posix_mknod(): Basic tests [ext/posix/tests/posix_mknod.phpt] 
PASS posix_mknod(): Basic tests [ext/posix/tests/posix_mknod_basic.phpt] 
PASS Test function posix_seteuid() by calling it with its expected arguments [ext/posix/tests/posix_seteuid_basic.phpt] 
PASS Test function posix_seteuid() by calling it more than or less than its expected arguments [ext/posix/tests/posix_seteuid_error.phpt] 
PASS Test function posix_seteuid() by substituting argument 1 with object values. [ext/posix/tests/posix_seteuid_error2.phpt] 
PASS Test function posix_seteuid() by substituting argument 1 with array values. [ext/posix/tests/posix_seteuid_variation1.phpt] 
PASS Test function posix_seteuid() by substituting argument 1 with boolean values. [ext/posix/tests/posix_seteuid_variation2.phpt] 
PASS Test function posix_seteuid() by substituting argument 1 with emptyUnsetUndefNull values. [ext/posix/tests/posix_seteuid_variation3.phpt] 
SKIP Test function posix_seteuid() by substituting argument 1 with float values. [ext/posix/tests/posix_seteuid_variation4.phpt] reason: - 32-bit only
PASS Test function posix_seteuid() by substituting argument 1 with int values. [ext/posix/tests/posix_seteuid_variation5.phpt] 
PASS Test function posix_seteuid() by substituting argument 1 with string values. [ext/posix/tests/posix_seteuid_variation6.phpt] 
PASS Test function posix_setgid() by calling it with its expected arguments [ext/posix/tests/posix_setgid_basic.phpt] 
PASS Test function posix_setgid() by calling it more than or less than its expected arguments. [ext/posix/tests/posix_setgid_error.phpt] 
PASS Test function posix_setgid() by substituting argument 1 with array values. [ext/posix/tests/posix_setgid_variation1.phpt] 
PASS Test function posix_setgid() by substituting argument 1 with boolean values. [ext/posix/tests/posix_setgid_variation2.phpt] 
PASS Test function posix_setgid() by substituting argument 1 with emptyUnsetUndefNull values. [ext/posix/tests/posix_setgid_variation3.phpt] 
SKIP Test function posix_setgid() by substituting argument 1 with float values. [ext/posix/tests/posix_setgid_variation4.phpt] reason: - 32-bit only
PASS Test function posix_setgid() by substituting argument 1 with int values. [ext/posix/tests/posix_setgid_variation5.phpt] 
PASS Test function posix_setgid() by substituting argument 1 with object values. [ext/posix/tests/posix_setgid_variation6.phpt] 
PASS Test function posix_setgid() by substituting argument 1 with string values. [ext/posix/tests/posix_setgid_variation7.phpt] 
PASS Test function posix_setuid() by calling it with its expected arguments [ext/posix/tests/posix_setuid_basic.phpt] 
PASS Test function posix_setuid() by calling it more than or less than its expected arguments [ext/posix/tests/posix_setuid_error.phpt] 
PASS Test function posix_setuid() by substituting argument 1 with object values. [ext/posix/tests/posix_setuid_error2.phpt] 
PASS Test function posix_setuid() by substituting argument 1 with array values. [ext/posix/tests/posix_setuid_variation1.phpt] 
PASS Test function posix_setuid() by substituting argument 1 with boolean values. [ext/posix/tests/posix_setuid_variation2.phpt] 
PASS Test function posix_setuid() by substituting argument 1 with emptyUnsetUndefNull values. [ext/posix/tests/posix_setuid_variation3.phpt] 
SKIP Test function posix_setuid() by substituting argument 1 with float values. [ext/posix/tests/posix_setuid_variation4.phpt] reason: - 32-bit only
PASS Test function posix_setuid() by substituting argument 1 with int values. [ext/posix/tests/posix_setuid_variation5.phpt] 
PASS Test function posix_setuid() by substituting argument 1 with string values. [ext/posix/tests/posix_setuid_variation6.phpt] 
PASS Test posix_strerror() function : error conditions [ext/posix/tests/posix_strerror_error.phpt] 
SKIP Test posix_strerror() function : usage variations [ext/posix/tests/posix_strerror_variation1.phpt] reason: - 32-bit only
PASS Test posix_times() [ext/posix/tests/posix_times.phpt] 
PASS Test posix_times() function : basic functionality [ext/posix/tests/posix_times_basic.phpt] 
PASS Test posix_times() function : error conditions [ext/posix/tests/posix_times_error.phpt] 
PASS Test posix_ttyname() [ext/posix/tests/posix_ttyname.phpt] 
PASS Test function posix_ttyname() by calling it more than or less than its expected arguments [ext/posix/tests/posix_ttyname_error.phpt] 
PASS Test posix_ttyname() with wrong parameters [ext/posix/tests/posix_ttyname_error_wrongparams.phpt] 
PASS Test function posix_ttyname() by substituting argument 1 with array values. [ext/posix/tests/posix_ttyname_variation1.phpt] 
PASS Test function posix_ttyname() by substituting argument 1 with boolean values. [ext/posix/tests/posix_ttyname_variation2.phpt] 
PASS Test function posix_ttyname() by substituting argument 1 with emptyUnsetUndefNull values. [ext/posix/tests/posix_ttyname_variation3.phpt] 
PASS Test function posix_ttyname() by substituting argument 1 with float values. [ext/posix/tests/posix_ttyname_variation4.phpt] 
PASS Test function posix_ttyname() by substituting argument 1 with int values. [ext/posix/tests/posix_ttyname_variation5.phpt] 
PASS Test function posix_ttyname() by substituting argument 1 with object values. [ext/posix/tests/posix_ttyname_variation6.phpt] 
PASS Test function posix_ttyname() by substituting argument 1 with string values. [ext/posix/tests/posix_ttyname_variation7.phpt] 
PASS Test posix_uname() function : basic functionality [ext/posix/tests/posix_uname_basic.phpt] 
PASS Test posix_uname() function : error conditions [ext/posix/tests/posix_uname_error.phpt] 
=====================================================================
Number of tests :   99                84
Tests skipped   :   15 ( 15.2%) --------
Tests warned    :    0 (  0.0%) (  0.0%)
Tests failed    :    0 (  0.0%) (  0.0%)
Expected fail   :    0 (  0.0%) (  0.0%)
Tests passed    :   84 ( 84.8%) (100.0%)
---------------------------------------------------------------------
Time taken      :    2 seconds
=====================================================================
```