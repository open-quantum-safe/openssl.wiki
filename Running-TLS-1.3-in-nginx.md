This page describes how to use TLS 1.3 with the PQC-enabled OpenSSL in nginx 1.17.0.

# Install liboqs and openssl
Assuming you are in `<PATH>`:
* `git clone -b master https://github.com/open-quantum-safe/liboqs.git`
* `git clone -b OQS-OpenSSL_1_1_1-stable https://github.com/open-quantum-safe/openssl.git`
* `cd liboqs`
* (look at the README.md to make sure you have all the prerequisites installed)
* `autoreconf -i`
* `./configure --prefix=<PATH>/openssl/oqs --enable-shared=no`
* `make -j && make install`
* `cd ../openssl`
* `./config no-shared  --prefix=/opt/openssl --openssldir=/opt/openssl`
* `sudo make install`

# Download and build nginx
Download [nginx](http://nginx.org):
* `wget http://nginx.org/download/nginx-1.17.0.tar.gz`
* `tar zxvf nginx-1.17.0.tar.gz`
* `cd nginx-1.17.0`
* `./configure --prefix=/opt/nginx --with-http_ssl_module --with-openssl=/opt/openssl --without-http_gzip_module`
    * For debugging, add `--with-debug`
    * If you get configure errors, make sure you have all the required dependencies (for example, `libpcre3-dev` needs to be installed from a clean Ubuntu 18.04 system.)
* `make`
    * If you get openssl-related errors, edit `obj/Makefile` and make sure the paths to openssl are correct, comment out the openssl re-build, and add liboqs.a to linker along with libcrypto.a and libssl.a
* `sudo make install`

## Configure nginx
If needed, generate a server certificate. For example, for RSA, Picnic, qTESLA (<alg> = "rsa", "picnicL1FS", "qteslaI"):
* `./apps/openssl req -x509 -new -newkey <alg> -keyout <alg>.key -out <alg>.crt -nodes -subj "/C=US/CN=oqstest" -days 365 -config apps/openssl.cnf`
* `sudo cp <alg>.* /opt/nginx/conf`

Follow the [nginx instructions to setup HTTPS](http://nginx.org/en/docs/http/configuring_https_servers.html).
In `/opt/nginx/conf/nginx.conf`:
* Make sure `TLSv1.3` is specified in `ssl_protocols`
* Make sure the right certificate is referenced in `ssl_certificate`
* Specify the server KEX algorithm with the `ssl_ecdh_curve` option, using a valid openssl curve id.

## Start nginx
* To start: `sudo /opt/nginx/sbin/nginx`
* To stop: `sudo /opt/nginx/sbin/nginx -s stop`
* To make sure it is running: `ps -A | grep nginx`

## Test the connection
* `/opt/openssl/bin/openssl s_client -connect localhost:443`

