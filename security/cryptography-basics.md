# 🔑 Cryptography Basics

## What is Cryptography?
Cryptography is the practice of protecting 
information by converting it into a form that 
only the right people can read.

**Real life example:** Like writing a message in 
a secret code that only you and your friend know. 
Anyone else who sees it just sees gibberish.

## Key Terms
- **Plaintext**: The original readable data
- **Ciphertext**: The scrambled, unreadable data
- **Encryption**: Plaintext to Ciphertext
- **Decryption**: Ciphertext back to Plaintext
- **Key**: The secret used to encrypt/decrypt

## Types of Encryption

### Symmetric Encryption
- Same key is used to encrypt AND decrypt
- Fast, good for large amounts of data
- Problem: How to share the key safely?
- Examples: AES, 3DES

**Real life example:** One key locks and unlocks 
the same box. Both people need a copy of the key.

### Asymmetric Encryption
- Two keys: Public key and Private key
- Public key encrypts, Private key decrypts
- Slower, but solves the key sharing problem
- Examples: RSA, ECC

**Real life example:** A mailbox. Anyone can drop 
a letter in (public key), but only the owner 
can open it (private key).

## Symmetric vs Asymmetric

| | Symmetric | Asymmetric |
|--|--|--|
| Keys | 1 shared key | Public + Private pair |
| Speed | Fast | Slower |
| Use case | Encrypting large data | Key exchange, digital signatures |
| Example | AES | RSA |

## Hashing
Hashing converts data into a fixed-length 
string called a **hash**.

- One-way: you cannot reverse a hash
- Same input always gives the same hash
- Tiny change in input = completely different hash
- Examples: SHA-256, MD5 (MD5 is weak, avoid it)

**Real life example:** Like a fingerprint. 
You can identify a person from a fingerprint, 
but you cannot recreate the person from it.

### Where is Hashing used?
- Storing passwords (systems store the hash, 
  not the actual password)
- Checking file integrity (has the file been changed?)

## Encryption vs Hashing

| | Encryption | Hashing |
|--|--|--|
| Reversible? | Yes (with key) | No |
| Purpose | Confidentiality | Integrity |
| Example | AES, RSA | SHA-256 |

## Digital Signature
- Proves WHO sent the data and that it was 
  NOT changed
- Sender signs with their private key
- Receiver verifies with the public key

## Where is Cryptography used?
- HTTPS (SSL/TLS) on websites
- WhatsApp end-to-end encryption
- VPNs
- Password storage

## Why this matters for SOC Analysts
- Encrypted traffic can hide attacks
- Weak algorithms (like MD5) are a vulnerability
- Ransomware uses encryption to lock your files
- File hashes are used to identify known malware
