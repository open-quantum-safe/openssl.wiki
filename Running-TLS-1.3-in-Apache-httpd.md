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
* Make sure you have all the package dependencies: bison, flex, libexpat1-dev, libpcre3-dev (sudo apt-get install ...)
* Apply TLS 1.3 patch (TODO)
* `./configure --prefix=/opt/httpd --with-included-apr --enable-ssl --with-ssl=/opt/openssl --enable-ssl-staticlib-deps --enable-mods-static=ssl [--enable-debugger-mode]`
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
* Define the key and cert files (as many as you need): `SSLCertificateFile "/opt/httpd/conf/<alg>.crt"`and 
`SSLCertificateKeyFile "/opt/httpd/conf/alg.key"`
* Specify which curve to use (`<curve> = frodo, sike503`, etc.): `SSLOpenSSLConfCmd Curves <curve>`

## Start apache
* To start: `/opt/httpd/bin/apachectl -f /opt/httpd/conf/httpd.conf [-X]`
* To stop: `sudo /opt/httpd/bin/apachectl -k stop`
* To make sure it is running: `ps -A | grep httpd`

## Test the connection
* `/opt/openssl/bin/openssl s_client -connect localhost:443`
