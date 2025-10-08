# 📜 ProofLock

**Tamper-Proof Document Attestation Anchored by Bitcoin**

**ProofLock** is a Stacks-based smart contract that provides a verifiable, zero-knowledge-friendly registry for digital document attestations. It enables individuals and organizations to record and verify the existence and integrity of digital content using Bitcoin’s proof-of-work security guarantees — without exposing confidential data.

---

## 🔒 Key Features

* **Immutable Proof Anchoring** — Leverages Bitcoin’s finality via Stacks blocks to timestamp and secure document hashes.
* **Privacy-Preserving Commitments** — Content hashes are stored without revealing the underlying data.
* **Verification Tracking** — Supports auditability through verification counters.
* **User-Level Analytics** — Tracks individual attestation activity per principal.
* **Secure Protocol Controls** — Permissioned updates to core parameters like protocol version.

---

## 🧠 System Overview

ProofLock allows a user (issuer) to register a SHA-256 hash of a digital document along with a target recipient (subject). This "attestation" is stored on-chain with a unique ID, issuer/subject info, timestamp, and hash. The hash can be later re-submitted to verify whether the document existed and was unchanged since the time of attestation.

All attestations are cryptographically linked to Bitcoin through the Stacks chain’s consensus mechanism.

---

## ⚙️ Contract Architecture

The ProofLock contract is structured with modularity and integrity in mind. Here's a breakdown of its key components:

### 📁 State Variables

| Variable              | Type   | Description                               |
| --------------------- | ------ | ----------------------------------------- |
| `attestation-counter` | `uint` | Global unique ID counter for attestations |
| `protocol-version`    | `uint` | Current protocol version                  |

---

### 🗃️ Storage Maps

#### `attestations`

Stores all attestations created on-chain.

```clojure
{ attestation-id: uint } => {
  issuer: principal,
  subject: principal,
  content-hash: (buff 32),
  created-at: uint,
  block-height: uint,
  is-verified: bool
}
```

#### `user-stats`

Tracks the number of attestations created per user.

```clojure
{ user: principal } => {
  total-attestations: uint
}
```

#### `hash-index`

Provides quick lookup of attestations by hash.

```clojure
{ content-hash: (buff 32) } => {
  attestation-id: uint,
  verification-count: uint
}
```

---

## 🔁 Data Flow: Attestation Lifecycle

### 1. **Create Attestation**

Function: `create-attestation`

* Issuer submits:

  * `subject`: recipient principal
  * `content-hash`: SHA-256 hash of document (32 bytes)
* Validations:

  * No self-referencing attestations
  * Hash must be 32 bytes
  * Subject cannot be burn address
* State Updates:

  * Stores attestation in `attestations`
  * Indexes by hash in `hash-index`
  * Updates `user-stats` and increments `attestation-counter`

---

### 2. **Verify Attestation**

Function: `verify-attestation`

* Anyone submits an `attestation-id` and `provided-hash`
* If hash matches the stored one:

  * Sets `is-verified: true` on the attestation
  * Increments `verification-count` in `hash-index`

---

## 🛡️ Admin Controls

### `update-protocol-version`

* Callable only by `CONTRACT_OWNER` (set to `tx-sender` at deployment)
* New version must be strictly greater than current

---

## 🔍 Read-Only Interfaces

| Function                 | Purpose                                      |
| ------------------------ | -------------------------------------------- |
| `get-attestation`        | Fetch full attestation record by ID          |
| `get-user-stats`         | Returns total attestations created by user   |
| `get-total-attestations` | Global attestation count                     |
| `get-protocol-version`   | Current protocol version                     |
| `hash-exists`            | Check if a document hash has been registered |
| `get-verification-count` | How many times a hash was verified           |

---

## 📦 Contract Constants

| Constant         | Value                           | Description                             |
| ---------------- | ------------------------------- | --------------------------------------- |
| `CONTRACT_OWNER` | `tx-sender` (at deploy time)    | Admin rights restricted to deployer     |
| `BURN_ADDRESS`   | `SP000000000000000000002Q6VF78` | Used for validity checks (no self-refs) |

---

## 🚫 Error Codes

| Code                         | Meaning                                |
| ---------------------------- | -------------------------------------- |
| `ERR_UNAUTHORIZED`           | Caller lacks permission                |
| `ERR_INVALID_ATTESTATION_ID` | Invalid attestation ID format          |
| `ERR_ATTESTATION_NOT_FOUND`  | Attestation record not found           |
| `ERR_INVALID_HASH`           | Hash is not exactly 32 bytes           |
| `ERR_INVALID_PRINCIPAL`      | Principal is invalid (e.g., burn addr) |
| `ERR_INVALID_VERSION`        | Provided version is not valid          |
| `ERR_SELF_REFERENCE`         | Issuer cannot attest to self           |

---

## ✅ Deployment Notes

* Contract must be deployed by the intended administrator (owner).
* Consider integrating a front-end that allows:

  * Drag-and-drop document hashing
  * One-click attestation creation
  * Easy verification with QR/drag document again UX

---

## 🔐 Security Considerations

* Document content is **never stored** on-chain — only hashed.
* Attestations cannot be altered or deleted once written.
* Hash reuse is tracked and monitored via verification count.

---

## 📚 Future Enhancements

* Merkle tree support for batch attestations
* Zero-knowledge proof integration (e.g., ZK-SNARK compatibility)
* Off-chain timestamp synchronization via oracles
* Role-based access for organizations

---

## 📄 License

MIT — Free to use, fork, and build upon. Attribution appreciated.
