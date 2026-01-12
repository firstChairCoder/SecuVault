# SecuVault

# ADR-0001: Mobile Vault Architecture for Elder-Focused Password Manager

_Status:_ Proposed  
_Date:_ 2026-01-11  
_Deciders:_ Engineering (App Owner)  
_Context:_ Consumer-facing mobile app for securely storing sensitive secrets (passwords, ATM PINs, secure notes) for elder relatives.

---

## 1. Context & Problem Statement

We are building a **consumer-facing password manager** tailored for **elder users** with the following characteristics:

- Low tolerance for friction and complexity
- High likelihood of forgetting credentials
- Elevated risk from device loss or misuse
- Strong need for data recovery without exposing plaintext secrets

The app must:

- Store highly sensitive secrets securely
- Be usable offline
- Integrate with OS autofill where possible
- Avoid exposing secrets to JavaScript runtime memory
- Minimize irreversible failure modes

The app will be built primarily using **React Native**, with **native modules** where security or OS integration requires it.

---

## 2. Decision Summary

We will adopt a **local-first, hybrid architecture** with the following core decisions:

1. Secrets are encrypted and stored locally by default
2. All cryptography, key management, secure storage, and autofill live in native code
3. React Native serves as UI and orchestration only
4. A Native Vault Module is designed as a mini SDK with a strict API
5. Biometrics + short PIN gate access to a generated vault key
6. Cloud sync (if introduced) stores only end-to-end encrypted blobs

---

## 3. High-Level Architecture
```
React Native (UI & State)
│
Typed JS ↔ Native Bridge
│
Native Vault SDK
├─ Key Management
├─ Crypto Engine
├─ Secure Storage
├─ Vault Database
└─ Autofill Integration
│
Platform Security Hardware
(Secure Enclave / Android Keystore)
```

_Trust Boundary:_

- React Native is **not** trusted with secrets
- Native Vault SDK is the only trusted component for secret handling

---

## 4. Native Vault SDK (Core Abstraction)

The Native Vault Module is intentionally designed as a **mini SDK**, not a collection of helpers.

### Responsibilities

- Vault lifecycle (init, lock, unlock)
- Key generation and protection
- Encryption / decryption
- Secure local persistence
- OS autofill integration
- Enforcing invariants (e.g. “no access while locked”)

### Invariants

- React Native never accesses encryption keys
- React Native never persists decrypted secrets
- Secrets exist in memory only transiently
- Vault auto-locks on app background or screen lock

This design reduces misuse risk, simplifies audits, and allows native implementation changes without impacting JS consumers.

---

## 5. Authentication & Key Management

- A **Vault Key (VK)** is generated on first setup
- VK is stored encrypted in:
  - Android Keystore
  - iOS Secure Enclave
- User authentication:
  - Primary: Biometrics
  - Fallback: Short numeric PIN
- PIN/biometrics unlock the vault key; they are **not** the encryption key

The user never types or manages cryptographic secrets directly.

---

## 6. Storage Model

- Secrets are stored in an encrypted local database (e.g. SQLCipher / encrypted SQLite)
- Metadata may be stored in plaintext where required for UI (e.g. entry titles)
- Vault storage is owned and managed entirely by the Native Vault SDK

---

## 7. Autofill Integration

- Android: Implement Autofill Service via native module
- iOS: Credential Provider Extension with shared vault logic
- Autofill runs independently of the React Native runtime

This significantly improves usability while maintaining security guarantees.

---

## 8. Cloud Sync (Optional / Future)

If enabled:

- Sync stores **encrypted vault blobs only**
- Backend has no decryption capability
- Conflict resolution starts as simple (e.g. last-write-wins)
- Cloud is optional and opt-in

The backend is intentionally “dumb storage.”

---

## 9. Threat Model (Explicitly Considered)

### In scope

- Device theft
- Curious family member
- JS memory inspection
- Cloud data breach
- Accidental developer misuse

### Out of scope

- Nation-state attackers
- Fully compromised/rooted devices
- User willingly sharing PIN

---

## 10. Alternatives Considered

### Fully local, no recovery

Rejected due to irreversible data loss on device loss.

### Fully cloud-based password manager

Rejected due to increased complexity and trust burden.

### All-JS implementation

Rejected due to inability to protect secrets adequately.

---

## 11. Consequences

### Positive

- Strong security guarantees
- Clear trust boundaries
- Reduced risk of accidental leaks
- Easier long-term evolution

### Negative

- Increased native development effort
- Slower initial implementation
- Higher upfront design cost

These trade-offs are acceptable given the sensitivity of the domain.

---

## 12. Follow-up Decisions (Out of Scope for This ADR)

- Recovery helper design
- Sync conflict resolution strategy
- UX wording for elder users
- Backup and device migration flows

---

_Decision Outcome:_  
Proceed with a React Native app backed by a native Vault SDK enforcing all security-critical behavior.
