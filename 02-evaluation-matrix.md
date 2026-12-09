# 02 — Crypto Wallet Evaluation Matrix (Framework)

> **Status:** Phase 1 (Criteria Definition Only — No Wallets Scored Yet)  
> **Purpose:** Establish an objective, cybersecurity-grounded rubric before evaluating any individual wallet. Every criterion is designed to be backed by verifiable evidence (source code, audit reports, hardware specs, CVE/incident history).

---

## 1. Evaluation Pillars & Sub-Criteria

### Pillar A: Security Architecture & Cryptography
*Evaluates how private keys are generated, isolated, signed with, and backed up.*

| ID | Criterion | What We Measure (Factual Evidence) | Scale / Options | Reference Standard / Mapping |
| :--- | :--- | :--- | :--- | :--- |
| **A1** | **Source Code Transparency** | Are firmware, software, and hardware schematics open-source? Are builds reproducible? | `1` Closed-source → `3` Partial (app open, SE closed) → `5` Fully open-source + reproducible builds | **WalletScrutiny** (Reproducibility) |
| **A2** | **Key Isolation & Hardware Security** | Secure Element (EAL5+/6+), dual-chip architecture, physical tamper resistance, PIN brute-force protection. | `1` General OS memory → `3` OS enclave/encrypted vault → `5` Audited Secure Element / Stateless air-gap | **Common Criteria (EAL5+/6+)** · **CCSS** |
| **A3** | **Communication Attack Surface** | Attack vectors exposed during signing (USB data, Bluetooth, Wi-Fi, NFC, QR, MicroSD). | `1` Always online → `3` USB/BLE connected → `5` Strictly air-gapped (QR / MicroSD only) | **CCSS (Key Storage)** · **NIST SP 800-57** |
| **A4** | **Signing Transparency (Clear Signing)** | Ability to decode and display human-readable transaction/contract details on a trusted screen before approval; transaction simulation support. | `1` Blind signing only → `3` Basic transfers clear, DeFi blind → `5` Full clear signing / ABI decoding / simulation | **EIP-712 / ERC-7730** · **ATT&CK `T1566`** |
| **A5** | **Key Management & Recovery Standards** | BIP-39 standard compliance, Passphrase ("25th word") support, SLIP-39 / Shamir, PSBT / Multisig compatibility, duress PIN. | `1` Proprietary/non-exportable → `3` Standard BIP-39 → `5` Standard + Passphrase + Multisig/PSBT | **BIP-39 / SLIP-39 / BIP-174** · **CCSS** |

---

### Pillar B: Trust Model & Security Track Record
*Evaluates historical resilience, independent verification, and vendor lock-in risk.*

| ID | Criterion | What We Measure (Factual Evidence) | Scale / Options | Reference Standard / Mapping |
| :--- | :--- | :--- | :--- | :--- |
| **B1** | **Historical Security Incidents** | Documented key-extraction flaws, supply-chain compromises, companion SDK hacks, or customer PII leaks—and quality of vendor response. | `1` Unmitigated fund-loss exploit → `3` Minor/adjacent incident (PII or UI) patched → `5` Clean long-term track record | **CVE / NVD** · **ATT&CK `T1195`** |
| **B2** | **Independent Audits & Bug Bounties** | Frequency and scope of public third-party security audits; active public bug bounty program. | `1` No public audits → `3` Periodic audits → `5` Continuous audits + active public bounty | **CCSS Aspect 8 (Security Audits)** |
| **B3** | **Vendor Independence (Exit Risk)** | Can funds be recovered and transacted if the vendor disappears tomorrow? Does it work with 3rd-party open-source interfaces (e.g., Sparrow, Rabby)? | `1` Hard vendor lock-in → `3` Seed exportable, app required → `5` Fully interoperable with 3rd-party clients | **CCSS (Key Recovery / Continuity)** |

---

### Pillar C: Privacy, Operations & Usability
*Evaluates practical day-to-day operability, privacy leakage, and operational overhead.*

| ID | Criterion | What We Measure (Factual Evidence) | Scale / Options |
| :--- | :--- | :--- | :--- |
| **C1** | **Privacy Posture** | Telemetry/analytics collection, default reliance on vendor RPC/backend servers, custom node / Tor / coin-control support. | `1` Heavy telemetry / forced vendor server → `3` Opt-out telemetry / custom RPC → `5` Zero telemetry + custom node + Tor + UTXO control |
| **C2** | **Ecosystem & Asset Coverage** | Breadth of supported blockchains, tokens, and dApp standards (Bitcoin-only vs. EVM vs. Multi-chain). *(Note: Narrow scope is not inherently negative for a Vault.)* | Categorical tag + `1–5` breadth index |
| **C3** | **Operational Friction & UX** | Setup clarity, firmware update safety, backup verification, speed of daily signing, mobile/desktop ergonomics. | `1` High friction / error-prone → `3` Moderate → `5` Smooth, guided, low-error UX |
| **C4** | **Cost & Supply Chain Verification** | Retail price (or DIY BOM cost), tamper-evident packaging, cryptographic genuine-device attestation. | Actual USD cost + `Yes/No` attestation check |

---

## 2. Role-Based Weighting Profiles (For Phase 2)

Because a **Vault** (offline long-term storage) and a **Burner** (daily active Web3 interaction) have opposite priorities, Phase 2 will score wallets against **two separate weighting profiles** rather than a single generic score:

| Pillar | Vault Profile (Cold Storage) | Burner Profile (Active / Daily) |
| :--- | :---: | :---: |
| **A. Security Architecture & Cryptography** | **50%** | **30%** |
| **B. Trust Model & Track Record** | **35%** | **20%** |
| **C. Privacy, Operations & Usability** | **15%** | **50%** |

> **Non-Compensatory Vault Security Gate:** Any standalone wallet with `A2 (Key Isolation) ≤ 2` (hot software keys stored on general-purpose OS/browser memory) is **capped at `3.00`** for standalone Cold Vault scoring so free/open-source UX cannot mask the absence of hardware isolation. Its **Burner Score** is uncapped.

---

## 3. Phase 2 Scoring Results

The populated matrix—covering all **65 wallets** across `A1–A5`, `B1–B3`, `C1–C4`, with computed **Vault** and **Burner** weighted scores and factual evidence notes—is now published in [03-phase2-scoring.md](./03-phase2-scoring.md) and interactively searchable/sortable in [index.html](./index.html).

---

## 4. Planned Phase 3 Quadrant Views (Unplotted)

Once Phase 2 scoring is complete, we will plot the catalog into two primary quadrants:

1. **Quadrant 1 — Strategic Security vs. Usability:**
   - **X-Axis:** Operational Usability & Ecosystem Breadth (`C2 + C3`)
   - **Y-Axis:** Security Assurance & Trust Minimization (`A1–A5 + B1–B3`)
2. **Quadrant 2 — Vault vs. Burner Fitness:**
   - **X-Axis:** Burner Fitness Score (Active Web3 / Daily Transacting)
   - **Y-Axis:** Vault Fitness Score (Long-Term Offline Cold Storage)
