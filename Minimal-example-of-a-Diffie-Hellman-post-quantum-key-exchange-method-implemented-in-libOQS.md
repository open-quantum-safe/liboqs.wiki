Below is a minimal example of a Diffie-Hellman post-quantum key exchange method implemented in **liboqs**. 
```C
/*
 * minimal_oqs.c
 *
 * Minimal example of a Diffie-Hellman post-quantum key exchange method
 * implemented in liboqs.
 *
*/
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#include <oqs/kex.h>
#include <../src/common/common.h>

/* Helper macro for displaying hexadecimal strings */
#define PRINT_HEX_STRING(label, str, len)                        \
    {                                                            \
        printf("%-20s (%4zu bytes):  ", (label), (size_t)(len)); \
        for (size_t i = 0; i < (len); i++) {                     \
            printf("%02X", ((unsigned char *) (str))[i]);        \
        }                                                        \
        printf("\n");                                            \
    }

/* Cleaning up memory etc */
void cleanup(uint8_t* alice_msg, size_t alice_msg_len,
             uint8_t* alice_key, size_t alice_key_len,
             uint8_t* bob_msg, size_t bob_msg_len,
             uint8_t* bob_key, size_t bob_key_len,
             OQS_KEX* kex, void* alice_priv);

int main(void)
{
    /* Key exchange parameters */
    void* alice_priv = NULL;    // Alice's private key
    uint8_t* alice_msg = NULL;  // Alice's message
    size_t alice_msg_len = 0;   // Alice's message length
    uint8_t* alice_key = NULL;  // Alice's final key
    size_t alice_key_len = 0;   // Alice's final key length

    uint8_t* bob_msg = NULL;    // Bob's message
    size_t bob_msg_len = 0;     // Bob's message length
    uint8_t* bob_key = NULL;    // Bob's final key
    size_t bob_key_len = 0;     // Bob's final key length

    /* Setup the key exchange protocol */
    enum OQS_KEX_alg_name alg_name = OQS_KEX_alg_lwe_frodo;     // Alg. name
    const uint8_t* seed = (unsigned char*) "01234567890123456"; // Rand. seed
    const size_t seed_len = 16;                                 // Seed length
    const char* named_parameters = "recommended";               // Named params.
    OQS_RAND* rnd = NULL;                               // Source of randomness
    OQS_KEX* kex = NULL;                                // OQS_KEX structure

    /* Setup the source of randomness */
    rnd = OQS_RAND_new(OQS_RAND_alg_default);
    if (rnd == NULL)
    {
        fprintf(stderr, "ERROR setting up the randomness source!\n");
        cleanup(alice_msg, alice_msg_len,
                alice_key, alice_key_len,
                bob_msg, bob_msg_len,
                bob_key, bob_key_len,
                kex, alice_priv);

        return EXIT_FAILURE;
    }

    /* Populate the QQS_KEX structure, here's where libOQS sets up
     * the specific details of the selected KEX implementation */
    kex = OQS_KEX_new(rnd, alg_name, seed, seed_len,
                      named_parameters);
    if (kex == NULL)
    {
        fprintf(stderr, "new_method failed\n");
        cleanup(alice_msg, alice_msg_len,
                alice_key, alice_key_len,
                bob_msg, bob_msg_len,
                bob_key, bob_key_len,
                kex, alice_priv);

        return EXIT_FAILURE;
    }

    /* Proceed with the Diffie-Hellman key exchange mechanism */
    printf("===============================================================\n");
    printf("Diffie-Hellman post-quantum key exchange: %s\n", kex->method_name);
    printf("===============================================================\n");

    /* Alice's initial message */
    int success = OQS_KEX_alice_0(kex, &alice_priv, &alice_msg, &alice_msg_len);
    if (success != 1)
    {
        fprintf(stderr, "OQS_KEX_alice_0 failed\n");
        cleanup(alice_msg, alice_msg_len,
                alice_key, alice_key_len,
                bob_msg, bob_msg_len,
                bob_key, bob_key_len,
                kex, alice_priv);

        return EXIT_FAILURE;
    }

    PRINT_HEX_STRING("Alice message", alice_msg, alice_msg_len)

    /* Bob's response */
    success = OQS_KEX_bob(kex, alice_msg, alice_msg_len, &bob_msg,
                          &bob_msg_len,
                          &bob_key, &bob_key_len);
    if (success != 1)
    {
        fprintf(stderr, "OQS_KEX_bob failed\n");
        cleanup(alice_msg, alice_msg_len,
                alice_key, alice_key_len,
                bob_msg, bob_msg_len,
                bob_key, bob_key_len,
                kex, alice_priv);

        return EXIT_FAILURE;
    }

    PRINT_HEX_STRING("Bob message", bob_msg, bob_msg_len)
    PRINT_HEX_STRING("Bob session key", bob_key, bob_key_len)

    /* Alice processes Bob's response */
    success = OQS_KEX_alice_1(kex, alice_priv, bob_msg, bob_msg_len,
                              &alice_key,
                              &alice_key_len);
    if (success != 1)
    {
        fprintf(stderr, "OQS_KEX_alice_1 failed\n");
        cleanup(alice_msg, alice_msg_len,
                alice_key, alice_key_len,
                bob_msg, bob_msg_len,
                bob_key, bob_key_len,
                kex, alice_priv);

        return EXIT_FAILURE;
    }

    PRINT_HEX_STRING("Alice session key", alice_key, alice_key_len)

    /* Compare key lengths */
    if (alice_key_len != bob_key_len)
    {
        fprintf(stderr, "ERROR: Alice's session key and Bob's session keys "
                        "have different lengths (%zu vs %zu)\n",
                alice_key_len, bob_key_len);
        cleanup(alice_msg, alice_msg_len,
                alice_key, alice_key_len,
                bob_msg, bob_msg_len,
                bob_key, bob_key_len,
                kex, alice_priv);

        return EXIT_FAILURE;
    }

    /* Compare key values */
    success = memcmp(alice_key, bob_key, alice_key_len);
    if (success != 0)
    {
        fprintf(stderr, "ERROR: Alice's session key and Bob's session "
                "key are not equal\n");
        PRINT_HEX_STRING("Alice session key", alice_key, alice_key_len)
        PRINT_HEX_STRING("Bob session key", bob_key, bob_key_len)
        cleanup(alice_msg, alice_msg_len,
                alice_key, alice_key_len,
                bob_msg, bob_msg_len,
                bob_key, bob_key_len,
                kex, alice_priv);

        return EXIT_FAILURE;
    }

    /* Success and clean-up */
    printf("Alice and Bob's session keys match.\n\n\n");
    cleanup(alice_msg, alice_msg_len,
            alice_key, alice_key_len,
            bob_msg, bob_msg_len,
            bob_key, bob_key_len,
            kex, alice_priv);

    return EXIT_SUCCESS;
}

void cleanup(uint8_t* alice_msg, size_t alice_msg_len,
             uint8_t* alice_key, size_t alice_key_len,
             uint8_t* bob_msg, size_t bob_msg_len,
             uint8_t* bob_key, size_t bob_key_len,
             OQS_KEX* kex, void* alice_priv)
{
    /* Secure cleaning */
    OQS_MEM_secure_free(alice_msg, alice_msg_len);
    OQS_MEM_secure_free(alice_key, alice_key_len);
    OQS_MEM_secure_free(bob_msg, bob_msg_len);
    OQS_MEM_secure_free(bob_key, bob_key_len);

    OQS_KEX_alice_priv_free(kex, alice_priv);
    OQS_KEX_free(kex);
}
```
To compile the above example in a POSIX-like environment (UNIX/Linux/cygwin etc), type
```bash
gcc -O2 -Wall -Wextra -I$HOME/liboqs/include -I$HOME/liboqs/include \
    -L$HOME/liboqs/ minimal_oqs.c -ominimal_oqs -loqs
````
It assumes that **liboqs** is installed in `$HOME` and that the `gcc` compiler toolchain is available as well.

If you use the `CMake` build system, use the following `CMakeLists.txt`
```CMake
cmake_minimum_required(VERSION 3.0)
project(test_oqs C)

set(CMAKE_C_STANDARD 11)

include_directories($ENV{HOME}/liboqs/include)

set(SOURCE_FILES src/minimal_oqs.c)

set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -O2 -Wall -Wextra -std=c11")
set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} -L$ENV{HOME}/liboqs")

add_executable(test_oqs ${SOURCE_FILES})
target_link_libraries(test_oqs oqs)
```

To compile, create a separate folder for your project, say `./test_oqs`,
inside which you put the `minimal_oqs.c` and the `CMakeLists.txt` listed above. Create
a `build` subfolder in `./test_oqs`, and type inside `./test_oqs/build`

    cmake ..
    make

The output will be the executable `./test_oqs/build/minimal_oqs`, which you can then run.