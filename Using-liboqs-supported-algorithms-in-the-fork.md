If an algorithm is provided by liboqs but has not been listed as being supported by OQS-OpenSSH, it can still be used through either one of the two following methods:

- [oqsdefault](#oqsdefault)
- [Code Generation](#code-generation)

## oqsdefault

liboqs can be configured at compile-time to use any of its algorithms as the "default" algorithm.  If OpenSSL is told to use `oqs-kem-default` or `oqsdefault`, then it will respectively use whichever KEM or signature algorithm was set as the default in liboqs at compile time.

1. Follow instructions [here](https://github.com/open-quantum-safe/liboqs/wiki/oqsdefault) to compile liboqs with your preferred default algorithms.

2. Recompile OpenSSL against the newly built liboqs as in the Quickstart section [here](https://github.com/open-quantum-safe/openssl/tree/readme-update#quickstart)

3. Taking `oqs-kem-default` to be the `<KEX>` and `oqsdefault` to be the `<SIG>`, follow the instructions [here](https://github.com/open-quantum-safe/openssl/tree/readme-update#running).

## Code Generation

The `oqs-template` folder contains a mechanism by which the code to add a new key-exchange or digital signature algorithm is automatically generated and inserted at the appropriate locations in the OpenSSL code base. If support for a new algorithm is required, the steps for adding it can be found in the [Contributing Guide](https://github.com/open-quantum-safe/openssl/wiki/Contributing-Guide).