This page contains instructions for building liboqs on:

- [OpenBSD](#openbsd)
- [ARM](#arm)

# OpenBSD

Install the dependencies using `pkg_add`:

```bash
pkg_add cmake ninja
pkg_add -r python
pip3 install pytest pytest-xdist
````

Then proceed with the remaining instructions [here](https://github.com/open-quantum-safe/liboqs/blob/master/README.md#linuxmacOS).

# ARM

Binaries for ARM can be cross-compiled on Linux.  In order to do so, you need to supply CMake with an appropriate [toolchain](https://cmake.org/cmake/help/latest/manual/cmake-toolchains.7.html) file.  

For example, to cross compile for a Raspberry Pi on an x86-64 Ubuntu Bionic machine:

```bash
apt install gcc-8-arm-linux-gnueabihf
mkdir build && cd build
cmake -GNinja -DCMAKE_TOOLCHAIN_FILE=../.CMake/toolchain-rasppi.cmake -DUSE_OPENSSL=OFF ..
ninja
````

At present, there is a known bug involving running qTESLA on ARM: see issue [#578](https://github.com/open-quantum-safe/liboqs/issues/578).



