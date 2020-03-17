This page contains instructions for building liboqs on the following platforms:

- [OpenBSD](#openbsd)
- [ARM](#arm)

# OpenBSD

Install the dependencies using pkg_add:

	pkg_add cmake ninja
	pip3 install pytest pytest-xdist

Then proceed the remaining instructions [here](https://github.com/open-quantum-safe/liboqs/blob/master/README.md#linuxmacOS).

# ARM

Binaries for ARM can also be cross-compiled on Linux.  In order to cross compile, you need to have an appropriate toolchain installed, and then supplying CMake with an appropriate [toolchain](https://cmake.org/cmake/help/latest/manual/cmake-toolchains.7.html) file.  

For example, to cross compile for a Raspberry Pi from Ubuntu Bionic:

	apt install gcc-8-arm-linux-gnueabihf
	mkdir build && cd build
	cmake -GNinja -DCMAKE_TOOLCHAIN_FILE=../.CMake/toolchain-rasppi.cmake -DUSE_OPENSSL=OFF ..
	ninja

At present there is a known bug involving running qTESLA on ARM see issue [#578](https://github.com/open-quantum-safe/liboqs/issues/578).



