# 03 — SSL Session Keys and Smart Cards

## 1. Why use a session key?

Public-key cryptography is useful for authentication and key establishment, while symmetric cryptography is generally efficient for protecting bulk data.

A secure communication protocol can therefore use public-key techniques to establish shared key material, then use symmetric encryption and authentication for application data.

## 2. Traditional RSA-based SSL handshake concept

The lecture's simplified legacy RSA-based flow is:

```mermaid
sequenceDiagram
    participant C as Client / Browser
    participant S as Server
    C->>S: ClientHello
    S-->>C: ServerHello + Server Certificate
    C->>C: Validate server certificate
    C->>C: Generate pre-master secret / session-key material
    C->>S: Key material encrypted with server public key
    S->>S: Decrypt using server private key
    Note over C,S: Both derive matching symmetric session keys
    C->>S: Protected application data
    S-->>C: Protected application data
```

The simplified teaching point:
1. The client receives the server's certificate.
2. The client validates the certificate.
3. In the traditional RSA key-transport model, the client encrypts key material using the server's public key.
4. The server decrypts it using its private key.
5. Both sides use symmetric session keys to protect subsequent data.

**Modern security note:** SSL 2.0 is obsolete and insecure. The diagram is a historical teaching model, not a modern deployment recommendation. Modern TLS uses updated handshakes and key-establishment mechanisms, commonly based on ephemeral Diffie–Hellman, and should be configured according to current standards.

## 3. Smart Cards

A smart card is a physical device containing an embedded chip with processing and storage capabilities.

It can be used to hold credentials and perform cryptographic operations.

### Main components

- **Microprocessor:** executes operations.
- **Memory:** stores data such as certificates and key material.
- **Card interface:** allows communication with a reader or compatible device.

### Smart-card authentication flow

```mermaid
flowchart LR
    A[User inserts smart card] --> B[System requests authentication]
    B --> C[Card performs cryptographic operation]
    C --> D[System verifies the result]
    D --> E[Access decision]
```

### Benefits

- Can store cryptographic keys and certificates.
- Can perform cryptographic operations internally.
- Can reduce the need to expose private keys to the host computer.
- Provides portable authentication credentials.
- Can support stronger authentication when combined with a PIN or another factor.

A smart card does not automatically make a system secure. The card, reader, PIN handling, enrollment, and verification process must all be protected.

## Quick comparison

| Technique | Main purpose |
|---|---|
| Public-key cryptography | Authentication, signatures, and key establishment in suitable protocols |
| Symmetric cryptography | Efficient protection of session data |
| Smart card | Secure credential storage and on-card cryptographic operations |
