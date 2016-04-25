# Extensions Catalog

This page holds everything we know about every extension we know about.  Instructions for working with this page can be found [on our main website](http://gophp7.org/gophp7-ext/extensions-catalog.html).

**If this page is annoyingly narrow to read, try this: [https://github.com/xthexder/wide-github](https://github.com/xthexder/wide-github)**

## Core Extensions

| Name | Homepage/location | [Has maintainers](http://gophp7.org/gophp7-ext/extensions-catalog.html#contacting-maintainers) | [Has tests](http://gophp7.org/gophp7-ext/extensions-catalog.html#has-tests) | [Has docs](http://gophp7.org/gophp7-ext/extensions-catalog.html#has-documentation) | [Works on PHP5](http://gophp7.org/gophp7-ext/extensions-catalog.html#works-on-php5) | [Works on PHP7](http://gophp7.org/gophp7-ext/extensions-catalog.html#works-on-php7) | [Is good on PHP 7](http://gophp7.org/gophp7-ext/extensions-catalog.html#is-good-on-php) | Details |
|----------------|-------|--------|--------|-----------|----------|---------|-------------------------------------------------------|---------|
| BC Math | [php.net](http://php.net/manual/en/book.bc.php) |  | yes | yes | yes | yes | yes |  |
| Bzip2 | [homepage](http://www.bzip.org/), [php.net](http://php.net/manual/en/book.bzip2.php) |  | yes | yes | yes | yes | yes |  |
| Calendar | [php.net](http://php.net/manual/en/book.calendar.php) |  | yes | yes | yes | yes | yes | [ext-calendar](ext-calendar) |
| COM | [php.net](http://php.net/manual/en/book.com.php) |  |  |  | yes |  |  |  |
| Ctype | [php.net](http://php.net/manual/en/book.ctype.php) |  | yes | yes | yes | yes | yes |  |
| Curl | [homepage](http://curl.haxx.se/), [php.net](http://php.net/manual/en/book.curl.php) |  | yes | yes | yes | yes | yes |  |
| Date/Time | [php.net](http://php.net/manual/en/book.datetime.php) |  | yes | yes | yes | yes | yes | [ext-datetime](ext-datetime) (same issues as in PHP 5, and *not* simple) |
| DBA | [php.net](http://php.net/manual/en/book.dba.php) |  | yes | yes | yes | yes | no | [ext-dba](ext-dba) |
| DOM | [php.net](http://php.net/manual/en/book.dom.php) |  | yes | yes | yes | yes | yes | depends on ext-libxml |
| Enchant | [homepage](http://www.abisource.com/projects/enchant/), [php.net](http://php.net/manual/en/book.enchant.php) | yes | yes | yes | yes | yes | yes | [ext-enchant](ext-enchant) |
| ~~POSIX Regex~~ | [php.net](http://php.net/manual/en/book.regex.php) |  |  |  | yes |  |  | [Will be removed](https://wiki.php.net/rfc/remove_deprecated_functionality_in_php7) |
| Exif | [php.net](http://php.net/manual/en/book.exif.php) |  | yes | yes | yes | yes | yes |  |
| File Information | [php.net](http://php.net/manual/en/book.fileinfo.php) |  | yes | yes | yes | yes | yes |  |
| Filter | [php.net](http://php.net/manual/en/book.filter.php) |  | yes | yes | yes | yes | no |  |
| FTP | [php.net](http://php.net/manual/en/book.ftp.php) |  | yes | yes | yes | yes | yes |  |
| GD | [homepage](http://www.boutell.com/gd/), [php.net](http://php.net/manual/en/book.image.php) |  | yes | yes | yes | yes | yes |  |
| Gettext | [php.net](http://php.net/manual/en/book.gettext.php) |  | yes | yes | yes | yes | yes |  |
| GMP | [homepage](https://gmplib.org/), [php.net](http://php.net/manual/en/book.gmp.php) |  | yes | yes | yes | yes | no | |
| hash | [php.net](http://php.net/manual/en/book.hash.php) |  | yes | yes | yes | yes | yes |  |
| iconv | [php.net](http://php.net/manual/en/book.iconv.php) |  | yes | yes | yes | yes | yes |  |
| IMAP | [php.net](http://php.net/manual/en/book.imap.php) |  | yes | yes | yes | yes | yes |  |
| interbase | [php.net](http://php.net/manual/en/intro.ibase.php) |  | yes | yes | yes | yes | no | Appears active [on github](https://github.com/php/php-src/commits/master/ext/interbase). Builds, but all tests fail. |
| intl | [php.net](http://php.net/manual/en/book.intl.php) |  | yes | yes | yes | yes | yes |  |
| json | [php.net](http://php.net/manual/en/book.json.php)  |  | yes | yes | yes | yes | yes |  |
| ldap | [php.net](http://php.net/manual/en/book.ldap.php) | yes | yes |  | yes | yes | no |  |
| libxml | [php.net](http://php.net/manual/en/book.libxml.php)  |  | yes | yes | yes | yes | yes | [ext-libxml](ext-libxml) |
| mbstring | [php.net](http://php.net/manual/en/book.mbstring.php) |  | yes | yes | yes | yes | yes | [ext-mbstring](ext-mbstring) |
| mcrypt | [php.net](http://php.net/manual/en/book.mcrypt.php) |  | yes | yes | yes | yes | yes | [will/should be refactored](https://twitter.com/ircmaxell/status/564919926700658689), [libmcrypt is abandoned since 2003](http://thefsb.tumblr.com/post/110639027905/custodians-of-php-vote-to-keep-a-crypto-lib)
| ~~mysql~~ | [php.net](http://php.net/manual/en/book.mysql.php) |  |  |  | yes |  |  | [Will be removed from Core](https://wiki.php.net/rfc/remove_deprecated_functionality_in_php7) |
| mysqli | [php.net](http://php.net/manual/en/book.mysqli.php) |  | yes | yes | yes | yes | yes | [ext-mysqli](ext-mysqli) |
| mysqlnd | [php.net](http://php.net/manual/en/book.mysqlnd.php) |  | yes | yes | yes | yes | yes |  |
| oci8 | [php.net](http://php.net/manual/en/book.oci8.php) |  yes | yes | yes | yes | yes |  | Oracle OCI8. Most tests pass on PHP 7 |
| oci8_11g | [php.net](http://php.net/manual/en/book.oci8.php) |  |  |  | yes |  |  | Oracle OCI8 - used with Oracle 11gR2 Instant Client on Windows |
| odbc | [php.net](http://php.net/manual/en/book.uodbc.php) |  |  |  | yes | yes |  | ODBC support is built in, so no dll is needed for it. | 
| opcache | [php.net](htthttp://devel-m6w6.rhcloud.com/mdref/apfdp://php.net/manual/en/book.opcache.php) |  | yes | yes | yes | yes | yes | [ext-opcache](ext-opcache) |
| openssl | [php.net](http://php.net/manual/en/book.openssl.php) |  | yes | yes | yes | yes | no | [ext-openssl](ext-openssl) |
| pcntl | [php.net](http://php.net/manual/en/book.pcntl.php) |  | yes | yes | yes | yes | yes | [ext-pcntl](ext-pcntl) |
| pcre | [php.net](http://php.net/manual/en/book.pcre.php)  |  | yes | yes | yes | yes | yes | [ext-pcre](ext-pcre) |
| pdo | [php.net](http://php.net/manual/en/book.pdo.php) |  | yes |yes  | yes | yes | yes |  |
| pdo_dblib |  |  |  |  | yes |  |  |  |
| pdo_firebird | [php.net](http://php.net/manual/en/ref.pdo-firebird.php) |  |  |  | yes |  |  |  |
| pdo_mysql | [php.net](http://php.net/manual/en/ref.pdo-mysql.php) |  | yes | yes | yes | yes | yes | [ext-pdo_mysql](ext-pdo-mysql) |
| pdo_oci | [php.net](http://php.net/manual/en/ref.pdo-oci.php) | yes |yes  | yes | yes | yes | yes | |
| pdo_odbc | [php.net](http://php.net/manual/en/ref.pdo-odbc.php) |  |  |  | yes |  |  |  |
| pdo_pgsql | [php.net](http://php.net/manual/en/ref.pdo-pgsql.php) | yes | yes | yes | yes | yes | yes | |
| pdo_sqlite | [php.net](http://php.net/manual/en/ref.pdo-sqlite.php) |  | yes | yes | yes | yes | yes | [ext-pdo_sqlite](ext-pdo_sqlite) |
| pgsql | [php.net](http://php.net/manual/en/ref.pgsql.php) |  | yes | yes | yes | yes |  | [ext-pgsql](ext-pgsql) |
| phar | [php.net](http://php.net/manual/en/book.phar.php) |  | yes | yes | yes | yes | yes | [ext-phar](ext-phar) |
| posix | [php.net](http://php.net/manual/en/book.posix.php) |  | yes | yes | yes | yes | yes | [ext-posix](ext-posix) |
| pspell | [php.net](http://php.net/manual/en/book.pspell.php) |  | yes | yes | yes | yes | yes | [ext-pspell](ext-pspell) |
| readline | [php.net](http://php.net/manual/en/book.readline.php) |  | yes | yes | yes | yes | yes | [ext-readline](ext-readline) |
| recode | [php.net](http://php.net/manual/en/book.recode.php) |  |  |  | yes |  |  |  |
| reflection | [php.net](http://php.net/manual/en/book.reflection.php) |  | yes | yes | yes | yes | yes |  |
| session | [php.net](http://php.net/manual/en/book.session.php) |  | yes | yes | yes | yes | yes |  |
| shmop | [php.net](http://php.net/manual/en/book.shmop.php) |  | yes | yes | yes | yes | yes | |
| simplexml | [php.net](http://php.net/manual/en/book.simplexml.php) |  | yes | yes | yes | yes | yes | [ext-simplexml](ext-simplexml) |
| skeleton |  |  |  |  | yes |  |  |  |
| snmp | [php.net](http://php.net/manual/en/book.snmp.php) |  | yes | yes | yes | yes | yes |  |
| soap | [php.net](http://php.net/manual/en/book.soap.php) |  | yes | yes | yes | yes | yes |  |
| sockets | [php.net](http://php.net/manual/en/book.sockets.php) |  | yes | yes | yes | yes | yes |  |
| spl | [php.net](http://php.net/manual/en/book.spl.php) |  | yes | yes | yes | yes | yes |  |
| sqlite3 | [php.net](http://php.net/manual/en/book.sqlite3.php) |  | yes | yes | yes | yes | yes |  |
| standard |  | yes | yes | yes | yes | yes | yes |  |
| sysvmsg |  | yes | yes | yes | yes | yes | yes |  |
| sysvsem |  | yes | yes | yes | yes | yes | yes | [ext-sysvsem](ext-sysvsem) |
| sysvshm |  | yes | yes | yes | yes | yes | yes | [ext-sysvshm](ext-sysvshm) |
| tidy | [php.net](http://php.net/manual/en/book.tidy.php) |  | yes | yes | yes | yes | yes | [ext-tidy](ext-tidy) |
| tokenizer | [php.net](http://php.net/manual/en/book.tokenizer.php) |  | yes | yes | yes | yes | yes | [ext-tokenizer](ext-tokenizer) |
| wddx | [php.net](http://php.net/manual/en/book.wddx.php) |  | yes | yes | yes | yes | yes | Part of php7 repository, builds and passes all included tests for 64bits env (not tested on 32bits) [ext-wddx](ext-wddx) |
| xml | [php.net](http://php.net/manual/en/book.xml.php) | yes | yes | yes | yes | yes | yes | Appears to be part of core php7 enabled by default disable with following config param --disable-xml. Package shipped in ext/xml |
| xmlreader | [php.net](http://php.net/manual/en/book.xmlreader.php) | yes | yes | yes | yes | yes | yes | Appears to be part of core php7 enabled by default disable with following config param --disable-xmlreader |
| xmlrpc | [php.net](http://php.net/manual/en/book.xmlrpc.php) | yes | yes | yes | yes | yes | yes | Shipped in php7 repo builds and passes all included tests |
| xmlwriter | [php.net](http://php.net/manual/en/book.xmlwriter.php) | yes | yes | yes | yes | yes | yes | Appears to be part of core php7 enabled by default disable with following config param --disable-xmlwriter  |
| xsl | [php.net](http://php.net/manual/en/book.xsl.php) | yes | yes | yes | yes | yes | yes | In php7 source tree configure with --with-xsl will build as shared module passes phpt tests |
| zip | [php.net](http://php.net/manual/en/book.zip.php) | yes | yes | yes | yes | yes | yes | In php7 source tree configure with --enable-zip will build as shared module passes phpt tests |
| zlib | [php.net](http://php.net/manual/en/book.zlib.php) | yes | yes | yes | yes | yes | yes | In php7 source tree configure with --with-zlib will build as shared module passes phpt tests |


# Pecl Extensions from PHP.net

| Name | Homepage | Maintainers | Tests | Docs | Works on PHP5 | Works on PHP7 | Good on PHP 7 | Details |
|----------------|-------|--------|--------|-----------|----------|---------|-------------------------------------------------------|---------|
| [[amfext|ext-amfext]] | [pecl.php.net](https://pecl.php.net/package/amfext) | yes |  |  |  |  |  | inactive? |
| amqp  | [pecl.php.net](https://pecl.php.net/package/amqp), [github.com](https://github.com/pdezwart/php-amqp) | yes | yes |  | yes |yes| | nov2015 refactored to 1.7.0 with php7 support |
| aop | [pecl.php.net](https://pecl.php.net/package/AOP) |  |  |  |  |  |  |  |
| apc | [pecl.php.net](https://pecl.php.net/package/APC) |  |  |  |  |  |  |  |
| apcu | [pecl.php.net](https://pecl.php.net/package/APCu), [github.com](https://github.com/krakjoe/apcu) | begrudging | yes | yes | yes | yes | tentative yes | use master branch | 
| [[apfd|ext-apfd]] | [pecl.php.net](https://pecl.php.net/package/apfd) | yes |  | [yes](http://devel-m6w6.rhcloud.com/mdref/apfd) |  |  |  | inactive? |
| [[augeas|ext-augeas]] | [homepage](http://augeas.net/), [pecl.php.net](http://pecls.php.net/package/augeas) | yes | yes | [homepage](http://augeas.net/docs/index.html), [github](https://github.com/ppadron/php-augeas/wiki) | unverified |  |  |  |
| ~~automap~~ |  |  |  |  |  |  |  | Now included in `ext/phk` |
| ~~axis2~~ | [pecl.php.net](https://pecl.php.net/package/axis2) | no |  |  |  |  |  | [[Superseded by wso2|ext-wso2]] |
| [[big_int|ext-big_int]] | [pecl.php.net](https://pecl.php.net/package/big_int) | yes | [[provisionally|ext-big_int#tests]] | [[limited|ext-big_int#documentation]] | yes |  |  | Last Release Date: 2005-05-30 | 
| binpack | [pecl.php.net](https://pecl.php.net/package/binpack) |  |  |  |  |  |  |  |
| bitset | [pecl.php.net](https://pecl.php.net/package/Bitset) |  |  |  |  |  |  |  |
| bloomy | [pecl.php.net](https://pecl.php.net/package/bloomy) |  |  |  |  |  |  | [PR open for 7 support](https://github.com/andreiz/bloomy/pull/5)  |
| bz2_filter | [pecl.php.net](https://pecl.php.net/package/bz2_filter) |  |  |  |  |  |  |  |
| [[cairo|ext-Cairo]] | [pecl.php.net](https://pecl.php.net/package/cairo) | Yes| Yes| Some | Yes | In Progress | No | |
| cassandra | [pecl.php.net](https://pecl.php.net/package/cassandra), [github.com](https://github.com/datastax/php-driver) | yes | yes | [yes](https://datastax.github.io/php-driver/) |  |  |  |  |
| cld | [pecl.php.net](https://pecl.php.net/package/cld) |  |  |  |  |  |  |  |
| clips | [pecl.php.net](https://pecl.php.net/package/clips) |  |  |  |  |  |  |  |
| clucene | [pecl.php.net](https://pecl.php.net/package/clucene) |  |  |  |  |  |  |  |
| coin_acceptor | [pecl.php.net](https://pecl.php.net/package/coin_acceptor) |  |  |  |  |  |  |  |
| couchbase | [pecl.php.net](https://pecl.php.net/package/couchbase) |  |  |  |  |  |  |  |
| crack | [pecl.php.net](https://pecl.php.net/package/crack) |  |  |  |  |  |  |  |
| crack_dll | [pecl.php.net](https://pecl.php.net/package/crack_dll) |  |  |  |  |  |  |  |
| crypto | [pecl.php.net](https://pecl.php.net/package/crypto) |  |  |  |  |  |  |  |
| cybercash | [pecl.php.net](https://pecl.php.net/package/cybercash) | no |  |  |  |  |  |  |
| cybermut | [pecl.php.net](https://pecl.php.net/package/cybermut) |  |  |  |  |  |  |  |
| ~~date_time~~ | [pecl.php.net](https://pecl.php.net/package/date_time) | no |  |  |  |  |  | Superseded by `ext/datetime` |
| dazuko | [pecl.php.net](https://pecl.php.net/package/dazuko) |  |  |  |  |  |  |  |
| dbase | [pecl.php.net](https://pecl.php.net/package/dbase) | no |  |  | yes | yes |  | [github](https://github.com/mote0230/dbase-pecl-php7), needs review |
| dio | [pecl.php.net](https://pecl.php.net/package/dio) |  |  |  |  |  |  |  |
| ~~DTrace~~ | [pecl.php.net](https://pecl.php.net/package/DTrace) | no |  |  |  |  |  | DTrace is now a core feature |
| ecasound | [pecl.php.net](https://pecl.php.net/package/ecasound) |  |  |  |  |  |  |  |
| eio | [pecl.php.net](https://pecl.php.net/package/eio) |  |  |  |  |  |  |  |
| ev | [pecl.php.net](https://pecl.php.net/package/ev) |  |  |  |  |  |  |  |
| expect | [pecl.php.net](https://pecl.php.net/package/expect) |  |  |  |  |  |  |  |
| fann | [pecl.php.net](https://pecl.php.net/package/fann) |  |  |  |  |  |  |  |
| ~~filter~~ | [pecl.php.net](https://pecl.php.net/package/filter) | no |  |  |  |  |  | Superseded by `ext/filter` |
| FliteTTS | [pecl.php.net](https://pecl.php.net/package/FliteTTS) |  |  |  |  |  |  |  |
| fribidi | [pecl.php.net](https://pecl.php.net/package/fribidi) |  |  |  |  |  |  |  |
| functional | [pecl.php.net](https://pecl.php.net/package/functional) |  |  |  |  |  |  |  |
| fuse | [pecl.php.net](https://pecl.php.net/package/fuse) |  |  |  |  |  |  |  |
| gearman | [pecl.php.net](https://pecl.php.net/package/gearman) | yes | limited | yes | no | yes | no | [Opening a PR](https://github.com/wcgallego/pecl-gearman) |
| gender | [pecl.php.net](https://pecl.php.net/package/gender) |  |  |  |  |  |  |  |
| geoip | [php.net](http://php.net/manual/en/book.geoip.php), [github.com](https://github.com/Zakay/geoip) |  | yes | yes | yes | yes |  |  |
| gmagick | [php.net](http://php.net/manual/en/book.gmagick.php) | yes | yes | yes | no | yes | yes | [bugreport](https://bugs.php.net/bug.php?id=70049) [forked repo from vitoc](https://github.com/wcgallego/gmagick)
| gnupg | [pecl.php.net](https://pecl.php.net/package/gnupg) |  |  |  |  |  |  |  |
| graphdat | [pecl.php.net](https://pecl.php.net/package/graphdat) |  |  |  |  |  |  |  |
| haru | [pecl.php.net](https://pecl.php.net/package/haru) |  |  |  | yes |  |  |  |
| ~~hash~~ | [pecl.php.net](https://pecl.php.net/package/hash) | no |  |  |  |  |  | Superseded by `ext/hash` |
| hrtime | [pecl.php.net](https://pecl.php.net/package/hrtime) |  |  |  |  |  |  |  |
| html_parse | [pecl.php.net](https://pecl.php.net/package/html_parse) |  |  |  |  |  |  |  |
| huffman | [pecl.php.net](https://pecl.php.net/package/huffman) |  |  |  |  |  |  |  |
| [[imagick|ext-imagick]] | [pecl.php.net](https://pecl.php.net/package/imagick) | yes | yes | yes | no | no |  | Tests fail. Use the `phpseven` branch. |
| hprose | [pecl.php.net](https://pecl.php.net/package/hprose) | yes | yes |  | yes | yes | yes |  |
| igbinary | [pecl.php.net](https://pecl.php.net/package/igbinary) |  |  |  |  |  |  |  |
| inclued | [pecl.php.net](https://pecl.php.net/package/inclued) |  |  |  |  |  |  |  |
| inotify | [pecl.php.net](https://pecl.php.net/package/inotify), [github](https://github.com/arnaud-lb/php-inotify) | yes | yes | yes | yes | yes | yes |  |
| ~~intl~~ | [pecl.php.net](https://pecl.php.net/package/intl) |  |  |  |  |  |  | Superseded by `ext/intl` |
| ~~json~~ | [pecl.php.net](https://pecl.php.net/package/json) |  |  |  |  |  |  | Superseded by `ext/json` |
| jsonc | [pecl.php.net](https://pecl.php.net/package/jsonc) | Yes | Yes |  | Yes | No | No | No plan for update, Superseded by `ext/json` |
| jsond | [pecl.php.net](https://pecl.php.net/package/jsond) |  |  |  |  |  |  | Integrated into `ext/json` |
| json_post | [pecl.php.net](https://pecl.php.net/package/json_post) |  |  |  |  |  |  |  |
| Judy | [pecl.php.net](https://pecl.php.net/package/Judy), [github.com](https://github.com/orieg/php-judy) | Yes | Yes | Yes | Yes | No | No | [issue 23](https://github.com/orieg/php-judy/issues/23) |
| KTaglib | [pecl.php.net](https://pecl.php.net/package/KTaglib) |  |  |  |  |  |  |  |
| lapack | [pecl.php.net](https://pecl.php.net/package/lapack) |  |  |  |  |  |  |  |
| libevent | [pecl.php.net](https://pecl.php.net/package/libevent) |  |  |  |  |  |  |  |
| libsodium | [pecl.php.net](https://pecl.php.net/package/libsodium) | Yes | Yes |  | Yes | Yes | Yes | Fully supported as of 0.2.0 |
| libvirt | [pecl.php.net](https://pecl.php.net/package/libvirt) |  |  |  |  |  |  |  |
| lua | [pecl.php.net](https://pecl.php.net/package/lua), [github.com](https://github.com/laruence/php-lua) | Yes | Yes | [Yes](http://www.laruence.com/lua/) | Yes | Yes | No | Use php7 branch. Fails 1 test, but problem is in test, not extension. |
| lzf  | [pecl.php.net](https://pecl.php.net/package/lzf) | yes | yes | yes | yes | yes | yes | version 1.6.3 |
| mailparse | [pecl.php.net](https://pecl.php.net/package/mailparse) | no | yes | yes | yes | yes | yes | [php7 branch](https://github.com/Sean-Der/pecl-mail-mailparse/pull/1) |
| ~~mcrypt_filter~~ | [pecl.php.net](https://pecl.php.net/package/mcrypt_filter) |  |  |  |  |  |  | Integrated into `ext/mcrypt` |
| mcve | [pecl.php.net](https://pecl.php.net/package/mcve) |  |  |  |  |  |  |  |
| memcache | [pecl.php.net](https://pecl.php.net/package/memcache) [github.com](https://github.com/websupport-sk/pecl-memcache) |  |  |  |  |  yes |  | php7 port on github |
| memcached | [pecl.php.net](https://pecl.php.net/package/memcached), [github.com](https://github.com/php-memcached-dev/php-memcached/tree/php7) |  |  |  |  | yes | no | php7 branch on github |
| memprof | [pecl.php.net](https://pecl.php.net/package/memprof) |  |  |  |  |  |  |  |
| ming | [pecl.php.net](https://pecl.php.net/package/ming) |  |  |  |  |  |  |  |
| mnogosearch | [pecl.php.net](https://pecl.php.net/package/mnogosearch) |  |  |  |  |  |  |  |
| mogilefs | [pecl.php.net](https://pecl.php.net/package/mogilefs) | yes | yes | yes | yes | yes | yes | [PR merged](https://github.com/lstrojny/pecl-mogilefs/pull/17) |
| mosquitto | [pecl.php.net](https://pecl.php.net/package/Mosquitto) |  |  |  |  |  |  |  |
| msgpack | [pecl.php.net](https://pecl.php.net/package/msgpack) |  | no | yes | yes | yes | yes | [php7 branch](https://github.com/msgpack/msgpack-php/tree/php7)  |
| mysql | [php.net](http://php.net/manual/en/book.mysql.php) |  | yes | yes | yes | yes | yes | [ext-mysql](ext-mysql) |
| myslqnd_ms | [pecl.php.net](http://pecl.php.net/package/mysqlnd_ms) |  |  |  |  |  |  | [bug](https://bugs.php.net/bug.php?id=70371) |
| mysqlnd_uh | [pecl.php.net](https://pecl.php.net/package/mysqlnd_uh) |  |  |  |  |  |  |  |
| ncurses | [pecl.php.net](https://pecl.php.net/package/ncurses) |  |  |  |  |  |  |  |
| newt | [pecl.php.net](https://pecl.php.net/package/newt) |  |  |  |  |  |  |  |
| oauth | [pecl.php.net](https://pecl.php.net/package/oauth) |  |  |  |  | yes | yes | [php7 branch](/Sean-Der/pecl-web_services-oauth/tree/php7) |
| oggvorbis | [pecl.php.net](https://pecl.php.net/package/oggvorbis) |  |  |  |  |  |  |  |
| openal | [pecl.php.net](https://pecl.php.net/package/openal) |  |  |  |  |  |  |  |
| opengl | [pecl.php.net](https://pecl.php.net/package/opengl) |  |  |  |  |  |  |  |
| pango | [pecl.php.net](https://pecl.php.net/package/pango) |  |  |  |  |  |  | unstable, git only |
| pcsc | [pecl.php.net](https://pecl.php.net/package/pcsc) |  |  |  |  |  |  |  |
| PECL_Gen | [pecl.php.net](https://pecl.php.net/package/PECL_Gen) |  |  |  |  |  |  |  |
| [[pecl_http|ext-pecl_http]] | [pecl.php.net](https://pecl.php.net/package/pecl_http) | yes | yes | yes | yes | no |  | Tests fail. Use the `phpng` branch. |
| pdo_informix | [pecl.php.net](https://pecl.php.net/package/PDO_INFORMIX) |  |  |  |  |  |  |  |
| perl | [pecl.php.net](https://pecl.php.net/package/perl) |  |  |  |  |  |  |  |
| phdfs | [pecl.php.net](https://pecl.php.net/package/phdfs) |  |  |  |  |  |  |  |
| [[phk|ext-phk]] | [pecl.php.net](https://pecl.php.net/package/phk) | yes | yes | yes | yes | not yet |  |  |
| php_xcb | [pecl.php.net](https://pecl.php.net/package/php_xcb) |  |  |  |  |  |  |  |
| POP3 | [pecl.php.net](https://pecl.php.net/package/POP3) |  |  |  |  |  |  |  |
| pthreads  | [pecl.php.net](https://pecl.php.net/package/pthreads) | yes | yes | yes | yes | yes | yes | Use the master branch |
| pq | [pecl.php.net](https://pecl.php.net/package/pq)  |  |  |  |  |  |  |  |
| [[propro|ext-propro]] | [pecl.php.net](https://pecl.php.net/package/propro) | yes | yes | yes | yes | yes |  | Use the `phpng` branch |
| protocolbuffers | [pecl.php.net](https://pecl.php.net/package/protocolbuffers) |  |  |  |  |  |  |  |
| python | [pecl.php.net](https://pecl.php.net/package/python) |  |  |  |  |  |  |  |
| quickhash | [pecl.php.net](https://pecl.php.net/package/quickhash) | yes (@derickr) | yes | yes | yes | no | no | Tests fail in both PHP 5 and PHP 7 |
| rar | [pecl.php.net](https://pecl.php.net/package/rar) | | yes | yes | yes | | | Inactive? Last activity in 2003 |
| [[raphf|ext-raphf]] | [pecl.php.net](https://pecl.php.net/package/raphf) | yes | yes | yes | yes | yes |  | Use the `phpng` branch |
| redis | [pecl.php.net](https://pecl.php.net/package/redis) | yes | yes | yes | yes | yes | yes  | [Branch](https://github.com/phpredis/phpredis/tree/php7) |
| riak | [pecl.php.net](https://pecl.php.net/package/riak) |  |  |  |  |  |  |  |
| rrd | [pecl.php.net](https://pecl.php.net/package/rrd) |  |  |  |  |  |  |  |
| rsync | [pecl.php.net](https://pecl.php.net/package/rsync) |  |  |  |  |  |  |  |
| runkit  | [pecl.php.net](https://pecl.php.net/package/runkit) |  |  |  |  |  |  |  |
| SCA_SDO | [pecl.php.net](https://pecl.php.net/package/SCA_SDO) |  |  |  |  |  |  |  |
| scrypt | [pecl.php.net](https://pecl.php.net/package/scrypt) |  |  |  |  |  |  |  |
| sdl | [pecl.php.net](https://pecl.php.net/package/sdl) |  |  |  |  |  |  |  |
| SeasLog | [pecl.php.net](https://pecl.php.net/package/SeasLog) |  |  |  |  |  |  |  |
| selinux | [pecl.php.net](https://pecl.php.net/package/selinux) | yes | not enough | no | Yes | Yes | Yes | version 0.4.1 |
| shape | [pecl.php.net](https://pecl.php.net/package/shape) |  |  |  |  |  |  |  |
| solr | [pecl.php.net](https://pecl.php.net/package/solr) |  yes | yes | yes | yes | yes | yes | version 2.4.0 |
| sphinx | [pecl.php.net](https://pecl.php.net/package/sphinx) |  |  |  |  |  |  |  |
| spidermonkey | [pecl.php.net](https://pecl.php.net/package/spidermonkey) |  |  |  |  |  |  |  |
| ~~SPL~~ | [pecl.php.net](https://pecl.php.net/package/SPL) |  |  |  |  |  |  | No releases or commits *ever* |
| SPL_Types | [pecl.php.net](https://pecl.php.net/package/SPL_Types) |  |  |  |  |  |  |  |
| spplus | [pecl.php.net](https://pecl.php.net/package/spplus) |  |  |  |  |  |  |  |
| ssdeep | [pecl.php.net](https://pecl.php.net/package/ssdeep) | Yes | Yes | Yes | Yes | Yes  | Yes | in git |
| ssh2 | [pecl.php.net](https://pecl.php.net/package/ssh2) | No | Yes | No | Yes | Yes | No | e* leaks, needs more tests [php7 branch](https://github.com/Sean-Der/pecl-networking-ssh2/tree/php7) |
| stats | [pecl.php.net](https://pecl.php.net/package/stats) | No | Yes | Yes | Yes | Yes | Yes | https://github.com/Sean-Der/pecl-math-stats/pull/1 |
| stomp | [pecl.php.net](https://pecl.php.net/package/stomp) | yes | yes | yes | yes | In progress | Some tests aren't currently passing. | There's a PHP7 compatibility commit [here](https://github.com/php/pecl-tools-stomp/commit/f2cf97412b97bdd79a108251671ca53f6757ac81) from [Bob Weinand](https://github.com/bwoebi) |
| svm | [pecl.php.net](https://pecl.php.net/package/svm) |  |  | yes | yes | no | no |  |
| svn | [pecl.php.net](https://pecl.php.net/package/svn) |  |  |  |  |  |  |  |
| swish | [pecl.php.net](https://pecl.php.net/package/swish) |  |  |  |  |  |  |  |
| swoole | [pecl.php.net](https://pecl.php.net/package/swoole) |  |  |  |  |  |  |  |
| sync | [pecl.php.net](https://pecl.php.net/package/sync) |  | yes | yes | yes |  |  |  |
| taint | [pecl.php.net](https://pecl.php.net/package/taint) |  |  |  |  |  |  |  |
| TCLink | [pecl.php.net](https://pecl.php.net/package/TCLink) |  |  |  |  |  |  |  |
| termbox | [pecl.php.net](https://pecl.php.net/package/termbox) | yes | yes |  | yes | yes | yes | in git/master |
| ~~tidy~~ | [pecl.php.net](https://pecl.php.net/package/tidy) |  |  |  |  |  |  | Superseded by `ext/tidy` |
| timezonedb | [pecl.php.net](https://pecl.php.net/package/timezonedb) | yes (@derickr) | yes | yes | yes | yes | yes |  |
| tk | [pecl.php.net](https://pecl.php.net/package/tk) |  |  |  |  |  |  |  |
| trader | [pecl.php.net](https://pecl.php.net/package/trader) |  |  |  |  |  |  |  |
| translit | [pecl.php.net](https://pecl.php.net/package/translit) | yes (@derickr) | yes | yes | yes | yes | yes | since 0.6.2 |
| tvision | [pecl.php.net](https://pecl.php.net/package/tvision) |  |  |  |  |  |  |  |
| txforward | [pecl.php.net](https://pecl.php.net/package/txforward) |  |  |  |  |  |  |  |
| udis86 | [pecl.php.net](https://pecl.php.net/package/udis86) |  |  |  |  |  |  |  |
| ~~unicode~~ | [pecl.php.net](https://pecl.php.net/package/unicode) |  |  |  |  |  |  | No updated for 7 years. No releases *ever* |
| unicodestring | [pecl.php.net](https://pecl.php.net/package/unicodestring) |  |  |  |  |  |  |  |
| uopz | [pecl.php.net](https://pecl.php.net/package/uopz) | yes | yes | yes | yes | yes | no | WIP, use `master` branch |
| uploadprogress | [pecl.php.net](https://pecl.php.net/package/uploadprogress) |  | no | no | yes | no | no | Last updated in 2011 |
| uri_template | [pecl.php.net](https://pecl.php.net/package/uri_template) |  |  |  |  |  |  |  |
| uuid | [pecl.php.net](https://pecl.php.net/package/uuid) | yes | yes | yes | yes | yes | yes | Version 1.0.4 |
| v8js | [pecl.php.net](https://pecl.php.net/package/v8js) | yes | yes | yes | yes | yes | tentative yes | use [php7 branch](https://github.com/phpv8/v8js/tree/php7) |
| Valkyrie | [pecl.php.net](https://pecl.php.net/package/Valkyrie) |  |  |  |  |  |  |  |
| vpopmail | [pecl.php.net](https://pecl.php.net/package/vpopmail) |  |  |  |  |  |  |  |
| Weakref | [pecl.php.net](https://github.com/ppadron/php-augeas/wikittp://pecl.php.net/package/Weakref) |  |  |  |  |  |  |  |
| win32ps | [pecl.php.net](https://pecl.php.net/package/win32ps) |  |  |  |  |  |  |  |
| win32service | [pecl.php.net](https://pecl.php.net/package/win32service) |  |  |  |  |  |  |  |
| win32std | [pecl.php.net](https://pecl.php.net/package/win32std) |  |  |  |  |  |  |  |
| WinBinder | [pecl.php.net](https://pecl.php.net/package/WinBinder) |  |  |  |  |  |  |  |
| wincache | [pecl.php.net](https://pecl.php.net/package/WinCache) | yes |  | yes | yes |  |  | Windows cache extension |
| wxwidgets | [pecl.php.net](https://pecl.php.net/package/wxwidgets) |  |  |  |  |  |  |  |
| xattr | [pecl.php.net](https://pecl.php.net/package/xattr) | Yes | Yes | Yes | Yes | Yes | Yes | Version 1.2.1 |
| xcommerce | [pecl.php.net](https://pecl.php.net/package/xcommerce) |  |  |  |  |  |  | "The x.commerce ecosystem will be discontinued by Feb. 2013." |
| xdiff | [pecl.php.net](https://pecl.php.net/package/xdiff) | No | Yes | Yes | Yes (77.1% test passes) | Yes | Yes (77.1% test passes) | [php7 PR](/Sean-Der/pecl-text-xdiff/pull/2) |
| xhprof | [pecl.php.net](https://pecl.php.net/package/xhprof) |  |  |  |  |  |  |  |
| xmms | [pecl.php.net](https://pecl.php.net/package/xmms) |  |  |  |  |  |  | libxmms has been abandoned since 2004 |
| xmp | [pecl.php.net](https://pecl.php.net/package/xmp) |  |  |  |  |  |  |  |
| xrange | [pecl.php.net](https://pecl.php.net/package/xrange) |  |  |  |  |  |  |  |
| yaf | [pecl.php.net](https://pecl.php.net/package/yaf) |  |  |  |  |  |  | Testing functionality will be tricky, because the only documentation is in Chinese. |
| yaml | [pecl.php.net](https://pecl.php.net/package/yaml) | yes | yes | yes | yes | yes | yes | [php7 branch](/php/pecl-file_formats-yaml/tree/php7) |
| yar | [pecl.php.net](https://pecl.php.net/package/yar) |  |  |  |  |  |  |  |
| zend-opcache | [pecl.php.net](https://pecl.php.net/package/ZendOpcache) |  |  |  |  |  |  |  |
| zlib_filter | [pecl.php.net](https://pecl.php.net/package/zlib_filter) |  |  |  |  |  |  |  |
| zmq | [pecl.php.net](https://pecl.php.net/package/zmq), [github.com](https://github.com/mkoppanen/php-zmq) |  |  |  | yes | yes |  | Since the version 1.1.3, not tested |
| zookeeper | [pecl.php.net](https://pecl.php.net/package/zookeeper), [github.com](https://github.com/andreiz/php-zookeeper) |  |  |  |  |  |  | [PR](https://github.com/andreiz/php-zookeeper/pull/68) |

# Pecl Extensions from other places


# Other Extensions
| Name | Homepage | Maintainers | Tests | Docs | Works on PHP5 | Works on PHP7 | Good on PHP 7 | Details |
|----------------|-------|--------|--------|-----------|----------|---------|-------------------------------------------------------|---------|
| aerospike | [aerospike.com](http://www.aerospike.com/docs/client/php/install/) |  |  |  |  |  |  |  |
| apn | [github.com](https://github.com/adobkin/php-apn) |  | no | yes |  | no | no |  |
| blackfire | [blackfire.io](https://blackfire.io/) |  |  |  | yes | yes | yes |  |
| blast | [php4u.co.uk](https://php4u.co.uk/blast-search-lucene-magento-extension/) |  |  |  |  |  |  |  |
| blitz | [alexeyrybak.com](http://alexeyrybak.com/blitz/blitz_en.html), [github.com](https://github.com/alexeyrybak/blitz) |  | yes |  | yes | yes |  | In [php7](https://github.com/alexeyrybak/blitz/tree/php7) branch |
| clamav | [sourceforge.net](http://sourceforge.net/projects/php-clamav/) |  |  |  |  |  |  |  |
| excel | [github.com](https://github.com/iliaal/php_excel) |  | yes | yes | yes | yes |  | branch for PHP7 exists but not compatible with master |
| git2 | [github.com](https://github.com/libgit2/php-git) |  |  |  |  |  |  |  |
| gorilla | [github.com](https://github.com/oasynnoum/phpmake_serialport) |  |  |  |  |  |  |  |
| handlebars | [github.com](https://github.com/jbboehr/php-handlebars) | yes | yes | no | yes | yes | yes |  |
| httpparser | [github.com](https://github.com/dhotson/httpparser-php) |  |  |  |  |  |  |  |
| httprequest | [github.com](https://github.com/dhotson/httpparser-php) |  |  |  |  |  |  |  |
| incpath | [github.com](https://github.com/etsy/incpath/tree/php7) | yes |  |  | yes | yes |  |  |
| lpsolve | [sourceforge.net](http://lpsolve.sourceforge.net/5.5/PHP.htm) | no | yes | yes | yes (with one small change) | yes | yes | https://github.com/myfarms/php_lp_solve |
| maxminddb | [github.com](https://github.com/maxmind/MaxMind-DB-Reader-php) | yes | yes |  | yes | yes | yes | In [ext](https://github.com/maxmind/MaxMind-DB-Reader-php/tree/master/ext) directory
| meminfo | [github.com](https://github.com/BitOne/php-meminfo) |  |  |  | yes | no | no |  |
| midgard2 | [midgard-project.org](http://midgard-project.org/midgard2/#midgard2-php5) |  |  |  |  |  |  |  |
| mongo | [github.com](https://github.com/mongodb/mongo-php-driver-legacy) | yes | yes | yes | yes | no | no | Superseeded by [ext/mongodb](http://pecl.php.net/mongodb) | |
| mongodb | [github.com](https://github.com/mongodb/mongo-php-driver) | yes | yes | yes | yes | yes | yes | A new driver for PHP 5/PHP 7/HHVM has being written: [blogpost](https://derickrethans.nl/new-drivers-part2.html) |
| mustache | [github.com](https://github.com/jbboehr/php-mustache) | yes | yes |  | yes | yes |  | >= v0.6.1 | 
| newrelic | [newrelic.com](https://newrelic.com/) |  |  |  |  |  |  | closed source |
| oath | [github.com](https://github.com/rbakels/oath-php) |  | yes | yes | yes | yes | yes | 
| oboe | [appneta.com](https://docs.appneta.com/configuring-php-instrumentation) |  |  |  |  |  |  |  |
| pharext | [github.com](https://github.com/m6w6/pharext) | yes |  |  | yes |  |  |  |
| phalcon | [phalconphp.com](https://phalconphp.com/) |  |  |  | yes | no | no | Github [#10378](https://github.com/phalcon/cphalcon/issues/10378) |
| php-rdkafka | [pecl.php.net](https://pecl.php.net/package/rdkafka), [github.com](https://github.com/arnaud-lb/php-rdkafka) | yes | yes | yes | yes | yes | yes | use [php7](https://github.com/arnaud-lb/php-rdkafka/tree/php7) branch |
| phpiredis | [github.com](https://github.com/nrk/phpiredis) |  |  |  |  |  |  | [PR](https://github.com/nrk/phpiredis/pull/39) |
| phpkafka | [github.com](https://github.com/EVODelavega/phpkafka) | yes |  |  | yes |  |  |  |
| phptrace | [github.com](https://github.com/Qihoo360/phptrace)  |  |  |  | yes |  |  |  |
| pimple | [github.com](https://github.com/silexphp/Pimple) |  |  |  | yes | no | no | In [ext/pimple](https://github.com/silexphp/Pimple/tree/master/ext/pimple) directory, [PR](https://github.com/silexphp/Pimple/pull/187) |
| proonga | [github.com](https://github.com/Yujiro3/proonga) | yes |  |  | yes |  |  |  |
| protobuf | [github.com](https://github.com/allegro/php-protobuf) |  |  |  |  |  |  |  |
| pssh | [github.com](https://github.com/badoo/pssh_extension) |  |  |  |  |  |  |  |
| sapnwrfc | [github.com](https://github.com/piersharding/php-sapnwrfc) |  |  |  | yes |  |  |  |
| scalar_objects | [github.com](https://github.com/nikic/scalar_objects) |  |  |  |  |  |  |  |
| secp256k1-php | [github.com](https://github.com/Bit-Wasp/secp256k1-php) | Yes  |  |  |  |  |  |  |
| snappy | [github.com](https://github.com/kjdev/php-ext-snappy) | yes | yes | yes | yes | yes | yes | [PR](https://github.com/kjdev/php-ext-snappy/pull/2) |
| sqlsrv | [github.com](https://github.com/azure/msphpsql) | yes |  | yes | yes |  |  | Windows only |
| stardict | [code.google.com](https://code.google.com/p/php-stardict/) | no| no | no | no |  |  | https://github.com/thestanislav/php-stardict should compile against php5 |
| stemmer | [code.google.com](https://code.google.com/p/php-stemmer/) | no |  |  | no | no | no | [PHP 7-compatible fork](https://github.com/jbboehr/php-stemmer) |
| suhosin | [github.com](https://github.com/stefanesser/suhosin/) |  |  |  |  |  |  |  |
| twig | [twig.sensiolabs.org](http://twig.sensiolabs.org/) | yes  |  | no  | yes  |  no |  |  |
| vld | [github.com](https://github.com/derickr/vld) | yes | yes | yes | yes | yes | yes ||
| uprofiler| [github](https://github.com/FriendsOfPHP/uprofiler) | yes |  |  |  |  |  |  |
| usb | [github.com](https://github.com/oasynnoum/phpmake_usb) |  |  |  |  |  |  |  |
| wfio | [github.com](https://github.com/kenjiuno/php-wfio) | yes | yes | yes | yes | yes | yes | UTF-8 filename support for PHP >= 5.4 on Windows. [Tests pass on PHP7](https://github.com/kenjiuno/php-wfio/commit/e25a3b589f69ce670a05c3f072fbe7d19f9005e0) |
| voltdb | [github.com](https://github.com/VoltDB/voltdb-client-php) |  |  |  |  |  |  |  |
| [[wso2|ext-wso2]] | [official github](https://github.com/wso2/wsf), [most recent fork](https://github.com/gillesgagniard/wso2-wsf-cpp-gg), [homepage](http://wso2.com/products/web-services-framework/php/) | no | no | [[yes (see details)|ext-wso2]] | unverified |  |  | Abandoned? |
| xapian | [xapian.org](http://xapian.org/docs/bindings/php/) | no | no | yes | yes |  |  |  |
| xdebug | [xdebug.org](http://xdebug.org/) | yes (@derickr) | yes | yes | yes | yes | nearly | Use Xdebug 2.4.0RC4 |
| yrmcds | [github.com](https://github.com/cybozu/php-yrmcds) | yes | yes | yes | yes | yes | yes | PHP 7 works as of version 1.1.0 |
| zopfli | [github.com](https://github.com/kjdev/php-ext-zopfli) | | yes | yes | yes | yes | yes | In master branch |