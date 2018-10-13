There are many files in liboqs master branch and nist-branch that are meant to be similar or identical to each other.  At present, we have no automatic way of syncing those files.  The script at the bottom of this page will display differences between the files.

Here is a list of files that are meant to be synchronized, and a brief statement of whether they are meant to be identical, or what differences are expected.

- `.travis/algorithm-datasheets-check.sh` - Identical, temporarily different until Issue #399 is resolved
- `.travis/all-tests.sh` - Significant differences because of different build systems used
- `.travis/defs.sh` - Identical
- `.travis/free-check.sh` - Identical
- `.travis/global-namespace-check.sh` - Haven't been dealt with yet, see Issue #401
- `.travis/install-clang-format-linux.sh` - Identical
- `.travis/kat-check.sh` - Identical except for lack of kat\_sig
- `.travis/style-check.sh` - Identical
- `docs/.Doxyfile` - Identical except for project name, temporarily different until Issue #372 and #389 are resolved
- `scripts/check_kats.sh` - Identical except for exclusion of SIDH on master branch
- `src/oqs.h` - Identical except for Windows includes, temporarily different until Issue #372 and #389 are resolved
- `src/common/common.h` - Identical except for Windows includes
- `src/common/common.c` - Identical
- `src/common/rand_nist.c` - Identical except for OpenSSL includes
- `src/common/rand.c` - Identical except for OpenSSL and Windows includes, temporarily different until Issue  #389 is resolved
- `src/common/rand.h` - Identical, temporarily different until Issue #389 is resolved
- `src/kem/kem.c` - Identical except for algorithm identifiers and instantiations
- `src/kem/kem.h` - Identical except for algorithm identifiers and includes
- `src/sig/sig.c` - Identical except for algorithm identifiers and instantiations, Windows includes, and the difference that nist-branch has a combined signature+message whereas master has a separate signature
- `src/sig/sig.h` - Identical except for algorithm identifiers and instantiations, Windows includes, and the difference that nist-branch has a combined signature+message whereas master has a separate signature
- `.clang-format` - Identical
- `tests/ds_benchmark.h` - Identical
- `tests/example_kem.c` - Identical
- `tests/example_sig.c` - Identical except for using a different algorithm and the difference that nist-branch has a combined signature+message whereas master has a separate signature
- `tests/kat_kem.c` - Identical except for Windows make directory
- `tests/speed_kem.c` - Identical, temporarily different until Issue #331 is resolved
- `tests/speed_sig.c` - Identical except for the difference that nist-branch has a combined signature+message whereas master has a separate signature, temporarily different until Issue #331 is resolved
- `tests/test_kem.c` - Identical
- `tests/test_sig.c` - Identical except for the difference that nist-branch has a combined signature+message whereas master has a separate signature

```bash
#!/bin/bash

PRINT_GREEN="tput setaf 2"
PRINT_RED="tput setaf 1"
PRINT_RESET="tput sgr 0"
PRINT_YELLOW="tput setaf 3"

if [ ! -d "liboqs-nist" ] ; then
    git clone --branch nist-branch https://github.com/open-quantum-safe/liboqs.git liboqs-nist
fi

if [ ! -d "liboqs-master" ] ; then
    cp -pr liboqs-nist liboqs-master
    cd liboqs-master
    git checkout master
    cd ..
fi

FILES=""
FILES="${FILES} .travis/algorithm-datasheets-check.sh .travis/all-tests.sh .travis/defs.sh .travis/free-check.sh .travis/global-namespace-check.sh .travis/install-clang-format-linux.sh .travis/kat-check.sh .travis/style-check.sh"
FILES="${FILES} docs/.Doxyfile"
FILES="${FILES} scripts/check_kats.sh"
FILES="${FILES} src/oqs.h"
FILES="${FILES} src/common/common.h src/common/common.c src/common/rand_nist.c src/common/rand.c src/common/rand.h"
FILES="${FILES} src/kem/kem.c src/kem/kem.h"
FILES="${FILES} src/sig/sig.c src/sig/sig.h"
# FIXME: Uncomment once Issue #400 lands
# FILES="${FILES} tests/ds_benchmark.h tests/example_kem.c tests/example_sig.c tests/kat_kem.c tests/speed_kem.c tests/speed_sig.c tests/test_kem.c tests/test_sig.c"
FILES="${FILES} .clang-format"

${PRINT_GREEN}
echo "< : nist-branch"
echo "> : master branch"
${PRINT_RESET}

for f in ${FILES} ; do
    ${PRINT_YELLOW}
    echo ${f}
    ${PRINT_RESET}
    diff "liboqs-nist/${f}" "liboqs-master/${f}"
    DIFF_RET_VAL=$?
    if [ -n "${VISUAL_DIFF}" ]; then
        if [ ${DIFF_RET_VAL} -eq 1 ]; then
            ${PRINT_YELLOW}
            read -p "Differences were found in ${f}.  View in graphical diff? " -n 1 -r
            echo    # (optional) move to a new line
            ${PRINT_RESET}
            if [[ $REPLY =~ ^[Yy]$ ]];
            then
                ${VISUAL_DIFF} "liboqs-nist/${f}" "liboqs-master/${f}"
            fi
        fi
    fi
done

# FIXME: Remove once Issue #400 lands
${PRINT_YELLOW}
echo "ds_benchmark.h"
${PRINT_RESET}
diff "liboqs-nist/src/common/ds_benchmark.h" "liboqs-master/tests/ds_benchmark.h"

${PRINT_YELLOW}
echo "example_kem.c"
${PRINT_RESET}
diff "liboqs-nist/src/kem/example_kem.c" "liboqs-master/tests/example_kem.c"

${PRINT_YELLOW}
echo "example_sig.c"
${PRINT_RESET}
diff "liboqs-nist/src/sig/example_sig.c" "liboqs-master/tests/example_sig.c"

${PRINT_YELLOW}
echo "kat_kem.c"
${PRINT_RESET}
diff "liboqs-nist/src/kem/kat_kem.c" "liboqs-master/tests/kat_kem.c"

${PRINT_YELLOW}
echo "speed_kem.c"
${PRINT_RESET}
diff "liboqs-nist/src/kem/speed_kem.c" "liboqs-master/tests/speed_kem.c"

${PRINT_YELLOW}
echo "speed_sig.c"
${PRINT_RESET}
diff "liboqs-nist/src/sig/speed_sig.c" "liboqs-master/tests/speed_sig.c"

${PRINT_YELLOW}
echo "test_kem.c"
${PRINT_RESET}
diff "liboqs-nist/src/kem/test_kem.c" "liboqs-master/tests/test_kem.c"

${PRINT_YELLOW}
echo "test_sig.c"
${PRINT_RESET}
diff "liboqs-nist/src/sig/test_sig.c" "liboqs-master/tests/test_sig.c"
```