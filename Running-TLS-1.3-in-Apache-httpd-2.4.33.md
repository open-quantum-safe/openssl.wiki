**7/12/2018 NOTE: THESE INSTRUCTIONS DO NOT CURRENTLY WORK. THE APACHE SERVER CAN ESTABLISH A SUCCESFUL TLS CONNECTION BUT FAILS TO DELIVER CONTENT OVER HTTPS.**

This page describes how to use TLS 1.3 with the PQC-enabled OpenSSL in Apache 2.4.33. This version of Apache doesn't currently support TLS 1.3, so a patch needs to be applied to enable this version of the protocol; see below. Currently, the OQS-master branch supports PQ key exchange in TLS 1.3, and [PR31](https://github.com/open-quantum-safe/openssl/pull/31) adds the PQ authentication; we use the latter in these instructions.

# Install liboqs and openssl
Assuming you are in `<PATH>`:
* `git clone -b master https://github.com/open-quantum-safe/liboqs.git`
* `git clone -b cp-OQS-master-add-pqc-auth https://github.com/christianpaquin/openssl.git`
* `cd liboqs`
* (look at the README.md to make sure you have all the prerequisites installed)
* `autoreconf -i`
* `./configure --prefix=<PATH>/openssl/oqs --enable-shared`
* `make install`
* `cd ../openssl`
* `./config no-shared  --prefix=/opt/openssl --openssldir=/opt/openssl`
* `make install`

