All key exchange algorithms in liboqs are accessed through a common API described under `src/kex.h`. Concrete key exchange implementations are called from a wrapper, `src/kex.c`. Concrete key exchange implementations implement the API under `src/kex.h`.  Public interface methods start with a prefix `OQS_KEX_`.

If a method is not exposed publicly then it should be declared static or else global namespace
pollution error will be flagged causing the build to fail.  See [Coding conventions](https://github.com/open-quantum-safe/liboqs/wiki/Coding-conventions) for more information on our coding style and conventions.

In order to ease the process of integrating external contributions without affecting the original source code, we have adopted a patch-based approach. In this approach we create a patch using git diff. First the original code is checked in, then the code is updated until all the tests on running .travis-tests.sh pass.
This means the updated code satisfies all the rules to be integrated into liboqs. A patch file is then created by taking the difference between the latest original checked in code and the locally updated code. Once the patch file has been created the local updates can be reverted.    

Newly created patch file, e.g. patch0.patch, should be placed under its own folder under patches/ directory.
All the patches for external key exchange algorithms reside under: `patches/{key exchange algorithm name}`.
For e.g. if the patch was created for avx2 for newhope then following naming convention can be used for the subfolder under patches directory:
 
kex_rlwe_newhope_avx2/patch0.patch

Update `configure.ac`, top level `Makefile.am`, `.travis.yml` and `.travis-tests.sh` to include the new algorithm in the build and process. `.travis/style-check.sh` needs to updated to skip checking the style of the original code.

Update `kex.h`, `kex.c` and `test_kex.c` for the algorithm to included for testing.

A good way to get an idea of how to do the above will be to take a look at an existing integration for e.g.
kex_rlwe_newhope_avx2.

`patches/apply-patch.sh` script applies the patches during the build.
`cleanup-patch.sh` reverts the changes bringing the branch back to what it was before the application of the patch.