```C
/* Minimal example of a Diffie-Hellman post-quantum key exchange method
 * implemented in libOQS */

#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#include <oqs/kex.h>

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
void cleanup(uint8_t* alice_msg, uint8_t* alice_key,
             uint8_t* bob_msg, uint8_t* bob_key,
             OQS_KEX* kex, void* alice_priv);

int main(void)
{
    /* Key exchange parameters */
    void* alice_priv = NULL;    // Alice's private key
    uint8_t* alice_msg = NULL;  // Alice's message
    size_t alice_msg_len = 0;   // Alice's message length
    uint8_t* alice_key = NULL;  // Alice's final key
    size_t alice_key_len;       // Alice's final key length

    uint8_t* bob_msg = NULL;    // Bob's message
    size_t bob_msg_len = 0;     // Bob's message length
    uint8_t* bob_key = NULL;    // Bob's final key
    size_t bob_key_len;         // Bob's final key length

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
        cleanup(alice_msg, alice_key, bob_msg, bob_key, kex, alice_priv);

        return EXIT_FAILURE;
    }

    /* Populate the QQS_KEX structure, here's where libOQS sets up
     * the specific details of the selected KEX implementation */
    kex = OQS_KEX_new(rnd, alg_name, seed, seed_len,
                      named_parameters);
    if (kex == NULL)
    {
        fprintf(stderr, "new_method failed\n");
        cleanup(alice_msg, alice_key, bob_msg, bob_key, kex, alice_priv);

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
        cleanup(alice_msg, alice_key, bob_msg, bob_key, kex, alice_priv);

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
        cleanup(alice_msg, alice_key, bob_msg, bob_key, kex, alice_priv);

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
        cleanup(alice_msg, alice_key, bob_msg, bob_key, kex, alice_priv);

        return EXIT_FAILURE;
    }

    PRINT_HEX_STRING("Alice session key", alice_key, alice_key_len)

    /* Compare key lengths */
    if (alice_key_len != bob_key_len)
    {
        fprintf(stderr, "ERROR: Alice's session key and Bob's session keys "
                        "have different lengths (%zu vs %zu)\n",
                alice_key_len, bob_key_len);
        cleanup(alice_msg, alice_key, bob_msg, bob_key, kex, alice_priv);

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
        cleanup(alice_msg, alice_key, bob_msg, bob_key, kex, alice_priv);

        return EXIT_FAILURE;
    }

    /* Success */
    printf("Alice and Bob's session keys match.\n\n\n");
    cleanup(alice_msg, alice_key, bob_msg, bob_key, kex, alice_priv);

    return EXIT_SUCCESS;
}

void cleanup(uint8_t* alice_msg, uint8_t* alice_key,
             uint8_t* bob_msg, uint8_t* bob_key,
             OQS_KEX* kex, void* alice_priv)
{
    free(alice_msg);
    free(alice_key);
    free(bob_msg);
    free(bob_key);
    OQS_KEX_alice_priv_free(kex, alice_priv);
    OQS_KEX_free(kex);
}
```