- [OpenBSD](#openbsd)
- [Building on Windows using MSYS2 and Mingw](#building-on-windows-using-MSYS2-and-Mingw)
- [Cross-compiling on Linux for ARM](#cross-compiling-on-linux-for-ARM)
- [Cross-compiling on Debian/Ubuntu Linux for Windows](#cross-compiling-on-debianubuntu-linux-for-windows)
- [Cross-compiling on Arch Linux for Windows](#cross-compiling-on-arch-linux-for-windows)

# OpenBSD

Install the dependencies using `pkg_add`:

```bash
pkg_add cmake ninja
pkg_add -r python
pip3 install pytest pytest-xdist
````

Then proceed with the remaining instructions [here](https://github.com/open-quantum-safe/liboqs/blob/master/README.md#linuxmacOS).

# Building on Windows using MSYS2 and Mingw

1. Install required components:
#### 64 bit
Using the mingw64.exe shell:
```bash
pacman -S git \
          mingw-w64-x86_64-cmake \
          mingw-w64-x86_64-ninja \
          mingw-w64-x86_64-python-pytest \
          mingw-w64-x86_64-python-pytest-xdist \
          mingw-w64-x86_64-toolchain
```
#### 32 bit
Using mingw32.exe shell:
```bash
pacman -S git \
          mingw-w64-i686-cmake \
          mingw-w64-i686-ninja \
          mingw-w64-i686-python-pytest \
          mingw-w64-i686-python-pytest-xdist \
          mingw-w64-i686-toolchain
```
and continue according to [paragraph 2](https://github.com/open-quantum-safe/liboqs#linuxmacos) of the quick-start instructions for building liboqs.

# Cross-compiling

## Cross-compiling on Linux for ARM

Binaries for ARM can be cross-compiled on Linux.  In order to do so, you need to supply CMake with an appropriate [toolchain](https://cmake.org/cmake/help/latest/manual/cmake-toolchains.7.html) file.  

For example, to cross compile for a Raspberry Pi on an x86-64 Ubuntu Bionic machine:

```bash
apt install gcc-8-arm-linux-gnueabihf
mkdir build && cd build
cmake -GNinja -DCMAKE_TOOLCHAIN_FILE=../.CMake/toolchain_rasppi.cmake -DOQS_USE_OPENSSL=OFF ..
ninja
````

## Cross-compiling on Debian/Ubuntu Linux for Windows

Binaries for Windows AMD64 can be cross-compiled on Linux.  In order to do so, you need to supply CMake with an appropriate [toolchain](https://cmake.org/cmake/help/latest/manual/cmake-toolchains.7.html) file.  The following example shows how to use the toolchain for Windows AMD64 compilation.  The subsequent section shows how to build using a different approach.

```bash
apt install gcc-mingw-w64
mkdir build && cd build
cmake -GNinja -DCMAKE_TOOLCHAIN_FILE=../.CMake/toolchain_windows-amd64.cmake ..
ninja
```

### Cross-building a Windows DLL

To compile for Windows AMD64 from Ubuntu Bionic and create a `liboqs.dll` file

	apt install cmake gcc gcc-mingw-w64 ninja-build
	git clone https://github.com/open-quantum-safe/liboqs
	cd liboqs
	mkdir build && cd build
	cmake -GNinja -DCMAKE_TOOLCHAIN_FILE=../.CMake/toolchain_windows-amd64.cmake -DOQS_DIST_BUILD=ON -DBUILD_SHARED_LIBS=ON ..
	ninja

This will generate a `bin/liboqs.dll` file in the `build` directory that you will need to copy to Windows. You should configure it to be available via the PATH environment variable.

## Cross-compiling on Arch Linux for Windows

1. You need to enable the [ownstuff](https://github.com/Martchus/PKGBUILDs#binary-repository) repository.

2. Install required components:
```bash
pacman -S git \
          mingw-w64-cmake \
          mingw-w64-openssl \
          mingw-w64-toolchain \
          ninja
```

3. Get the source:
```bash
git clone -b master https://github.com/open-quantum-safe/liboqs.git
cd liboqs
```

4. Build:
#### 64 bit
```bash
mkdir build && cd build
x86_64-w64-mingw32-cmake .. -GNinja
ninja
```
#### 32 bit
```bash
mkdir build && cd build
i686-w64-mingw32-cmake .. -GNinja
ninja
```
