To sync this fork with the upstream OpenSSL branch `<branch>` (`1.0.2` or `1.1.1`):

- `git clone --branch OQS-OpenSSL_<branch>-stable https://github.com/open-quantum-safe/openssl.git`
- `git remote add openssl https://github.com/openssl/openssl.git`
- `git fetch openssl`
- `git merge openssl/OpenSSL_<branch>-stable`
- Test the merged source code (configure, build, test)
- Sync the local repository with GitHub
