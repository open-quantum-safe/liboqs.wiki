All key exchange algorithms in liboqs are accessed through a common API described under `src/kex.h`. Concrete key exchange implementations are called from a wrapper, `src/kex.c`. Concrete key exchange implementations implement the API under `src/kex.h`.  Public interface methods start with a prefix `OQS_KEX_`.

If a method is not exposed publicly then it should be declared static or else global namespace
pollution error will be flagged causing the build to fail.  See [Coding conventions](https://github.com/open-quantum-safe/liboqs/wiki/Coding-conventions) for more information on our coding style and conventions.

You will need to update `configure.ac`, top level `Makefile.am`, `.travis.yml` and `.travis-tests.sh` to include the new algorithm in the build and process.  Update `kex.h`, `kex.c` and `test_kex.c` for the algorithm to included for testing.
