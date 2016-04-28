# Install Gearman #

```
$ sudo apt-get update
$ sudo apt-get install libboost-all-dev gperf libevent-dev uuid-dev
$ cd ~/src
$ wget https://launchpad.net/gearmand/1.2/1.1.12/+download/gearmand-1.1.12.tar.gz
$ tar xzvf gearmand-1.1.12.tar.gz
$ cd gearmand-1.1.12/
$ ./configure
$ make
$ sudo make install
$ sudo ldconfig
```

# Build extension

```
$ cd ~/src
$ git clone https://github.com/mariano/pecl-gearman.git
$ phpize
$ ./configure
$ make
```