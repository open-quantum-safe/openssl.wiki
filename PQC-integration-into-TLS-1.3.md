
TLS 1.3 provides many efficiency and security benefits over its predecessor. Although the final specification approved by the IETF doesn't support quantum-safe cryptography, it could be added with extensions thanks to TLS 1.3's  modular design.

OpenSSL 1.1.1's master branch implements the TLS 1.3 protocol. Our `OQS-OpenSSL_1_1_1-stable` branch provides an experimental integration of quantum-safe cryptography into TLS 1.3 key, supporting post-quantum key exchange and authentication, both stand-alone and in hybrid mode (in combination with a classical scheme). 

Key exchange and authentication have been integrated independently given the TLS 1.3 assumptions and the OpenSSL architecture.

# Key exchange

TLS 1.3 only supports ECDH using pre-defined groups, and so does OpenSSL 1.1.1. We extended the supported algorithms by defining "groups" for the new PQC schemes. Since a DH API is expected, the SSL layer calls into the crypto layer using a DH "generate key"  and "generate message" interface. OQS, on the other hand, supports a 3-step KEM style API. Moreover, the lower-level crypto API doesn't have the context of the SSL-level caller, so we can't know if we are being called from the client or the server side. Because of these limitations, we can't integrate our KEX crypto scheme cleanly at the crypto layer, but must instead do so at the SSL layer itself, forwarding calls to OQS as needed. This has been done in the `extensions_srvr.c` and `extensions_clnt.c` files, where the `key_share` extension is processed. For a PQC KEX, the `key_share` messages contain the OQS KEM messages.

The integration also supports a hybrid KEX, where both a classical and a PQC exchange are performed. In this case, the `key_share` is composed of the concatenation of both messages (see `ext_oqs_extra.h` for details). Various proposals have been made to define hybrid schemes for TLS 1.3, such as [Whyte et al.](https://datatracker.ietf.org/doc/html/draft-whyte-qsh-tls13)'s and [Schanck and Stebila](https://tools.ietf.org/html/draft-schanck-tls-additional-keyshare-00)'s, but we opted for this simpler option as a first step.
 
# Authentication

For authentication, we follow the pattern of the ED25519/ED448 to integrate OQS's signature schemes. This results in a deeper integration into the crypto layer, but allows all the functionality (signature, cert management, TLS auth) to be supported.

Hybrid authentication is also supported. In that case, a classical and a PQC signature are generated on the same data, and the resulting signatures are concatenated; the classical and PQC keys are also concatenated when serialized. The signed data is first hashed using the SHA-2 hash function matching the security level of the OQS scheme (SHA256 for L1, SHA384 for L2/L3, SHA512 for L4/L5) before being signed by the classical algorithm (which can't support arbitrarily long messages), and is passed directly to the OQS signature API. The hybrid scheme is identified as a new combo scheme with a unique NID. Currently, ECDSA-p256 and RSA3072 hybrids are supported with L1 OQS schemes, and ECDSA-p384 hybrids is supported with L3 schemes. For details, see the `oqs_meth.c` file. Various proposals have been made to define hybrid authentication for TLS 1.3 (see the [Transitioning to a Quantum-Resistant PKI](https://eprint.iacr.org/2017/460.pdf) paper for a summary), but we opted for this simpler option as a first step.

We use the following private-use TLS 1.3 code points to identify the PQC and hybrid schemes:

| Scheme | Code point |
|--------|------------|
| `picnicL1FS` | `0xfe00` |
| `qteslaI` | `0xfe01` |
| `qteslaIIIsize` | `0xfe02` |
| `qteslaIIIspeed` | `0xfe03` |
| `p256_picnicL1FS` | `0xfe04` |
| `rsa3072_picnicL1FS` | `0xfe05 ` |
| `p256_qteslaI` | `0xfe06` |
| `rsa3072_qteslaI` | `0xfe07` |
| `p384_qteslaIIIsize` | `0xfe08` |
| `p384_qteslaIIIspeed` | `0xfe09` |





# Testing

As described in the README.md, the TLS 1.3 integration can be tested using OpenSSL's `s_client` and `s_server` tools. For example, the following instructions will generate a hybrid ECDSA-P256 / qTESLA-I certificate and use it for hybrid authentication, while performing a ECDHE-P256 / SIKE503 hybrid key exchange:

`apps/openssl req -x509 -new -newkey p256_qteslaI -keyout p256_qteslaI.key -out p256_qteslaI.crt -nodes -subj "/CN=oqstest" -days 365 -config apps/openssl.cnf`

`apps/openssl s_server -cert p256_qteslaI.crt -key p256_qteslaI.key -HTTP -tls1_3 &`

`apps/openssl s_client -curves p256-sike503 -connect localhost:4433`


The library can also be integrated into clients and servers supporting TLS 1.3, such as curl and nginx (see our [nginx wiki](https://github.com/open-quantum-safe/openssl/wiki/Running-TLS-1.3-in-nginx) page). The [OQS testing project](https://github.com/open-quantum-safe/testing) contains scripts to test the various options.