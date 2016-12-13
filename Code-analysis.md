## Static analysis using scan-build

We occasionally run Clang's static analyzer scan-build ([http://clang-analyzer.llvm.org/scan-build.html](http://clang-analyzer.llvm.org/scan-build.html)) on liboqs.  Our goal is for scan-build to pass with no warnings.  It can be run as follows:

~~~
make clean
scan-build make
~~~
