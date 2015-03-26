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
PASS Test pcntl wait functionality [ext/pcntl/tests/001.phpt] 
PASS pcntl: pcntl_sigprocmask(), pcntl_sigwaitinfo(), pcntl_sigtimedwait() [ext/pcntl/tests/002.phpt] 
PASS pcntl: SIG_BLOCK, SIG_UNBLOCK, SIG_SETMASK [ext/pcntl/tests/003.phpt] 
PASS Bug #47566 (return value of pcntl_wexitstatus()) [ext/pcntl/tests/bug47566.phpt] 
PASS pcntl_alarm() [ext/pcntl/tests/pcntl_alarm.phpt] 
PASS pcntl_exec() [ext/pcntl/tests/pcntl_exec.phpt] 
PASS pcntl_exec() 2 [ext/pcntl/tests/pcntl_exec_2.phpt] 
PASS pcntl_exec() 3 [ext/pcntl/tests/pcntl_exec_3.phpt] 
PASS Test function pcntl_fork() by calling it with its expected arguments [ext/pcntl/tests/pcntl_fork_basic.phpt] 
PASS Test function pcntl_fork() by testing the process isolation in the forking hierarchy father -> son -> grandson where father can not knows his grandson [ext/pcntl/tests/pcntl_fork_variation.phpt] 
PASS Test pcntl_get_last_error() [ext/pcntl/tests/pcntl_get_last_error.phpt] 
PASS pcntl_signal() [ext/pcntl/tests/pcntl_signal.phpt] 
PASS pcnt_signal_dispatch() [ext/pcntl/tests/pcntl_signal_dispatch.phpt] 
PASS pcntl_wait() [ext/pcntl/tests/pcntl_wait.phpt] 
PASS Closures as a signal handler [ext/pcntl/tests/signal_closure_handler.phpt] 
=====================================================================
Number of tests :   15                15
Tests skipped   :    0 (  0.0%) --------
Tests warned    :    0 (  0.0%) (  0.0%)
Tests failed    :    0 (  0.0%) (  0.0%)
Expected fail   :    0 (  0.0%) (  0.0%)
Tests passed    :   15 (100.0%) (100.0%)
---------------------------------------------------------------------
Time taken      :    4 seconds
=====================================================================
```