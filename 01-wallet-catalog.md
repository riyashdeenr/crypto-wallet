# 01 — Crypto Wallet Catalog & Taxonomy

> **Status:** Phase 1 (Neutral Documentation)  
> **Note:** Entries are listed alphabetically or by form factor within each category. No ratings, rankings, or recommendations are included in this document.

---

## Part A: Hardware Wallets (Dedicated Physical Signers)

### Category H1: Air-Gapped Dedicated Signers
*Devices designed to operate without a direct USB data or Bluetooth connection to an online host, communicating via QR codes, MicroSD cards, or camera optics.*

| Wallet | Vendor / Project | Primary Scope | Transport Method | Form Factor |
| :--- | :--- | :--- | :--- | :--- |
| **AirGap Vault** | Papers | Multi-chain | QR Code | Repurposed offline smartphone |
| **Blockstream Jade / Jade Plus** | Blockstream | Bitcoin & Liquid | QR Code, USB, Bluetooth | Compact screen device |
| **Coldcard Mk4 / Q** | Coinkite | Bitcoin-only | MicroSD, QR (Q), NFC, USB | Numeric/QWERTY keypad device |
| **Ellipal Titan 2.0 / Mini** | Ellipal | Multi-chain | QR Code only | Sealed touchscreen device |
| **Foundation Passport** | Foundation Devices | Bitcoin-only | QR Code, MicroSD | Bar-phone keypad device |
| **Keystone 3 Pro** | Keystone | Multi-chain | QR Code, MicroSD | Touchscreen device |
| **Krux** | Open-Source DIY | Bitcoin-only | QR Code | DIY off-the-shelf K210 hardware |
| **SeedSigner** | Open-Source DIY | Bitcoin-only (Stateless) | QR Code | DIY Raspberry Pi Zero |

---

### Category H2: USB / Bluetooth Connected Hardware Wallets
*Devices that connect directly to a desktop or mobile host via USB cable or Bluetooth Low Energy (BLE) to exchange unsigned/signed transaction payloads.*

| Wallet | Vendor / Project | Primary Scope | Transport Method | Form Factor |
| :--- | :--- | :--- | :--- | :--- |
| **BitBox02 (Multi / BTC-only)** | Shift Crypto | Multi-chain or BTC-only | USB-C (+ MicroSD backup) | Compact touch-sensor USB stick |
| **D'CENT Biometric** | IoTrust | Multi-chain | USB, Bluetooth | Fingerprint handheld device |
| **GridPlus Lattice1** | GridPlus | Multi-chain (EVM focus) | Wi-Fi/Ethernet + SafeCards | Desktop smart-card terminal |
| **KeepKey** | KeepKey / ShapeShift | Multi-chain | USB | Wide-screen USB device |
| **Ledger (Nano S Plus / X / Flex / Stax)** | Ledger | Multi-chain | USB-C, Bluetooth, NFC | USB stick / E-Ink touchscreen |
| **OneKey (Classic 1S / Pro / Touch)** | OneKey | Multi-chain | USB, Bluetooth, QR (Pro) | Card-sized / touchscreen device |
| **SafePal (S1 / S1 Pro / X1)** | SafePal | Multi-chain | QR Code (S1), Bluetooth (X1) | Card-sized keypad device |
| **SecuX (V20 / W20 / Nifty / Shield Bio)** | SecuX | Multi-chain | USB, Bluetooth | Touchscreen / biometric device |
| **Trezor (Model One / T / Safe 3 / Safe 5)** | SatoshiLabs | Multi-chain (BTC-only FW opt.) | USB-C | Compact button / touchscreen device |

---

### Category H3: NFC Smart Card Hardware Wallets
*Credit-card or ring form-factor hardware using a Secure Element chip that taps against an NFC-enabled phone to sign.*

| Wallet | Vendor / Project | Primary Scope | Transport Method | Form Factor |
| :--- | :--- | :--- | :--- | :--- |
| **Arculus Key Card** | CompoSecure | Multi-chain | NFC | Metal smart card |
| **Keycard** | Status | Ethereum / EVM | NFC | Open-source smart card |
| **Satochip** | Satochip | Multi-chain | NFC | Open-source smart card |
| **Tangem (2.0 / Ring)** | Tangem | Multi-chain | NFC | Card set (2–3 cards) / wearable ring |
| **TapSigner** | Coinkite | Bitcoin | NFC | Smart card |

---

### Category H4: Distributed / Split-Key Hardware Devices
*Hardware solutions that replace or augment single-seed recovery using Shamir secret sharing, multisig shards, or hardware+cloud quorums.*

| Wallet | Vendor / Project | Primary Scope | Key Architecture | Form Factor |
| :--- | :--- | :--- | :--- | :--- |
| **Bitkey** | Block | Bitcoin | 2-of-3 Multisig (Device + Phone + Cloud) | Biometric pebble + mobile app |
| **Cypherock X1** | Cypherock | Multi-chain | Shamir split across Vault + 4 NFC Cards | Hub device + 4 NFC cards |

---

## Part B: Software Wallets (Hot / Online / Coordinator Wallets)

### Category S1: Browser Extension & Multi-Chain Web3 Wallets
*Primarily used for interacting with decentralized applications (dApps), DeFi, and EVM/multi-chain ecosystems.*