# Setup apache httpd
Download [apache](http://httpd.apache.org/), [apr and apr-util](http://apr.apache.org/), then unpack apache, and unpack apr and apr-util in apache's srclib folder, and create symbolic "apr" and "apr-util" links pointing to their respective folders:
* `wget http://apache.spinellicreations.com//httpd/httpd-2.4.33.tar.gz`
* `wget http://apache.claz.org//apr/apr-1.6.3.tar.gz`
* `wget http://apache.claz.org//apr/apr-util-1.6.1.tar.gz`
* `tar zxvf httpd-2.4.33.tar.gz`
* `cd httpd-2.4.33/srclib/`
* `tar zxvf ../../apr-1.6.3.tar.gz`
* `ln -s apr-1.6.3/ apr`
* `tar zxvf ../../apr-util-1.6.1.tar.gz`
* `ln -s apr-util-1.6.1/ apr-util`
* `cd ..`

## Build apache
Apache needs to be patched to support OpenSSL 1.1.1 and TLS 1.3. Using the text from the section "Apache patch" below, create a file `httpd-2.4.33-tls1.3.patch` and copy it to httpd-2.4.33.

* Make sure you have all the package dependencies: bison, flex, libexpat1-dev, libpcre3-dev (sudo apt-get install ...)
* Apply TLS 1.3 patch:
    * `cd httpd-2.4.33`
    * `patch -p1 < httpd-2.4.33-tls1.3.patch`
    * `cd ..`
* `./configure --prefix=/opt/httpd --with-included-apr --enable-ssl --with-ssl=/opt/openssl --enable-ssl-staticlib-deps --enable-mods-static=ssl`
    * For debug, add `--enable-debugger-mode`
* `make`
* `sudo make install`

## Configure apache
If needed, generate a server certificate. For example, for RSA or Picnic (<alg> = "rsa", "picnicl1fs"):
* `./apps/openssl req -x509 -new -newkey <alg> -keyout <alg>.key -out <alg>.crt -nodes -subj "/C=US/CN=oqstest" -days 365 -config apps/openssl.cnf`
* `sudo cp <alg>.* /opt/httpd/conf`

Modify the configuration. In `/opt/httpd/conf/httpd.conf`:
* Make sure SSL is enabled by including the line: `Include conf/extra/httpd-ssl.conf`
* Uncomment `LoadModule socache_shmcb_module modules/mod_socache_shmcb.so`

In /opt/httpd/conf/extra/httpd-ssl.conf
* Make sure Apache listens to the port you want: `Listen 443`
* Make sure TLSv1.3 is specified: `SSLProtocol TLSv1.3`
* It's useful to set the FQDN to avoid warnings: `ServerName <yourdomain>:<port>`
* Define the key and cert files (as many as you need):
    * `SSLCertificateFile "/opt/httpd/conf/<alg>.crt"`
    * `SSLCertificateKeyFile "/opt/httpd/conf/<alg>.key"`
* Specify which curve to use (`<curve> = frodo, sike503`, etc.): `SSLOpenSSLConfCmd Curves <curve>`

## Start apache
* To start: `/opt/httpd/bin/apachectl -f /opt/httpd/conf/httpd.conf`
    * For debug, add `[-X]`
* To stop: `sudo /opt/httpd/bin/apachectl -k stop`
* To make sure it is running: `ps -A | grep httpd`

## Test the connection
* `/opt/openssl/bin/openssl s_client -connect localhost:443`

## Apache patch
`diff -NarU 1 httpd-2.4.33/modules/ssl/mod_ssl.c httpd-2.4.33-tlsv1.3/modules/ssl/mod_ssl.c`  
`--- httpd-2.4.33/modules/ssl/mod_ssl.c  2018-06-11 17:23:41.491203867 +0000`  
`+++ httpd-2.4.33-tlsv1.3/modules/ssl/mod_ssl.c  2018-06-11 17:16:30.665836041 +0000`  
`@@ -147,3 +147,3 @@`  
` #ifdef HAVE_TLSV1_X`  
`-#define SSL_PROTOCOLS SSLv3_PROTO_PREFIX "TLSv1|TLSv1.1|TLSv1.2"`  
`+#define SSL_PROTOCOLS SSLv3_PROTO_PREFIX "TLSv1|TLSv1.1|TLSv1.2|TLSv1.3"`  
` #else`  
`diff -NarU 1 httpd-2.4.33/modules/ssl/ssl_engine_config.c httpd-2.4.33-tlsv1.3/modules/ssl/ssl_engine_config.c`  
`--- httpd-2.4.33/modules/ssl/ssl_engine_config.c        2018-06-11 17:23:41.495203879 +0000`  
`+++ httpd-2.4.33-tlsv1.3/modules/ssl/ssl_engine_config.c        2018-06-11 17:16:30.665836041 +0000`  
`@@ -1439,2 +1439,5 @@`  
`         }`  
`+        else if (strcEQ(w, "TLSv1.3")) {`  
`+            thisopt = SSL_PROTOCOL_TLSV1_3;`  
`+        }`  
` #endif`  
`diff -NarU 1 httpd-2.4.33/modules/ssl/ssl_engine_init.c httpd-2.4.33-tlsv1.3/modules/ssl/ssl_engine_init.c`  
`--- httpd-2.4.33/modules/ssl/ssl_engine_init.c  2018-06-11 17:23:41.495203879 +0000`  
`+++ httpd-2.4.33-tlsv1.3/modules/ssl/ssl_engine_init.c  2018-06-11 17:16:30.665836041 +0000`  
`@@ -569,2 +569,3 @@`  
`                      (protocol & SSL_PROTOCOL_TLSV1_2 ? "TLSv1.2, " : ""),`  
`+                    (protocol & SSL_PROTOCOL_TLSV1_3 ? "TLSv1.3, " : ""),`  
` #endif`  
`@@ -601,2 +602,7 @@`  
`     }`  
`+    else if (protocol == SSL_PROTOCOL_TLSV1_3) {`  
`+        method = mctx->pkp ?`  
`+            TLSv1_3_client_method() : /* proxy */`  
`+            TLSv1_3_server_method();  /* server */`  
`+    }`  
` #endif`  
`@@ -640,2 +646,6 @@`  
`     }`  
`+`  
`+    if (!(protocol & SSL_PROTOCOL_TLSV1_3)) {`  
`+        SSL_CTX_set_options(ctx, SSL_OP_NO_TLSv1_3);`  
`+    }`  
` #endif`  
`@@ -644,3 +654,5 @@`  
`     /* We first determine the maximum protocol version we should provide */`  
`-    if (protocol & SSL_PROTOCOL_TLSV1_2) {`  
`+    if (protocol & SSL_PROTOCOL_TLSV1_3) {`  
`+        prot = TLS1_3_VERSION;`  
`+    } else if (protocol & SSL_PROTOCOL_TLSV1_2) {`  
`         prot = TLS1_2_VERSION;`  
`@@ -665,2 +677,5 @@`  
`      * but we do not allow holes between max and min */`  
`+    if (prot == TLS1_3_VERSION && protocol & SSL_PROTOCOL_TLSV1_2) {`  
`+        prot = TLS1_2_VERSION;`  
`+    }`  
`     if (prot == TLS1_2_VERSION && protocol & SSL_PROTOCOL_TLSV1_1) {`  
`diff -NarU 1 httpd-2.4.33/modules/ssl/ssl_private.h httpd-2.4.33-tlsv1.3/modules/ssl/ssl_private.h`  
`--- httpd-2.4.33/modules/ssl/ssl_private.h      2018-06-11 17:23:41.495203879 +0000`  
`+++ httpd-2.4.33-tlsv1.3/modules/ssl/ssl_private.h      2018-06-11 17:16:30.665836041 +0000`  
`@@ -374,4 +374,5 @@`  
` #define SSL_PROTOCOL_TLSV1_2 (1<<4)`  
`+#define SSL_PROTOCOL_TLSV1_3 (1<<5)`  
` #define SSL_PROTOCOL_ALL   (SSL_PROTOCOL_BASIC| \`  
`-                            SSL_PROTOCOL_TLSV1_1|SSL_PROTOCOL_TLSV1_2)`  
`+                            SSL_PROTOCOL_TLSV1_1|SSL_PROTOCOL_TLSV1_2|SSL_PROTOCOL_TLSV1_3)`  
` #else`  