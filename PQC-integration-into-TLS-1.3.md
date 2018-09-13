
TLS 1.3 provides many efficiency and security benefits over its predecessor. Although the final specification approved by the IETF doesn't support quantum-safe cryptography, it could be added with extensions thanks to TLS 1.3's  modular design.

OpenSSL 1.1.1 (master branch) implements the protocol, although not completely. Our `OQS-OpenSSL_1_1_1-stable` branch provides an experimental integration of quantum-safe cryptography into TLS 1.3 key, supporting both PQC key exchange and authentication. 

Key exchange and authentication have been integrated independently given the TLS 1.3 assumptions and the OpenSSL architecture.

# Key exchange

TLS 1.3 only supports ECDH using pre-defined groups, and so does OpenSSL 1.1.1. We extended the supported algorithms by defining "groups" for the new PQC schemes. Since a DH API is expected, the SSL layer calls into the crypto layer using a DH "generate key"  and "generate message" interface. OQS, on the other hand, supports a 3-step KEM style API. Moreover, the lower-level crypto API doesn't have the context of the SSL-level caller, so we can't know if we are being called from the client or the server side. Because of these limitations, we can't integrate our KEX crypto scheme cleanly at the crypto layer, but must instead do so at the SSL layer itself, forwarding calls to OQS as needed. This has been done in the `extensions_srvr.c` and `extensions_clnt.c` files, where the `key_share` extension is processed. For a PQC KEX, the `key_share` messages contain the OQS KEM messages.

The integration also supports a hybrid KEX, where both a classical and PQC are performed. In this case, the `key_share` is composed of the concatenation of both messages (see `ext_oqs_extra.h` for details). Various proposals have been made to define hybrid schemes for TLS 1.3, such as [Whyte et al.](https://datatracker.ietf.org/doc/html/draft-whyte-qsh-tls13)'s and [Schanck and Stebila](https://tools.ietf.org/html/draft-schanck-tls-additional-keyshare-00)'s, but since OpenSSL's TLS 1.3 implementation is not complete (for example, only one `key_share` extension is supported per message) we opted for this simpler naïve option. 
 
# Authentication

For authentication, we follow the pattern of the ED25519/ED448 to integrate OQS's signature schemes. This results in a deeper integration into the crypto layer, but allows all the functionality (signature, cert management, TLS auth) to be supported. 

# Testing

As described in the README.md, the TLS 1.3 integration can be tested using OpenSSL's `s_client` and `s_server` tools. The library can also be integrated into clients and servers supporting TLS 1.3, such as curl and nginx (see our [nginx wiki](https://github.com/open-quantum-safe/openssl/wiki/Running-TLS-1.3-in-nginx) page).