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
PASS OpenSSL private key functions [ext/openssl/tests/001.phpt] 
PASS openssl_seal() tests [ext/openssl/tests/002.phpt] 
PASS openssl_pkcs7_decrypt() and invalid parameters [ext/openssl/tests/003.phpt] 
PASS openssl_csr_new() tests [ext/openssl/tests/004.phpt] 
PASS openssl_csr_get_subject() tests [ext/openssl/tests/005.phpt] 
PASS openssl_pkey_new() with an empty sub-array arg generates a malformed resource [ext/openssl/tests/006.phpt] 
PASS openssl_x509_read() and openssl_x509_free() tests [ext/openssl/tests/007.phpt] 
PASS openssl_x509_export() and openssl_x509_export_to_file() tests [ext/openssl/tests/008.phpt] 
PASS openssl_x509_check_private_key() tests [ext/openssl/tests/009.phpt] 
PASS openssl_encrypt() and openssl_decrypt() tests [ext/openssl/tests/011.phpt] 
PASS openssl_seal() error tests [ext/openssl/tests/012.phpt] 
PASS openssl_open() tests [ext/openssl/tests/013.phpt] 
PASS openssl_private_encrypt() tests [ext/openssl/tests/014.phpt] 
PASS openssl_public_encrypt() tests [ext/openssl/tests/015.phpt] 
PASS openssl_public_decrypt() tests [ext/openssl/tests/016.phpt] 
PASS openssl_private_decrypt() tests [ext/openssl/tests/017.phpt] 
PASS openssl_sign() tests [ext/openssl/tests/018.phpt] 
PASS openssl_verify() tests [ext/openssl/tests/019.phpt] 
PASS openssl_csr_sign() tests [ext/openssl/tests/021.phpt] 
PASS openssl_csr_export() tests [ext/openssl/tests/022.phpt] 
PASS openssl_pkcs7_encrypt() tests [ext/openssl/tests/023.phpt] 
PASS openssl_pkcs7_decrypt() tests [ext/openssl/tests/024.phpt] 
PASS openssl_pkcs7_sign() tests [ext/openssl/tests/025.phpt] 
PASS Options type checks [ext/openssl/tests/026.phpt] 
PASS openssl_pkey_export() with EC key [ext/openssl/tests/027.phpt] 
PASS openssl_pkey_get_details() with EC key [ext/openssl/tests/028.phpt] 
PASS openssl: get public key from generated private key [ext/openssl/tests/bug25614.phpt] 
PASS Bug #28382 (openssl_x509_parse extensions support) [ext/openssl/tests/bug28382.phpt] 
PASS Bug #36732 (add support for req_extensions in openss_csr_new and sign) [ext/openssl/tests/bug36732.phpt] 
PASS openssl_sign/verify: accept different algos [ext/openssl/tests/bug37820.phpt] 
PASS openssl key from zval leaks [ext/openssl/tests/bug38255.phpt] 
PASS openssl key from zval leaks [ext/openssl/tests/bug38261.phpt] 
PASS Bug #39217 (Large serial number return -1) [ext/openssl/tests/bug39217.phpt] 
PASS #41033, enable signing with DSA keys [ext/openssl/tests/bug41033.phpt] 
PASS Bug #41353 (openssl_pkcs12_read() does not verify the type of the first arg) [ext/openssl/tests/bug41353.phpt] 
PASS #46127, openssl_sign/verify: accept different algos [ext/openssl/tests/bug46127.phpt] 
PASS Bug #47828 (segfaults when a UTF-8 conversion fails openssl_x509_parse()) [ext/openssl/tests/bug47828.phpt] 
PASS Bug #48182: ssl handshake fails during asynchronous socket connection [ext/openssl/tests/bug48182.phpt] 
PASS Bug #54060 (Memory leak in openssl_encrypt) [ext/openssl/tests/bug54060.phpt] 
PASS Bug #54061 (Memory leak in openssl_decrypt) [ext/openssl/tests/bug54061.phpt] 
PASS Bug #54992: Stream not closed and error not returned when SSL CN_match fails [ext/openssl/tests/bug54992.phpt] 
PASS Bug #55646: textual input in openssl_csr_new() is not expected in UTF-8 [ext/openssl/tests/bug55646.phpt] 
PASS Bug #61124: Segmentation fault with openssl_decrypt [ext/openssl/tests/bug61124.phpt] 
PASS Bug #61930: openssl corrupts ssl key resource when using openssl_get_publickey() [ext/openssl/tests/bug61930.phpt] 
PASS Bug #64802: openssl_x509_parse fails to parse subject properly in some cases [ext/openssl/tests/bug64802.phpt] 
PASS Bug #65538: SSL context "cafile" supports stream wrappers [ext/openssl/tests/bug65538_001.phpt] 
PASS Bug #65538: SSL context "cafile" disallows URL stream wrappers [ext/openssl/tests/bug65538_002.phpt] 
PASS Bug #65538: SSL context "cafile" supports phar wrapper [ext/openssl/tests/bug65538_003.phpt] 
PASS Bug #65689 (GeneralizedTime format parsing) [ext/openssl/tests/bug65698.phpt] 
PASS Bug #65729: CN_match gives false positive when wildcard is used [ext/openssl/tests/bug65729.phpt] 
PASS Bug #66501: EC private key support in openssl_sign [ext/openssl/tests/bug66501.phpt] 
PASS Bug #67403: Add signatureType to openssl_x509_parse [ext/openssl/tests/bug67403.phpt] 
PASS Bug #68265: SAN match fails with trailing DNS dot [ext/openssl/tests/bug68265.phpt] 
PASS Bug #68879: Match IP address fields in subjectAltName checks [ext/openssl/tests/bug68879.phpt] 
PASS Bug #68912 (Segmentation fault at openssl_spki_new) [ext/openssl/tests/bug68912.phpt] 
PASS Bug #68920: peer_fingerprint input checks should be strict [ext/openssl/tests/bug68920.phpt] 
PASS Bug #69215: Crypto servers should send client CA list [ext/openssl/tests/bug69215.phpt] 
PASS capture_peer_cert context captures on verify failure [ext/openssl/tests/capture_peer_cert_001.phpt] 
PASS CVE-2013-6420 [ext/openssl/tests/cve-2013-6420.phpt] 
PASS CVE 2013-4073: Null-byte certificate handling [ext/openssl/tests/cve2013_4073.phpt] 
PASS openssl_decrypt() error tests [ext/openssl/tests/openssl_decrypt_error.phpt] 
PASS openssl_digest() basic test [ext/openssl/tests/openssl_digest_basic.phpt] 
PASS openssl_encrypt() crash with old OpenSSL [ext/openssl/tests/openssl_encrypt_crash.phpt] 
PASS openssl_encrypt() error tests [ext/openssl/tests/openssl_encrypt_error.phpt] 
PASS openssl_pbkdf2() tests [ext/openssl/tests/openssl_pbkdf2.phpt] 
PASS Testing peer fingerprint on connection [ext/openssl/tests/openssl_peer_fingerprint.phpt] 
PASS openssl_random_pseudo_bytes() tests [ext/openssl/tests/openssl_random_pseudo_bytes.phpt] 
PASS Testing openssl_spki_export()ssl_spki_export.phpt]
Creates SPKAC for all available key sizes & signature algorithms and exports public key [ext/openssl/tests/openssl_spki_export.phpt] 
PASS Testing openssl_spki_export_challenge()xport_challenge.phpt]
Creates SPKAC for all available key sizes & signature algorithms and exports challenge [ext/openssl/tests/openssl_spki_export_challenge.phpt] 
PASS Testing openssl_spki_new()penssl_spki_new.phpt]
Tests SPKAC for all available private key sizes & hashing algorithms [ext/openssl/tests/openssl_spki_new.phpt] 
PASS Testing openssl_spki_verify()ssl_spki_verify.phpt]
Creates SPKAC for all available key sizes & signature algorithms and tests for valid signature [ext/openssl/tests/openssl_spki_verify.phpt] 
PASS Testing openssl_x509_fingerprint() [ext/openssl/tests/openssl_x509_fingerprint.phpt] 
PASS openssl_x509_parse() basic test [ext/openssl/tests/openssl_x509_parse_basic.phpt] 
SKIP openssl_x509_parse() basic test for OpenSSL 0.9 [ext/openssl/tests/openssl_x509_parse_basic_v9.phpt] reason: Output requires OpenSSL 0.9
PASS Peer verification enabled for client streams [ext/openssl/tests/peer_verification.phpt] 
PASS Peer verification matches SAN names [ext/openssl/tests/san_peer_matching.phpt] 
FAIL Capture SSL session meta array in stream context [ext/openssl/tests/session_meta_capture.phpt] 
SKIP SNI 001 [ext/openssl/tests/sni_001.phpt] reason: Set SNI_TESTS to enable this test (uses remote resources)
PASS sni_server [ext/openssl/tests/sni_server.phpt] 
FAIL Basic bitwise stream crypto context flag assignment [ext/openssl/tests/stream_crypto_flags_001.phpt] 
PASS TLSv1.1 and TLSv1.2 bitwise stream crypto flag assignment [ext/openssl/tests/stream_crypto_flags_002.phpt] 
FAIL Server bitwise stream crypto flag assignment [ext/openssl/tests/stream_crypto_flags_003.phpt] 
PASS Specific protocol method specification [ext/openssl/tests/stream_crypto_flags_004.phpt] 
PASS TLS server rate-limits client-initiated renegotiation [ext/openssl/tests/stream_server_reneg_limit.phpt] 
PASS Verify host name by default in client transfers [ext/openssl/tests/stream_verify_peer_name_001.phpt] 
PASS Allow host name mismatch when "verify_host" disabled [ext/openssl/tests/stream_verify_peer_name_002.phpt] 
PASS Host name mismatch triggers error [ext/openssl/tests/stream_verify_peer_name_003.phpt] 
FAIL Specific crypto method for ssl:// transports. [ext/openssl/tests/streams_crypto_method.phpt] 
PASS tlsv1.0 stream wrapper [ext/openssl/tests/tlsv1.0_wrapper.phpt] 
PASS tlsv1.1 stream wrapper [ext/openssl/tests/tlsv1.1_wrapper.phpt] 
PASS tlsv1.2 stream wrapper [ext/openssl/tests/tlsv1.2_wrapper.phpt] 
=====================================================================
Number of tests :   91                89
Tests skipped   :    2 (  2.2%) --------
Tests warned    :    0 (  0.0%) (  0.0%)
Tests failed    :    4 (  4.4%) (  4.5%)
Expected fail   :    0 (  0.0%) (  0.0%)
Tests passed    :   85 ( 93.4%) ( 95.5%)
---------------------------------------------------------------------
Time taken      :   21 seconds
=====================================================================

=====================================================================
FAILED TEST SUMMARY
---------------------------------------------------------------------
Capture SSL session meta array in stream context [ext/openssl/tests/session_meta_capture.phpt]
Basic bitwise stream crypto context flag assignment [ext/openssl/tests/stream_crypto_flags_001.phpt]
Server bitwise stream crypto flag assignment [ext/openssl/tests/stream_crypto_flags_003.phpt]
Specific crypto method for ssl:// transports. [ext/openssl/tests/streams_crypto_method.phpt]
=====================================================================
```