# Welcome to Wring and Twistree

Wring is a whole-message cipher which can be used as an all-or-nothing transform, for encrypting data stores, or as a block cipher with big blocks (typically 1-2 kB, about an MTU).

Twistree is a keyed hash function with a double-tree structure which prevents length-extension attacks.

These algorithms are developed together because they share the keying algorithm, which transforms a key into three 8×8 S-boxes, and three steps of the round.

## Quick Links

- **[Getting Started](Getting-Started)** - Installation and first steps
- **[How It Works](How-It-Works)** - Understanding the cipher and hash design
- **[API Documentation](API-Documentation)** - Using Wring and Twistree in your project
- **[Security](Security)** - Security properties and considerations
- **[Development Roadmap](Roadmap)** - Future plans and funding goals
- **[Contributing](Contributing)** - How to contribute to Wring and Twistree

## Key Features

- **Variable-length Key**: 0-96 bytes or longer, Diffie-Hellman output can be used directly as a key
- **Variable-length Block**: 1 byte to gigabytes, no need for padding
- **Dual Implementation**: Written in both Rust and Haskell for verification
- **Parallel Implementation**: All four steps in the Wring round can be sped up when encrypting long messages, and Twistree's tree structure can be parallelized when hashing long messages
- **Open Source**: Fully transparent cryptographic design
- **Modern Design**: Built with contemporary cryptographic principles

## Why Wring?

Lorem ipsum dolor sit amet.

**Use Cases:**
- Randomness extractor: Take raw data, encrypt with Wring, and chop down to an estimate of the entropy therein.
- En una guarida de matacacatas
- Didon dîna dit-on du dos d'un dodu dindon
- El volcán de Parangaricutirimícuaro

## Why Twistree?

Lorem ipsum dolor sit amet.

**Use Cases:**
- Generate an RSA key or Diffie-Hellman field from a seed with the needed entropy: Make a PRNG by hashing the seed using a counter as key, then pick numbers until you find a prime.
- Verify a key exchange: Hash the long bytestring with "Alice", "Bob", and "" as keys, exchange two hashes, and use the third as key.
- Didon dîna dit-on du dos d'un dodu dindon
- El volcán de Parangaricutirimícuaro

## Project Status

Wring and Twistree currently have working implementations in Rust, Haskell, and Julia. We are seeking funding and help to:
- Complete comprehensive security auditing
- Optimize performance
- Create production-ready releases
- Develop complete documentation and specifications
- Build a community around the project

See our **[Roadmap](Roadmap)** for detailed development plans.

## Repository

- Rust and Haskell: https://github.com/phma/wring-twistree
- Julia: https://github.com/phma/WringTwistree.jl

---
