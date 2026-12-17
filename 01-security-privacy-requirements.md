# 01 — Security and Privacy Requirements for Authentication

Authentication in a network is not only about proving an identity. A secure authentication design must also protect communication, preserve privacy, and resist common attacks.

## 1. Privacy Preservation

Privacy preservation means protecting sensitive user information from unauthorized access, disclosure, tracking, or profiling.

Examples of sensitive information include:
- Real identity
- Location
- Communication activity
- Travel patterns

**Security goal:** only authorized parties should access sensitive information, and the system should avoid exposing more information than necessary.

## 2. Unlinkability

Unlinkability means an observer should not be able to determine that two different messages or communication sessions came from the same user or device.

A common approach is to use changing or dynamic pseudonyms instead of repeatedly transmitting one permanent identifier.

```text
Session 1  ──> Pseudonym-A ──> Message 1
Session 2  ──> Pseudonym-B ──> Message 2

Observer should not easily link both pseudonyms to the same user.
```

Unlinkability helps reduce tracking and profiling.

## 3. Message Authentication

Message authentication allows the receiver to verify that a received message came from an authenticated sender and was not injected by an unauthorized party.

It helps defend against message forgery and impersonation.

## 4. Message Integrity

Integrity ensures that a message has not been modified without detection while being transmitted or stored.

Common mechanisms:
- Message Authentication Code (MAC)
- Digital signatures
- Cryptographic hash functions as components of integrity mechanisms

A hash by itself does not authenticate the sender. A MAC or digital signature adds an authentication property.

## 5. Non-Repudiation

Non-repudiation provides evidence that can help prevent a sender from plausibly denying an action, such as signing a message.

**Digital signatures** can provide non-repudiation when keys are properly controlled and the surrounding system supports reliable identity binding and evidence.

A basic MAC does not provide non-repudiation between parties who share the same secret key: either party with that key can generate a valid MAC.

## 6. Traceability

Traceability is the ability of an authorized entity to identify or trace a participant when a legitimate need arises.

A privacy-preserving design may hide a user's real identity from ordinary verifiers while allowing a designated authority to reveal it under defined conditions.

Traceability must be carefully controlled to avoid turning the system into unrestricted surveillance.

## 7. Resistance to Attacks

An authentication scheme should consider threats such as:

| Attack | Meaning |
|---|---|
| Impersonation | An attacker pretends to be a legitimate user or device. |
| Message modification | An attacker changes data in transit. |
| Replay | An attacker captures a valid message and sends it again. |
| Denial of Service (DoS) | An attacker attempts to make a service unavailable. |

Authentication alone does not automatically prevent every DoS attack. Systems need additional availability protections.

## Putting the requirements together

```mermaid
flowchart TD
    A[Secure Authentication] --> B[Identity Assurance]
    A --> C[Message Protection]
    A --> D[Privacy]
    A --> E[Accountability]
    B --> F[Message Authentication]
    C --> G[Integrity]
    C --> H[Non-Repudiation]
    D --> I[Privacy Preservation]
    D --> J[Unlinkability]
    E --> K[Controlled Traceability]
    A --> L[Attack Resistance]
```

## Quick revision

- **Authentication:** Who sent this?
- **Integrity:** Was the message changed?
- **Privacy:** Is sensitive information protected?
- **Unlinkability:** Can separate sessions be linked to one user?
- **Non-repudiation:** Is there verifiable evidence of the sender's action?
- **Traceability:** Can an authorized authority identify a participant when justified?
