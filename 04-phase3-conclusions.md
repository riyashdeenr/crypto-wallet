# 04 — Phase 3: Synthesis, Quadrant Conclusions & Recommended Stacks

> **Status:** Phase 3 Complete  
> **Data Source:** Derived from the 65-wallet, 12-criterion scoring matrix in [03-phase2-scoring.md](./03-phase2-scoring.md) and visualized interactively in [index.html](./index.html).

---

## 1. Key Findings Across the 65-Wallet Landscape

### Finding 1: No Single Wallet Wins Both "Vault" and "Burner"
Plotting **Vault Fitness** (`50% Security / 35% Trust / 15% Ops`) against **Burner Fitness** (`30% Security / 20% Trust / 50% Ops`) confirms mathematically why a **2-wallet architecture** is essential:
- **Air-gapped hardware signers (`H1`)** dominate long-term cold storage (`Vault Avg: 4.21`), but suffer from deliberate operational friction and narrower ecosystem reach (especially Bitcoin-only signers).
- **Browser & mobile Web3 wallets (`S1/S2`)** excel at daily DeFi/dApp speed and pre-sign transaction simulation, but live on general-purpose connected endpoints (`A2 = 2, A3 = 1`), making them structurally unsuitable for holding serious long-term savings.

### Finding 2: Open-Source + Secure Element Is the Modern Hardware Baseline — And 2026 Track Records Matter
Older hardware wallets forced a trade-off between **open-source without a Secure Element** or **Secure Element with closed-source firmware**. Modern top-scoring hardware wallets have eliminated that trade-off—and live **Dec 2026 verification** highlighted why continuous incident tracking (`B1`) is critical:
- **Cleanest Verified Leaders (Dec 2026):** **Foundation Passport** (4.63 Vault, Keylabs audited), **BitBox02** (4.55 Vault, dual-chip ATECC608B + open-source MCU), **Blockstream Jade Plus / Jade** (4.57 / 4.53 Vault, open-source blind-oracle virtual SE), and **Trezor Safe 3 / Safe 5** (4.47 / 4.47 Vault, NDA-free Infineon OPTIGA EAL6+ SE).
- **Notable 2026 Incidents Captured in Verified Baseline:**
  - **Coldcard (Mk4 / Q):** July 2026 disclosure of a weak-RNG entropy flaw in legacy firmware (`<5.6.0` / `<1.5.0Q`, ~$89M–$130M swept; patched in `v5.6.2+` / `v1.5.2Q+`, requiring seed migration for affected seeds).
  - **Keystone 3 Pro:** October 2026 website/analytics breach exposed customer PII and the WebAuth device-attestation key (zero user keys/funds lost; Keystone destroyed 18,835 unshipped devices and rotated the key).
  - **Tangem:** July 2026 physical lab laser fault-injection disclosure (`SetPin`, requires decapping/lab equipment) + Oct 2026 third-party helpdesk PII breach (no funds lost).

### Finding 3: NFC Smart Cards (`H3`) Trade Clear Signing for Convenience
NFC cards like **Tangem**, **Keycard**, **Satochip**, and **TapSigner** achieve strong physical chip isolation (`A2 = 5`, EAL6+ Secure Elements) at very low cost (\$25–\$99), **but they have no screen (`A4 = 1`)**.
- **Security Implication:** Because you cannot verify the destination address or contract payload on the card itself, a compromised smartphone can trick you into blind-signing a malicious transaction. They work best as **secondary backups, multisig cosigners, or travel/spending cards** rather than your sole high-value Vault.

### Finding 4: In Software Burners, Transaction Simulation Beats Legacy Brand Share
Among EVM browser wallets (`S1`), **Rabby Wallet (Burner: 4.08)** and **Frame (Burner: 4.02)** outperform legacy **MetaMask (3.77)** because of pre-sign transaction simulation, scam-contract warnings, OS-level isolation (Frame), and stronger privacy defaults. Conversely, closed-source multi-asset wallets with poor incident/audit transparency (**Atomic Wallet: Vault 2.20**, **Trust Wallet: Vault 2.75**) sit in the bottom-left risk zone.

### Finding 5: Price Does Not Scale Linearly With Security
In the **Price-to-Security Efficiency Plot** (Hardware only):
- The security frontier peaks between **\$50 and \$170** (DIY **SeedSigner / Krux** ~\$40–\$50, **Blockstream Jade** ~\$65, **Trezor Safe 3** ~\$79, **BitBox02 / Keystone 3 Pro** ~\$149, **Trezor Safe 5** ~\$169).
- Paying \$300–\$400+ (e.g., **Ledger Stax** or **GridPlus Lattice1**) buys specialized form factors (E-Ink, desktop ABI terminal) rather than a proportionally higher baseline security score.

