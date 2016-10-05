To sync this fork with the upstream OpenSSL repository:

- Have a clean copy of the repository on the intended branch (`OpenSSL_1_0_2-stable`)
- `git merge openssl/OpenSSL_1_0_2-stable`
- Test the merged source code (configure, build, test)
- Sync the local repository with GitHub

To sync this repository's liboqs submodule with the main repository: (see https://developer.atlassian.com/blog/2015/05/the-power-of-git-subtree/)

- `git subtree pull --prefix vendor/liboqs https://github.com/open-quantum-safe/liboqs.git master --squash`