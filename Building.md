This page contains instructions for building liboqs on the following platforms:

- [OpenBSD](#openBSD)
- [ARM](#arm)

# OpenBSD

Install the dependencies using pkg_add:

	pkg_add automake libtool
	pip3 install pytest

Set the environment variables `AUTOCONF_VERSION` and
`AUTOMAKE_VERSION` to a version installed on your system.

	export AUTOCONF_VERSION=`ls -1 /usr/local/bin/autoreconf-* | sort | tail -n 1 | cut -d'-' -f2`
	export AUTOMAKE_VERSION=`ls -1 /usr/local/bin/automake-* | sort | tail -n 1 | cut -d'-' -f2`

Then proceed with the getting the source and building as you would on the Ubuntu operating system.

# ARM

Binaries for ARM can be cross-compiled from Ubuntu Linux.  Builds are tested using the Travis continuous integration system on Ubuntu 14.04.5 with QEMU target CPU Cortex-A8.

In order to cross compile, you need to have an appropriate toolchain installed, and to test you need QEMU installed. On Ubuntu:

	sudo apt install gcc-arm-linux-gnueabi libc6-dev-armel-cross qemu

Once the toolchain is installed, you can use the following scripts to build and test ARM builds from Ubuntu Linux:

	scripts/arm-cross-compile.sh
	scripts/arm-run-tests-qemu.sh

At present there are still some quirks with our ARM build, including problems with Picnic and qTESLA and the known answer tests causing build errors or segmentation faults.  See issues [#461](https://github.com/open-quantum-safe/liboqs/issues/461), [#462](https://github.com/open-quantum-safe/liboqs/issues/462), and [#463](https://github.com/open-quantum-safe/liboqs/issues/463).



