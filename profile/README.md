# VerifLabs

**Randomness you can verify. Fairness you can audit.**

VerifLabs is building a suite of tools for applications that rely on randomness and want their users to be able to independently verify the results.

Our goal is to replace blind trust in a game's random number generator with mathematical evidence. We want players, developers and independent auditors to be able to check not only what result was generated, but also how it was generated and how it was used.

We believe that a fair experience should not depend solely on trusting the platform that provides it.

## What we are building

Our approach combines publicly verifiable randomness, cryptographic commitments and independent auditing:

- **Public randomness** — we use [drand](https://drand.love/), a distributed randomness beacon operated by the League of Entropy, as an external source of publicly verifiable randomness.
- **Cryptographic commitments** — requests and keys are committed to before a selected future randomness beacon is published.
- **Verifiable outcomes** — cryptographic proofs allow anyone with the relevant evidence to independently reproduce and validate the claimed results, using unbiased mappings to the requested range.
- **Independent auditing** — applications can export their history and proofs, allowing an independent verifier to check both the randomness and, where supported, the rules governing how it was used.

Randomness is only one part of fairness. The way an application consumes and applies that randomness is equally important.

## The VerifLabs ecosystem

| Project | Purpose |
| --- | --- |
| [**VerifRand**](https://github.com/verif-labs/VerifRand) | A service for generating cryptographically verifiable random numbers from public randomness beacons. |
| [**VerifDices**](https://github.com/verif-labs/VerifDices) | A dice-rolling service supporting any number of independent dice with numeric, symbolic, color or other custom faces. |
| [**VerifCrypto**](https://github.com/verif-labs/VerifCrypto) | Our public cryptographic library, providing shared protocols, proof verification and verifiable randomness primitives. |
| [**VerifAudit**](https://github.com/verif-labs/VerifAudit) | Our public auditing toolkit for independently validating random outcomes, cryptographic proofs and supported application histories. |
| [**Parchis**](https://github.com/verif-labs/Parchis) | An online implementation of the classic Spanish Parchís board game, demonstrating how the entire suite works in a real gaming experience. |

The combination of these projects separates the application, the generation of randomness and the independent verification of its results.

```mermaid
flowchart LR
    P[Parchis / Applications] --> D[VerifDices]
    D --> R[VerifRand]
    R --> B[drand]
    P -->|Audit export| A[VerifAudit]
    A --> C[VerifCrypto]
    R --> C
    D --> C
    P --> C
```

## What we are working towards

- Making independently verifiable randomness accessible to any application, not just games.
- Designing reusable, interoperable services and verification tools.
- Making verification understandable to people without a background in cryptography.
- Maintaining a fast and fluid user experience without hiding how outcomes are generated.
- Keeping the protocols and independent verification tools publicly inspectable so that claims can be checked without relying on our own servers.

## Transparency and limitations

VerifLabs is currently under active development. Our implementations are prototypes and have not yet undergone an independent security audit.

A valid proof establishes that a result is consistent with the committed inputs and randomness beacon. Stronger claims about fairness require independently observed pre-beacon commitments, a complete record of actions and application-specific checks against selective use of outcomes. In session-based designs, the holder of a private session key may be able to predict subsequent results once its beacon is public.

We make these assumptions explicit because verification is meaningful only when its guarantees and limitations are understood.

Our verification library and auditing toolkit are already public. Some application and service repositories are currently private during development.

## Join the journey

We welcome feedback, technical discussions, security reviews and contributions to our public projects.

**Don't just trust the result. Verify it.**
