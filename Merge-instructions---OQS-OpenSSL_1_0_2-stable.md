To sync the `OQS-OpenSSL_1_0_2-stable` branch with the upstream OpenSSL repository:

- If you have not already checked out this branch:
    - `git clone https://github.com/open-quantum-safe/openssl.git`
    - `git checkout OQS-OpenSSL_1_0_2-stable`
- `git remote add openssl https://github.com/openssl/openssl.git`
- `git fetch openssl`
- `git merge openssl/OpenSSL_1_0_2-stable`
- Test the merged source code (`./configure`, `make`, `make tests`)
- `git push`