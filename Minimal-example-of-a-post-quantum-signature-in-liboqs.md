Below is a minimal example of a post-quantum signature method implemented in **liboqs**. 
```C
/*
 * minimal_sig_oqs.c
 *
 * Minimal example of a post-quantum signature method implemented in liboqs.
 *
*/
#include <stdio.h>
#include <stdlib.h>

#include <oqs/common.h>
#include <oqs/rand.h>
#include <oqs/sig.h>

/* Helper macro for displaying hexadecimal strings */
#define PRINT_HEX_STRING(label, str, len)                    \
{                                                            \
    printf("%-20s (%4zu bytes):  ", (label), (size_t)(len)); \
    for (size_t i = 0; i < (len); i++)                       \
    {                                                        \
        printf("%02X", ((unsigned char *)(str))[i]);         \
    }                                                        \
    printf("\n");                                            \
}

/* Helper macro for partially displaying hexadecimal strings */
#define PRINT_PARTIAL_HEX_STRING(label, str, len, sub_len)           \
{                                                                    \
    printf("%-20s (%4zu bytes):  ", (label), (size_t)(len));         \
    for (size_t i = 0; i < (sub_len); i++)                           \
    {                                                                \
        printf("%02X", ((unsigned char *)(str))[i]);                 \
    }                                                                \
    printf("...");                                                   \
    for (size_t i = 0; i < (sub_len); i++)                           \
    {                                                                \
        printf("%02X", ((unsigned char *)(str))[len - sub_len + i]); \
    }                                                                \
    printf("\n");                                                    \
}

/* Cleaning up memory etc */
void cleanup(uint8_t* msg, size_t msg_len, uint8_t* sig, size_t sig_len,
             uint8_t* pub, uint8_t* priv, OQS_SIG* s, OQS_RAND* rnd);

int main(void)
{
    uint8_t* priv = NULL; // Private key
    uint8_t* pub = NULL;  // Public key
    uint8_t* msg = NULL;  // Message
    size_t msg_len = 0;   // Message's length
    uint8_t* sig = NULL;  // Signature
    size_t sig_len = 0;   // Signature's length

    enum OQS_SIG_algid alg_name = OQS_SIG_picnic_default; // Algorithm name
    // Equivalent to OQS_SIG_picnic_L1_FS

    OQS_RAND* rnd = NULL; // Source of randomness
    OQS_SIG* s = NULL;    // OQS_SIG structure

    /* Setup the source of randomness */
    rnd = OQS_RAND_new(OQS_RAND_alg_urandom_chacha20);
    if (rnd == NULL)
    {
        eprintf("ERROR: Setting up the randomness source!\n");
        cleanup(msg, msg_len, sig, sig_len, pub, priv, s, rnd);

        return EXIT_FAILURE;
    }

    /* Populate the OQS_SIG structure, here's where liboqs sets up
     * the specific details of the selected SIG implementation */
    s = OQS_SIG_new(rnd, alg_name);
    if (s == NULL)
    {
        eprintf("ERROR: OQS_SIG_new failed!\n");
        cleanup(msg, msg_len, sig, sig_len, pub, priv, s, rnd);

        return EXIT_FAILURE;
    }

    /* Proceed with the signature generation */
    printf("=====================================================\n");
    printf("Sample computation for signature method: %s\n", s->method_name);
    printf("=====================================================\n");

    /* Private key memory allocation */
    priv = malloc(s->priv_key_len);
    if (priv == NULL)
    {
        eprintf("ERROR: priv malloc failed!\n");
        cleanup(msg, msg_len, sig, sig_len, pub, priv, s, rnd);

        return EXIT_FAILURE;
    }

    /* Public key memory generation */
    pub = malloc(s->pub_key_len);
    if (pub == NULL)
    {
        eprintf("ERROR: pub malloc failed!\n");
        cleanup(msg, msg_len, sig, sig_len, pub, priv, s, rnd);

        return EXIT_FAILURE;
    }

    /* Signature generation */
    int success = OQS_SIG_keygen(s, priv, pub);
    if (success != 1)
    {
        eprintf("ERROR: OQS_SIG_keygen failed!\n");
        cleanup(msg, msg_len, sig, sig_len, pub, priv, s, rnd);

        return EXIT_FAILURE;
    }

    PRINT_HEX_STRING("Private key", priv, s->priv_key_len)
    PRINT_HEX_STRING("Public key", pub, s->pub_key_len)

    /* Allocates the memory for the message to sign */
    msg_len = 64; // TODO: randomize based on scheme's max length
    msg = malloc(msg_len);
    if (msg == NULL)
    {
        eprintf("ERROR: msg malloc failed!\n");
        cleanup(msg, msg_len, sig, sig_len, pub, priv, s, rnd);

        return EXIT_FAILURE;
    }

    /* Generates the message to sign */
    OQS_RAND_n(rnd, msg, msg_len);
    PRINT_HEX_STRING("Message", msg, msg_len)

    /* Allocates memory for the signature */
    sig_len = s->max_sig_len;
    sig = malloc(sig_len);
    if (sig == NULL)
    {
        eprintf("ERROR: sig malloc failed!\n");
        cleanup(msg, msg_len, sig, sig_len, pub, priv, s, rnd);

        return EXIT_FAILURE;
    }

    /* Signs the message */
    success = OQS_SIG_sign(s, priv, msg, msg_len, sig, &sig_len);
    if (success != 1)
    {
        eprintf("ERROR: OQS_SIG_sign failed!\n");
        cleanup(msg, msg_len, sig, sig_len, pub, priv, s, rnd);

        return EXIT_FAILURE;
    }

    if (sig_len > 40)
    {
        // only print the parts of the sig if too long
        PRINT_PARTIAL_HEX_STRING("Signature", sig, sig_len, 20);
    }

    /* Verification */
    success = OQS_SIG_verify(s, pub, msg, msg_len, sig, sig_len);
    if (success != 1)
    {
        eprintf("ERROR: OQS_SIG_verify failed!\n");
        cleanup(msg, msg_len, sig, sig_len, pub, priv, s, rnd);

        return EXIT_FAILURE;
    }

    /* Success and clean-up */
    printf("Signature is valid.\n");
    cleanup(msg, msg_len, sig, sig_len, pub, priv, s, rnd);

    return EXIT_SUCCESS;
}

/* Cleaning up memory etc */
void cleanup(uint8_t* msg, size_t msg_len, uint8_t* sig, size_t sig_len,
             uint8_t* pub, uint8_t* priv, OQS_SIG* s, OQS_RAND* rnd)
{
    OQS_MEM_secure_free(msg, msg_len);
    OQS_MEM_secure_free(sig, sig_len);
    OQS_MEM_secure_free(pub, s->pub_key_len);
    OQS_MEM_secure_free(priv, s->priv_key_len);
    OQS_SIG_free(s);
    OQS_RAND_free(rnd);
}
```
To compile the above example in a POSIX-like environment (UNIX/Linux/cygwin etc), type
```bash
gcc -O2 -Wall -Wextra -I$HOME/liboqs/include -L$HOME/liboqs \
    minimal_sig_oqs.c -ominimal_sig_oqs -loqs
````
It assumes that **liboqs** is installed in `$HOME` and that the `gcc` compiler toolchain is available as well.
The output will be the executable `minimal_sig_oqs`.

If you use the `CMake` build system, create a separate folder for your project, 
e.g. `$HOME/minimal_sig_oqs`

    mkdir $HOME/minimal_sig_oqs

inside which copy the `CMakeLists.txt` 

    cp CMakeLists.txt $HOME/minimal_sig_oqs

listed below    

```CMake
cmake_minimum_required(VERSION 3.0)
project(minimal_sig_oqs C)

set(CMAKE_C_STANDARD 11)

include_directories($ENV{HOME}/liboqs/include)

set(SOURCE_FILES src/minimal_sig_oqs.c)

set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -O2 -Wall -Wextra -std=c11")
set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} -L$ENV{HOME}/liboqs")

add_executable(minimal_sig_oqs ${SOURCE_FILES})
target_link_libraries(minimal_sig_oqs oqs)
```
Next create a `src` folder inside the `$HOME/minimal_sig_oqs` folder

    mkdir $HOME/minimal_sig_oqs/src

in which copy the `minimal_sig_oqs.c` example

    cp minimal_sig_oqs.c $HOME/minimal_sig_oqs/src

Finally, to compile, we recommend an out-of source build. Create a 
separate `build` subfolder in `$HOME/minimal_sig_oqs`, 
    
    mkdir $HOME/minimal_sig_oqs/build

then 

    cd $HOME/minimal_sig_oqs/build
    cmake ..
    make

The output will be the executable `$HOME/minimal_sig_oqs/build/minimal_sig_oqs`.