---

## 2. Threat-Model Takeaways (What Actually Protects You)

| Real-World Attack Vector | Primary Defense in a 2-Wallet Stack |
| :--- | :--- |
| **Phishing / Malicious Drainer** | Never connect your **Vault** to dApps; use a **Burner** with pre-sign simulation (e.g., Rabby) holding only small funds. |
| **Blind Signing / Compromised Front-End** | Hardware wallet with a **trusted screen & Clear Signing** (`A4 ≥ 4`) + avoiding complex smart-contract approvals on your Vault. |
| **Endpoint Infostealer Malware** | Private keys stay offline inside the hardware Secure Element (`A2 ≥ 4`); malware on your PC cannot extract the seed. |
| **Physical Device Theft** | Hardware Secure Element (`A2 = 5`) + strong PIN + **BIP-39 Passphrase ("25th word")** stored separately from the 24 words. |
| **Vendor Supply-Chain / App Compromise** | Pair your hardware wallet with **independent open-source software** (e.g., **Sparrow** for Bitcoin, **Rabby/Frame** for EVM) instead of relying solely on the vendor's app (`B3 = 5`). |
| **Vendor Shutdown / Bankruptcy** | Standard **BIP-39** seed phrase (`A5 ≥ 4`) allows instant recovery into any compliant wallet from another manufacturer. |

---

## 3. Recommended Vault + Burner Stacks (By User Profile)

### Profile 1: Multi-Chain / EVM & DeFi User (Best Overall Balance)
- **Vault (Hardware):** **Trezor Safe 5 / Safe 3** *(USB-C, open-source, Optiga SE)* **OR** **Keystone 3 Pro** *(strictly QR air-gapped, large screen)* **OR** **BitBox02 Multi** *(Swiss dual-chip, MicroSD backup)*.
- **Burner (Software):** **Rabby Wallet** (EVM) + **Phantom** (if using Solana).
- **Why it works:** Pairs a high-assurance, open-source hardware vault with a daily burner that simulates transactions and flags drainers before you click approve.

### Profile 2: Bitcoin-Only Long-Term Holder (Maximum Security / Trust Minimization)
- **Vault (Hardware):** **Coldcard Mk4 / Q** **OR** **Foundation Passport** **OR** **Blockstream Jade Plus** (air-gapped via QR / MicroSD).
- **Coordinator / Watch-Only Software:** **Sparrow Wallet** (Desktop, paired with your own node or Tor) + **BlueWallet** (Mobile watch-only / Lightning).
- **Why it works:** Eliminates multi-chain smart-contract attack surface completely; zero USB data connection needed; full UTXO control and vendor independence.

### Profile 3: Budget / DIY Cybersecurity Enthusiast
- **Vault (Hardware):** **SeedSigner** (~$50 RPi Zero) or **Krux** (~$40 K210) — stateless, 100% open-source, air-gapped QR.
- **Coordinator / Burner:** **Sparrow Wallet** (BTC) + **Rabby** / **Frame** (EVM).
- **Why it works:** Zero persistent key storage on the device (immune to physical chip extraction if stolen) and zero reliance on any hardware wallet vendor's supply chain.

### Profile 4: High-Value / Paranoid Treasury (Zero Single-Vendor Trust)
- **Vault Architecture:** **2-of-3 Multi-Vendor Multisig**
  - **For Bitcoin:** e.g., **Coldcard** + **BitBox02** + **Foundation Passport** coordinated via **Sparrow Wallet** or **Nunchuk**.
  - **For Ethereum / EVM:** **Safe (Gnosis Safe)** smart contract vault controlled by 2-of-3 distinct hardware signers (e.g., **Trezor Safe 5** + **Keystone 3 Pro** + **GridPlus Lattice1**).
- **Why it works:** Even a catastrophic zero-day backdoor in one hardware manufacturer cannot compromise your funds.

---

## 4. Next Steps (Factual Verification Phase)
With the full framework, scoring engine, visualizations, and conclusions in place, the project is ready for targeted **factual deep-dives** (e.g., verifying exact firmware versions, CVE/advisory citations, audit PDFs, and current retail prices for your top shortlisted candidates).
