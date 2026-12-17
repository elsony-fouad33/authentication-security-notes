# 02 — Public Key Infrastructure (PKI) and Digital Certificates

## 1. Why PKI is needed

Public-key cryptography uses a key pair:
- **Public key:** can be shared.
- **Private key:** must remain secret and under its owner's control.

A problem appears when Bob receives a public key claiming to belong to Alice:

> How can Bob know that this public key really belongs to Alice?

PKI addresses this trust problem using digital certificates and trusted Certificate Authorities.

## 2. Main PKI entities

| Entity | Responsibility |
|---|---|
| Certificate Authority (CA) | Issues, signs, manages, renews, and revokes certificates. |
| Registration Authority (RA) | Checks an applicant's identity before certificate issuance, according to the CA's process. |
| Repository | Makes certificates and revocation information available. |
| Certificate holder / subject | The person, server, or organization identified by a certificate. |
| Relying party | The party that validates and relies on a certificate. |

The CA is a trusted third party. The CA's signature allows relying parties to verify that the certificate was issued under that CA's authority.

## 3. X.509 certificate

An X.509 certificate binds a subject's identity to a public key.

Common certificate fields include:

| Field | Purpose |
|---|---|
| Version | X.509 certificate version. |
| Serial Number | Unique identifier assigned by the issuing CA. |
| Signature Algorithm | Algorithm used by the CA to sign the certificate. |
| Issuer | CA that issued the certificate. |
| Validity | Not Before and Not After dates. |
| Subject | Identity represented by the certificate. |
| Subject Public Key Info | Subject's public key and its algorithm information. |
| Extensions | Additional constraints and information, such as key usage and subject alternative names. |
| CA Signature | CA's digital signature over the certificate data. |

## 4. Certificate issuance flow

```mermaid
sequenceDiagram
    participant A as Alice / Applicant
    participant R as Registration Authority
    participant C as Certificate Authority
    A->>C: Submit Certificate Signing Request (CSR)
    C->>R: Request identity validation
    R->>A: Verify applicant identity
    R-->>C: Validation result
    C->>C: Create and sign certificate
    C-->>A: Issue signed certificate
```

A CSR normally contains the applicant's identity information and public key. It is commonly signed by the applicant to demonstrate possession of the corresponding private key.

**Important:** the applicant's private key should not be sent to the CA.

## 5. How certificate validation works

Suppose Alice sends Bob a certificate. Bob uses the CA's trusted public key to verify the CA's signature on that certificate.

```mermaid
flowchart TD
    A[Bob receives Alice's certificate] --> B[Build and validate certificate chain]
    B --> C[Verify CA signature using CA public key]
    C --> D[Check certificate validity dates]
    D --> E[Check revocation status]
    E --> F{All required checks pass?}
    F -->|Yes| G[Accept certificate for the intended use]
    F -->|No| H[Reject or treat certificate as untrusted]
```

A valid CA signature alone is not enough. The relying party must also consider validity dates, revocation status, certificate chain, intended usage, and applicable policy.

## 6. Certificate lifecycle

1. Key pair generation
2. Certificate request
3. Identity validation
4. Certificate issuance
5. Certificate use and validation
6. Renewal or re-issuance
7. Expiration or revocation

### Expired vs. revoked

- **Expired:** the certificate has reached the end of its validity period.
- **Revoked:** the certificate was cancelled before its normal expiration date, for example after a suspected private-key compromise.

## 7. CRL — Certificate Revocation List

A CRL is a list published by a CA that identifies certificates revoked by that CA, commonly using certificate serial numbers.

A relying party can consult revocation information to determine whether a certificate should still be trusted.

## 8. PKI-based message authentication

High-level communication example:

```mermaid
sequenceDiagram
    participant A as Alice
    participant B as Bob
    A->>B: Message + Alice's certificate + Alice's signature
    B->>B: Validate certificate and CA signature
    B->>B: Extract Alice's certified public key
    B->>B: Verify Alice's message signature
    B-->>A: Accept only if required checks succeed
```

Conceptually:
1. Alice creates a digital signature using her private key.
2. Alice sends the message, signature, and certificate to Bob.
3. Bob validates the certificate, including its chain, dates, and revocation status.
4. Bob uses Alice's certified public key to verify the message signature.

## 9. What PKI can support

When used in appropriate protocols, public-key cryptography can support:
- Authentication
- Message integrity
- Digital signatures and non-repudiation

Confidentiality can also be supported through suitable encryption or key-establishment protocols. These services depend on the protocol design and correct implementation; merely having a certificate does not automatically provide all of them.

## Key takeaways

- A certificate binds an identity to a public key.
- The CA signs the certificate; the CA's public key is used to verify that signature.
- The subject's private key remains secret.
- The RA performs identity checks as part of the issuance process.
- Expiration and revocation are different.
- A CRL provides revocation information.
