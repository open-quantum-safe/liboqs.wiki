_[This page refers to old instructions, and is temporarily obsolete.  We plan to revise it later in 2018 / early 2019.]_

## Static analysis using scan-build

We occasionally run Clang's static analyzer scan-build ([http://clang-analyzer.llvm.org/scan-build.html](http://clang-analyzer.llvm.org/scan-build.html)) on liboqs.  Our goal is for scan-build to pass with no warnings.  It can be run as follows:

~~~
make clean
scan-build make
~~~


## Valgrind

Valgrind should be run against `test_kex` periodically to check for memory errors. It should return no errors when run as shown below (i.e. is should say: `All heap blocks were freed -- no leaks are possible`).

~~~
valgrind --leak-check=full ./test_kex
~~~

If any errors are found the output of Valgrind can be used to find and fix them. The easiest way to do this is to recompile without optimizations (`-O0`) and with debugging symbols turned on (`-g`) then run Valgrind again. With these options set Valgrind should be able to locate errors by file and line number,