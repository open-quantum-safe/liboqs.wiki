liboqs can be configured at compile-time to use any of its algorithms as the "default" key-exchange or digital signature algorithm: it does so through the key-exchange algorithm type OQS_KEM_alg_default and digital signature algorithm type OQS_SIG_alg_default; these are intended for testing purposes and can be changed at compile-time. Care should be exercised if these types are used for other purposes. To change these at compile time, run:

`./configure KEM_DEFAULT=OQS_KEM_alg_frodokem_976_aes SIG_DEFAULT=OQS_SIG_alg_picnic_L1_FS`

then build liboqs as normal (`make -j` and possibly `make install`).

For the Visual Studio build, default algorithms are manually specified in the file VisualStudio/winconfig.h.