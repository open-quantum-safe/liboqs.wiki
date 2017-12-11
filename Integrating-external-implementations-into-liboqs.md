Our goal for integrating new external implementations into liboqs is to not modify the original external implementation: instead we want to apply patches to the original code such the patched code satisfies all the source code requirements in liboqs and builds without warnings.

All key exchange algorithms in liboqs are accessed through a common API described under `src/kex.h`. Concrete key exchange implementations are called from a wrapper, `src/kex.c`, implementing the API. Concrete key exchange implementations implement the API under `src/kex.h`.  Public interface methods start with a prefix `OQS_KEX_`.

If a method is not exposed publicly then it should be declared static or else global namespace
pollution error will be flagged causing the build to fail.  See [Coding conventions](https://github.com/open-quantum-safe/liboqs/wiki/Coding-conventions) for more information on our coding style and conventions.

It is recommended that `.travis-tests.sh` is run before pushing with the concerned algorithm enabled.  This will run most of the tests used by our continuous integration system and help detect possible flaws before pushing.

To add a new implementation to liboqs, follow the procedure below.  You can see an example in the `patches/kex_rlwe_newhope_avx2` subdirectory.
	
Non-patch related changes for integration
-----------------------------------------

`configure.ac` and `Makefile.am` at the top level have to be updated to include the new algorithm.
Please consult those files to see how new algorithms are integrated.

`.travis/style-check.sh` needs to updated to skip checking the style of the original code.  Please consult the file for an example.

Creation of patch
-----------------

### 1. Add original source code

Check in the original source code in an appropriately named directory under `src`.  

### 2. Create patches

Make all the changes required to create at least two patches:

- patch0.patch contains Makefile.am
- patch1.patch contains all the changes to be applied during building such that all the tests under .travis directory pass.

All the patches for external key exchange algorithms reside under: `patches/{key exchange algorithm name}`.

The patches are named serially:

	patch0.patch
	patch1.patch
	...

`patches/apply-patch.sh` script applies the patches.

The reason to have `Makefile.am` as a separate patch, i.e. `patch0.patch`, is that this patch has to be applied whether the algorithm is enabled or not. autoconf-based builds require the presence of `Makefile.am` to generate `Makefile`; whether `Makefile` gets called or not depends on whether the algorithm is enabled or not.

### 3. Add to build system

Update `configure.ac` and `Makefile.am` to add an option for enabling your newly added algorithm.

### 4. Update continuous integration system

`.travis.yml` and `.travis-tests.sh` need to be updated to build the newly added algorithm in the Travis continuous integration system.  In `.travis.yml`, add your algorithm to at least one of the build configurations using an environment variable.  In `.travis-tests.sh`, you will need to add a block of code that translates that environment variable into the appropriate `./configure` argument.

Cleanup after patch application
-------------------------------

`cleanup-patch.sh` reverts the patched implementation to its original state before the application of the patch.
