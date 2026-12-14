# Encryption Basics

## Symmetric Encryption

Uses the same key for both encryption and decryption, which requires the parties to agree on the secret key before they can communicate securely.

Assuming the algorithm and key are secure, symmetric encryption promises the following:

Confidentiality
: Anyone intercepting the message can't read it without the key

Integrity
: Modern secure algorithms have some properties of a hashing algorithm.
If the recipient cannot decrypt the message, or decrypts it into gibberish then it is really obvious that the message was tampered with.

Authenticity
: If the message can be decrypted then it is inherently proven to be authentic because only the sender and recipient know the key.

### Data Encryption Standard (DES)

DES is a symmetric encryption algorithm from the 70s, it was broken in the 90s and isn't considered to be secure these days.
It uses a keyspace of 56 bits.

### Advanced Encryption Standard (AES)

AES is a symmetric encryption algorithm from the early 2000s, and is still in use today.

It uses a key size of either 128, 192, or 256 bits.

### Other Acceptable Symmetric cEncryption Algorithms

* AES
* AES192
* AES256
* International Data Encryption Algorithm (IDEA)
* CAST5 (AKA CAST-128)
* BLOWFISH
* TWOFISH
* CAMELLIA128
* CAMELLIA192
* CAMELLIA256

### Issues

Assymetric encryption doesn't scale, each user requires a new key for each other user that they want to communicate with.

For 100 users, you would need 4,950 keys.

\\( 99 + 98 + 97 + … + 1 = 4950 \\)

## Assymetric Encryption

