## Adding a key exchange algorithm

The TLS 1.3 key exchange integration is done at the TLS layer (start looking in `ssl/statem/extensions_(clnt,srvr).c`). It would have been nice to integrate in the crypto EVP layer, but it wasn't possible given the asymmetric nature of the KEM API (genkey, encrypt, decrypt) and the lack of role context when the Diffie-Hellman EVP functions are invoked. 

We use a templating system to generate code related to the specific algorithms we have.  Adding a new key exchange algorithm from liboqs means simply adding metadata to `oqs_template/generate.yml`, then running `python3 oqs_template/generate.py`.

## Adding an authentication mechanism

To add a new algorithm <NEWALG> with OID <NEWOID>:

1. Define `<NEWOID>` in `crypto/objects/objects.txt` and `crypto/objects/obj_xref.txt`, add `<NEWALG>` to `crypto/objects/obj_mac.num`, incrementing the last NID value, and run `make generate_crypto_objects` to re-generate objects-related files (`obj_dat.h`, `obj_mac.num`, `obj_mac.h`)
2. Run `grep -r ADD_MORE_OQS_SIG_HERE` and add new code following the example of other OQS schemes.

Lifecycle for OQS-OpenSSL\_1\_1\_1-stable
-----------------------------------------

**Release cycle:** We aim to make releases of OQS-OpenSSL\_1\_1\_1-stable on a bi-monthly basis, either when there has been a new release of OpenSSL 1.1.1 or when we have made changes to our fork.

See the README.md files of [liboqs](https://github.com/open-quantum-safe/liboqs/blob/master/README.md) for information about the algorithm lifecycle within liboqs.

**TLS compatibility:** The ciphersuite numbers and message formats used for post-quantum and hybrid key exchange and authentication are experimental, and may change between releases of OQS-OpenSSL\_1\_1\_1-stable.

Integration tests
-----------------

Integration tests are available under the `oqs_test` directory; see the [README.md](https://github.com/open-quantum-safe/openssl/blob/OQS-OpenSSL_1_1_1-stable/oqs_test/README.md) for details on how to run the tests locally.