| Wallet | Developer | Primary Scope | Platforms | Key Characteristic |
| :--- | :--- | :--- | :--- | :--- |
| **Brave Wallet** | Brave | Multi-chain (EVM, Solana, BTC) | Desktop / Mobile Browser | Built natively into Brave browser |
| **Coinbase Wallet** | Coinbase | Multi-chain | Extension, Mobile | Self-custody (separate from CEX) |
| **Enkrypt** | MyEtherWallet | Multi-chain | Extension | Open-source multi-chain extension |
| **Frame** | Frame | Ethereum / EVM | Desktop OS-native | System-wide signer routing to dApps |
| **MetaMask** | Consensys | EVM (+ non-EVM via Snaps) | Extension, Mobile | Most widely integrated dApp interface |
| **OKX Wallet** | OKX | Multi-chain | Extension, Mobile | Broad cross-chain & DEX aggregation |
| **Rabby Wallet** | DeBank | Ethereum / EVM | Extension, Desktop, Mobile | Built-in pre-sign tx simulation |
| **Rainbow** | Rainbow | Ethereum / EVM | Extension, Mobile | Consumer-focused EVM interface |
| **Taho** | Community (DAO) | Ethereum / EVM | Extension | Open-source community-owned |
| **Trust Wallet** | Trust Wallet | Multi-chain | Extension, Mobile | Broad token & mobile dApp support |

---

### Category S2: Ecosystem-Specific Software Wallets
*Wallets built primarily around a specific non-EVM blockchain architecture.*

| Wallet | Developer | Primary Ecosystem | Platforms |
| :--- | :--- | :--- | :--- |
| **Backpack** | Coral / Backpack | Solana & EVM | Extension, Mobile |
| **Eternl / Lace / Yoroi** | Various (IOG, Emurgo, etc.) | Cardano | Extension, Mobile |
| **Keplr** | Chainapsis | Cosmos / IBC | Extension, Mobile |
| **Leap** | Leap | Cosmos / IBC | Extension, Mobile |
| **Leather / Xverse / UniSat** | Various | Bitcoin (Ordinals / Runes / Stacks) | Extension, Mobile |
| **Petra** | Aptos Labs | Aptos | Extension, Mobile |
| **Phantom** | Phantom | Solana (+ EVM, BTC, Sui) | Extension, Mobile |
| **Solflare** | Solflare | Solana | Extension, Mobile |
| **Sui Wallet / Slush** | Mysten Labs | Sui | Extension, Mobile |
| **Tonkeeper** | Ton Apps | TON | Extension, Mobile, Desktop |

---

### Category S3: Bitcoin-Focused Desktop & Mobile Software Wallets
*Specialized Bitcoin wallets ranging from full-node clients and hardware coordinators to Lightning Network mobile apps.*

| Wallet | Developer | Focus Area | Platforms |
| :--- | :--- | :--- | :--- |
| **Bitcoin Core** | Bitcoin Core Contributors | Full validating node + reference wallet | Desktop |
| **BlueWallet** | BlueWallet | Bitcoin on-chain + Lightning | Mobile |
| **Electrum** | Electrum Technologies | Lightweight SPV, hardware pairing, scripts | Desktop, Mobile |
| **Nunchuk** | Nunchuk | Collaborative multisig & inheritance | Desktop, Mobile |
| **Phoenix / Breez / Zeus** | ACINQ / Breez / Zeus | Self-custodial Lightning Network | Mobile |
| **Sparrow Wallet** | Craig Raw | Advanced UTXO control, PSBT, HW coordinator | Desktop |
| **Specter Desktop** | Specter Solutions | Multisig & Bitcoin Core coordinator | Desktop |
| **Wasabi Wallet** | zkSNACKs / Open-Source | Privacy-focused / CoinJoin | Desktop |

---

### Category S4: Multi-Asset Desktop & Privacy Software Wallets
*Standalone desktop/mobile applications focused on multi-asset portfolios or privacy coins.*

| Wallet | Developer | Primary Scope | Platforms |
| :--- | :--- | :--- | :--- |
| **Atomic Wallet** | Atomic | Multi-chain | Desktop, Mobile |
| **Cake Wallet** | Cake Labs | Monero, Bitcoin, Litecoin, EVM | Mobile, Desktop |
| **Exodus** | Exodus Movement | Multi-chain | Desktop, Mobile, Extension |
| **Feather Wallet** | Feather | Monero | Desktop |

---

### Category S5: Smart Contract & Multisig Wallets (Account Abstraction)
*On-chain smart contract accounts enabling M-of-N approvals, spending limits, and social recovery rather than a single EOA private key.*

| Wallet | Developer | Primary Scope | Mechanism |
| :--- | :--- | :--- | :--- |
| **Ambire Wallet** | Ambire | EVM | Smart contract account + email/HW signers |
| **Argent** | Argent | Starknet / EVM | Smart contract account + guardians |
| **Safe (formerly Gnosis Safe)** | Safe | EVM | M-of-N Multisig smart contract vault |
| **Squads** | Squads | Solana | M-of-N Multisig smart contract vault |

---

### Category S6: MPC / Seedless Software Wallets
*Software wallets that eliminate traditional 12/24-word seed phrases using Multi-Party Computation (MPC) threshold signatures.*

| Wallet | Developer | Primary Scope | Mechanism |
| :--- | :--- | :--- | :--- |
| **Zengo** | Zengo | Multi-chain | 2-party MPC (User device + Zengo server share) |

---

### Category S7: Institutional / Enterprise Custody & MPC (Reference Only)
*Included for completeness in cybersecurity research; typically not used by individual retail users.*

| Platform | Model | Primary Use Case |
| :--- | :--- | :--- |
| **Anchorage Digital** | Qualified Custodian (HSM / Biometrics) | Institutional regulated custody |
| **Copper (ClearLoop)** | MPC Custody | Institutional trading & settlement |
| **Fireblocks** | MPC-CMP + Hardware Enclaves | Institutional treasury & exchange ops |
| **Fordefi** | MPC + DeFi Policy Engine | Institutional DeFi operations |
