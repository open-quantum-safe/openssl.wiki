To sync this fork with the upstream OpenSSL 1.1.1 branch:

- `git clone --branch OQS-OpenSSL_1_1_1-stable https://github.com/open-quantum-safe/openssl.git`
- `git remote add openssl https://github.com/openssl/openssl.git`
- `git fetch openssl`
- `git merge openssl/OpenSSL_1_1_1-stable`
- Test the merged source code (`./config`, `make`, `make tests`)
- `git push`
