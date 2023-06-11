## Ed Algorithms in .NET similar way

The goal is to implement the algorithms for Ed25519, Ed448, X25519 and X488 in a .NET similar way. The issue is that these algorithms, currently, are not implemented in .NET "standard" libraries. It is understandable as the "standard" .NET approach is to rely on different operation system provided libraries for cryptographic implementations. Such as:
  - CNG for Windows
  - OpenSSL for Linux
  - on Mac OS I am not sure what is used lately...

> As a side note OpenSSL does support Ed algorithms, but this support have not yet been ported to .NET.

There are also other libraries that provide support for Ed algorithms in .NET, such as:
  - BouncyCastle
  - libsodium
 
 But, I have found them to do it in a API wise way different from what is the approach in mainstream .NET. So, I have decided to implement the algorithms in a similar way to what is done in .NET. 

 I must say that the core implementation of the algorithms is not mine. I have used the implementation from **Bouncy Castle**. I have just added some *facade* classes to adjust the API surface to be more *.NET way* similar. I have also added some tests to verify the implementation and to be used as an examples.

 Also, I have extended the the **JWS** and **jAdES** classes from the `CryptoEx` library to support the Ed algorithms. You can read another Wiki page about this - TODO.

 ### Some class diagrams


```mermaid
---
title: Classes for Ed Algorithms in .NET similar way
---
classDiagram
    direction RL
    class AsymmetricAlgorithm { 
        <<Abstract>> AsymmetricAlgorithm
        note for AsymmetricAlgorithm "This is standard .NET class"
    }
    class EDAlgorithm {
        <<Abstract>> EDAlgorithm
        note for EDAlgorithm "This is base class for Ed algorithms"
    }
    class EdDH {
        note for EdDH "This is class for X25519 and X448 key exchange"
    }
    class EdDsa {
        note for EdDsa "This is class for Ed25519 and Ed448 digital signatures"
    }
    AsymmetricAlgorithm <|-- EDAlgorithm
    EDAlgorithm <|-- EdDH
    EDAlgorithm <|-- EdDsa
```
