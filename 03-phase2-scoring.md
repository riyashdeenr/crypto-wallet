# 03 — Phase 2: Evidence & Scoring Matrix

> **Status:** Phase 2 Complete (Evidence & Scoring)  
> **Phase 3 (Quadrant Plotting & Strategic Conclusions):** Pending — not plotted yet.

---

## Scoring Formula & Transparency

Every wallet is scored `1` to `5` across all **12 criteria** defined in [02-evaluation-matrix.md](./02-evaluation-matrix.md):

- **Pillar A (Security Architecture):** Mean of `A1, A2, A3, A4, A5`
- **Pillar B (Trust & Track Record):** Mean of `B1, B2, B3`
- **Pillar C (Privacy, Ops & UX):** Mean of `C1, C2, C3, C4`
  *(For `C4`, `5` = Free/Open-Source or strong cryptographic attestation + fair price; `3` = moderate cost or basic packaging check; `1` = very expensive / enterprise contract or weak attestation.)*
- **Vault Score (Cold Storage):** `(0.50 × Pillar A) + (0.35 × Pillar B) + (0.15 × Pillar C)`
- **Burner Score (Active Daily):** `(0.30 × Pillar A) + (0.20 × Pillar B) + (0.50 × Pillar C)`

---

## Part A: Hardware Wallets (24 Devices)

### Category H1: Air-Gapped Dedicated Signers

| Wallet | A1 | A2 | A3 | A4 | A5 | B1 | B2 | B3 | C1 | C2 | C3 | C4 | Pillar A | Pillar B | Pillar C | **Vault** | **Burner** | Key Factual Evidence / Notes |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Coldcard Mk4 / Q** | 4 | 5 | 5 | 4 | 5 | 5 | 4 | 5 | 5 | 1 | 3 | 4 | 4.60 | 4.67 | 3.25 | **4.42** | **3.94** | Source-available (not OSI) firmware, dual SE, MicroSD/QR/NFC air-gap, Bitcoin-only, strong PSBT/multisig & Sparrow/Electrum interop, clean fund-loss record. |
| **Foundation Passport** | 5 | 5 | 5 | 4 | 5 | 5 | 4 | 5 | 5 | 1 | 4 | 3 | 4.80 | 4.67 | 3.25 | **4.52** | **4.00** | Open-source firmware & hardware schematics, SE chip, QR/MicroSD air-gap, Bitcoin-only, polished keypad UX, ~$199–299 price point. |
| **SeedSigner** | 5 | 4 | 5 | 4 | 5 | 5 | 3 | 5 | 5 | 1 | 2 | 5 | 4.60 | 4.33 | 3.25 | **4.30** | **3.87** | 100% open-source DIY stateless RPi Zero signer (zero persistent key storage = strong physical resistance, no SE), QR air-gap, Bitcoin-only, high setup friction, ~$50 DIY BOM. |
| **Krux** | 5 | 4 | 5 | 4 | 5 | 5 | 3 | 5 | 5 | 1 | 2 | 5 | 4.60 | 4.33 | 3.25 | **4.30** | **3.87** | 100% open-source DIY stateless signer on K210 hardware, QR air-gap, Bitcoin-only, zero vendor lock-in, technical DIY setup, ~$30–50 BOM. |
| **Blockstream Jade / Plus** | 5 | 4 | 5 | 4 | 5 | 5 | 4 | 5 | 5 | 2 | 4 | 5 | 4.60 | 4.67 | 4.00 | **4.53** | **4.31** | Fully open-source firmware/hardware, virtual SE (blind oracle) on Jade + genuine SE option on Plus, QR/USB/BLE, Bitcoin & Liquid, ~$65–149. |
| **Keystone 3 Pro** | 4 | 5 | 5 | 4 | 5 | 4 | 4 | 5 | 4 | 4 | 4 | 4 | 4.60 | 4.33 | 4.00 | **4.42** | **4.25** | Open-source firmware (3 PCI SE chips), strictly QR/MicroSD air-gap, large screen with EVM/Solana/BTC clear signing, pairs with MetaMask/Rabby/Sparrow, ~$149. |
| **AirGap Vault** | 5 | 3 | 5 | 4 | 4 | 5 | 4 | 4 | 4 | 4 | 3 | 5 | 4.20 | 4.33 | 4.00 | **4.22** | **4.13** | Open-source app turning an old offline smartphone into a QR air-gapped signer; relies on phone's OS enclave rather than dedicated hardware wallet SE; free. |
| **Ellipal Titan 2.0 / Mini** | 1 | 4 | 5 | 3 | 3 | 4 | 2 | 2 | 2 | 4 | 4 | 3 | 3.20 | 2.67 | 3.25 | **3.02** | **3.12** | Closed-source firmware, CC EAL5+ sealed metal body, QR-only air-gap, tied primarily to Ellipal companion app (high vendor dependency), limited public audits. |

---

### Category H2: USB / Bluetooth Connected Hardware Wallets

| Wallet | A1 | A2 | A3 | A4 | A5 | B1 | B2 | B3 | C1 | C2 | C3 | C4 | Pillar A | Pillar B | Pillar C | **Vault** | **Burner** | Key Factual Evidence / Notes |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Trezor (Safe 3 / Safe 5)** | 5 | 5 | 3 | 4 | 5 | 4 | 5 | 5 | 4 | 4 | 4 | 4 | 4.40 | 4.67 | 4.00 | **4.43** | **4.25** | Fully open-source firmware & NDA-free Optiga SE (fixes older Model One/T physical voltage-glitching risk), USB-C, SLIP-39 + BIP-39, broad 3rd-party support (Sparrow/Rabby), ~$79–169. |
| **BitBox02 (Multi / BTC-only)** | 5 | 5 | 3 | 4 | 5 | 5 | 5 | 5 | 5 | 3 | 4 | 4 | 4.40 | 5.00 | 4.00 | **4.55** | **4.32** | Open-source firmware, dual-chip (MCU + SE), USB-C + instant MicroSD backup, clean track record, strong audits, Swiss-made, ~$149. |
| **Ledger (Nano S+/X/Flex/Stax)** | 2 | 5 | 3 | 4 | 4 | 2 | 4 | 4 | 2 | 5 | 4 | 4 | 3.60 | 3.33 | 3.75 | **3.53** | **3.62** | Closed-source BOLOS/SE firmware, strong EAL5+/6+ SE, broad clear signing & ecosystem support; docked on B1/C1 for 2020 PII breach, 2023 Connect Kit supply-chain hack, and Ledger Recover controversy. |
| **OneKey (Classic 1S / Pro)** | 4 | 5 | 4 | 4 | 4 | 4 | 4 | 4 | 3 | 5 | 4 | 4 | 4.20 | 4.00 | 4.00 | **4.10** | **4.06** | Open-source firmware/app (EAL6+ SE), USB/BLE + QR air-gap on Pro, broad multi-chain support, pairs with MetaMask/Rabby/Sparrow, ~$99–278. |
| **GridPlus Lattice1** | 3 | 5 | 3 | 5 | 4 | 5 | 4 | 3 | 3 | 4 | 4 | 2 | 4.00 | 4.00 | 3.25 | **3.89** | **3.63** | Strongest EVM clear-signing ABI display & physical tamper mesh + SafeCards; partially closed firmware, desktop-tethered Wi-Fi/Eth, high cost (~$397). |
| **SafePal (S1 / S1 Pro / X1)** | 2 | 4 | 4 | 3 | 3 | 4 | 3 | 2 | 2 | 5 | 4 | 4 | 3.20 | 3.00 | 3.75 | **3.21** | **3.44** | S1 is QR air-gapped (EAL5+ SE) & affordable (~$50–90), X1 is open-source BLE; S1 firmware closed-source and heavily tied to SafePal mobile app. |
| **KeepKey** | 4 | 2 | 3 | 3 | 4 | 3 | 3 | 4 | 3 | 3 | 3 | 4 | 3.20 | 3.33 | 3.25 | **3.25** | **3.25** | Open-source Trezor-fork lineage, lacks Secure Element (vulnerable to physical chip-extraction if stolen without passphrase), slower maintenance cadence, ~$78. |
| **D'CENT Biometric** | 1 | 4 | 3 | 3 | 3 | 4 | 2 | 2 | 2 | 4 | 4 | 3 | 2.80 | 2.67 | 3.25 | **2.82** | **3.00** | Closed-source firmware, EAL5+ SE with fingerprint reader, USB/BLE, reliant on D'CENT app, limited public audit transparency, ~$139. |
| **SecuX (V20 / W20 / Shield Bio)** | 1 | 4 | 3 | 3 | 3 | 4 | 2 | 2 | 2 | 4 | 3 | 3 | 2.80 | 2.67 | 3.00 | **2.78** | **2.87** | Closed-source firmware, EAL5+ SE, USB/BLE, relies primarily on vendor app, limited independent open-source verifiability, ~$119–149. |

---

### Category H3: NFC Smart Card Hardware Wallets

| Wallet | A1 | A2 | A3 | A4 | A5 | B1 | B2 | B3 | C1 | C2 | C3 | C4 | Pillar A | Pillar B | Pillar C | **Vault** | **Burner** | Key Factual Evidence / Notes |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Tangem (2.0 / Ring)** | 2 | 5 | 4 | 1 | 2 | 3 | 4 | 2 | 3 | 5 | 5 | 4 | 2.80 | 3.00 | 4.25 | **3.09** | **3.57** | EAL6+ Samsung SE (audited by Kudelski/Riscure), ultra-easy NFC tap UX, no screen (blind signing on phone = A4=1), seedless default limits 3rd-party exit; Dec 2024 mobile app seed-logging bug patched quickly. |
| **Satochip** | 5 | 5 | 4 | 1 | 4 | 5 | 3 | 4 | 4 | 3 | 3 | 5 | 3.80 | 4.00 | 3.75 | **3.86** | **3.82** | Fully open-source JavaCard NFC smartcard (EAL6+), works with Sparrow/Electrum/Seedkeeper, no on-card screen (relies on host display), very low cost (~$25). |
| **Keycard** | 5 | 5 | 4 | 1 | 4 | 5 | 4 | 4 | 4 | 3 | 3 | 5 | 3.80 | 4.33 | 3.75 | **3.98** | **3.88** | Fully open-source NFC JavaCard (Status), EAL6+ SE, BIP-39 compatible, no screen (blind to card), ~$29. |
| **TapSigner** | 4 | 5 | 4 | 1 | 3 | 5 | 3 | 4 | 5 | 1 | 4 | 5 | 3.40 | 4.00 | 3.75 | **3.66** | **3.70** | Coinkite Bitcoin NFC card, works with Nunchuk/Sparrow, no screen, designed for quick tap signing & backup, ~$29. |
| **Arculus Key Card** | 1 | 5 | 4 | 1 | 3 | 4 | 3 | 2 | 2 | 4 | 4 | 4 | 2.80 | 3.00 | 3.50 | **2.98** | **3.19** | Closed-source CompoSecure EAL6+ metal NFC card, 3FA mobile UX, no screen (blind signing), tied to Arculus app, ~$99. |

---

### Category H4: Distributed / Split-Key Hardware Devices

| Wallet | A1 | A2 | A3 | A4 | A5 | B1 | B2 | B3 | C1 | C2 | C3 | C4 | Pillar A | Pillar B | Pillar C | **Vault** | **Burner** | Key Factual Evidence / Notes |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Bitkey** | 4 | 4 | 3 | 1 | 4 | 5 | 4 | 3 | 3 | 1 | 5 | 3 | 3.20 | 4.00 | 3.00 | **3.45** | **3.26** | Block's 2-of-3 Bitcoin multisig (biometric pebble + mobile + cloud server); open-source app/FW, no screen on device (A4=1), emergency recovery kit mitigates vendor exit, ~$150. |
| **Cypherock X1** | 4 | 5 | 3 | 4 | 4 | 5 | 4 | 3 | 4 | 4 | 3 | 3 | 4.00 | 4.00 | 3.50 | **3.93** | **3.75** | Splits keys via Shamir across 1 vault + 4 EAL6+ NFC cards (no seed paper needed, can also act as seed backup), audited by Keylabs, OLED screen, ~$159. |

---

## Part B: Software Wallets (41 Applications)

### Category S1: Browser Extension & Multi-Chain Web3 Wallets

| Wallet | A1 | A2 | A3 | A4 | A5 | B1 | B2 | B3 | C1 | C2 | C3 | C4 | Pillar A | Pillar B | Pillar C | **Vault** | **Burner** | Key Factual Evidence / Notes |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Rabby Wallet** | 5 | 2 | 1 | 5 | 4 | 5 | 4 | 5 | 3 | 4 | 5 | 5 | 3.40 | 4.67 | 4.25 | **3.97** | **4.08** | Open-source (DeBank), industry-leading pre-sign transaction simulation & scam risk alerts, seamless hardware wallet pairing, EVM-focused, free. |
| **Frame** | 5 | 2 | 1 | 4 | 4 | 5 | 4 | 5 | 5 | 3 | 4 | 5 | 3.20 | 4.67 | 4.25 | **3.87** | **4.02** | Open-source OS-native desktop EVM signer; isolates signing from browser extension attack surface, custom RPC/node support, strong HW pairing, free. |
| **MetaMask** | 4 | 2 | 1 | 3 | 4 | 4 | 5 | 5 | 2 | 5 | 4 | 5 | 2.80 | 4.67 | 4.00 | **3.63** | **3.77** | Source-available (Consensys), widest dApp & Snaps compatibility, strong audits/bounties; default Infura RPC IP/metadata collection lowers privacy score. |
| **Brave Wallet** | 5 | 2 | 1 | 3 | 4 | 5 | 4 | 5 | 4 | 4 | 4 | 5 | 3.00 | 4.67 | 4.25 | **3.77** | **3.96** | Open-source, built natively into Brave browser (reduces extension spoofing/phishing risk), EVM/Solana/BTC support, HW wallet pairing, free. |
| **Taho** | 5 | 2 | 1 | 3 | 4 | 5 | 4 | 5 | 4 | 3 | 3 | 5 | 3.00 | 4.67 | 3.75 | **3.70** | **3.71** | Fully open-source, community-owned EVM extension with privacy focus; smaller dev velocity and ecosystem reach than MetaMask/Rabby. |
| **Rainbow** | 5 | 2 | 1 | 4 | 3 | 5 | 4 | 5 | 3 | 4 | 5 | 5 | 3.00 | 4.67 | 4.25 | **3.77** | **3.96** | Open-source EVM wallet with polished mobile/extension UX, tx previews, and hardware wallet support, free. |
| **Enkrypt** | 5 | 2 | 1 | 3 | 3 | 5 | 3 | 5 | 3 | 5 | 4 | 5 | 2.80 | 4.33 | 4.25 | **3.55** | **3.83** | Open-source multi-chain extension by MyEtherWallet (EVM, Polkadot, BTC, etc.), standard BIP-39 export, free. |
| **Coinbase Wallet** | 2 | 2 | 1 | 4 | 3 | 4 | 4 | 4 | 2 | 5 | 5 | 5 | 2.40 | 4.00 | 4.25 | **3.24** | **3.65** | Closed-source self-custody wallet, strong tx previews & passkey/smart-wallet UX, telemetry/centralized API reliance, free. |
| **OKX Wallet** | 2 | 2 | 1 | 4 | 3 | 4 | 4 | 4 | 2 | 5 | 5 | 5 | 2.40 | 4.00 | 4.25 | **3.24** | **3.65** | Closed-source (partial open components), massive chain & DEX coverage, built-in risk scanning, high backend telemetry, free. |
| **Trust Wallet** | 2 | 2 | 1 | 3 | 3 | 2 | 3 | 4 | 2 | 5 | 4 | 5 | 2.20 | 3.00 | 4.00 | **2.75** | **3.26** | Core library open-source but mobile/extension largely closed; docked on B1 for 2023 WASM weak-entropy browser extension vulnerability (~$170K drained, reimbursed), free. |

---

### Category S2: Ecosystem-Specific Software Wallets

| Wallet | A1 | A2 | A3 | A4 | A5 | B1 | B2 | B3 | C1 | C2 | C3 | C4 | Pillar A | Pillar B | Pillar C | **Vault** | **Burner** | Key Factual Evidence / Notes |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Phantom** | 2 | 2 | 1 | 4 | 3 | 5 | 4 | 4 | 2 | 4 | 5 | 5 | 2.40 | 4.33 | 4.00 | **3.32** | **3.59** | Closed-source, top Solana (+ EVM/BTC/Sui) UX, strong tx simulation & scam-domain blocking, HW wallet support, free. |
| **Solflare** | 2 | 2 | 1 | 4 | 3 | 5 | 4 | 4 | 3 | 2 | 5 | 5 | 2.40 | 4.33 | 3.75 | **3.28** | **3.46** | Closed-source Solana specialist with tx simulation, burner-wallet features, and Ledger/Keystone pairing, free. |
| **Backpack** | 4 | 2 | 1 | 4 | 3 | 5 | 4 | 4 | 3 | 3 | 4 | 5 | 2.80 | 4.33 | 3.75 | **3.48** | **3.58** | Open-source app code (Coral), Solana & EVM, NFT locking security feature, HW pairing, free. |
| **Keplr** | 5 | 2 | 1 | 3 | 4 | 5 | 4 | 5 | 3 | 3 | 4 | 5 | 3.00 | 4.67 | 3.75 | **3.70** | **3.71** | Open-source flagship Cosmos/IBC wallet, strong Ledger/Keystone integration, standard BIP-39, free. |
| **Leap** | 2 | 2 | 1 | 3 | 3 | 5 | 3 | 4 | 3 | 3 | 5 | 5 | 2.20 | 4.00 | 4.00 | **3.10** | **3.46** | Closed-source Cosmos/IBC wallet with slick UX and in-wallet IBC routing, free. |
| **Sui Wallet / Slush** | 5 | 2 | 1 | 3 | 3 | 5 | 4 | 4 | 3 | 1 | 4 | 5 | 2.80 | 4.33 | 3.25 | **3.40** | **3.33** | Open-source reference Sui wallet (Mysten Labs), zkLogin & standard seed support, single-ecosystem, free. |
| **Petra** | 5 | 2 | 1 | 3 | 3 | 5 | 4 | 4 | 3 | 1 | 4 | 5 | 2.80 | 4.33 | 3.25 | **3.40** | **3.33** | Open-source reference Aptos wallet (Aptos Labs), tx simulation, single-ecosystem, free. |
| **Tonkeeper** | 5 | 2 | 1 | 3 | 3 | 5 | 4 | 4 | 3 | 1 | 5 | 5 | 2.80 | 4.33 | 3.50 | **3.44** | **3.46** | Open-source flagship TON wallet, supports Tonkeeper Signer (offline phone air-gap option), single-ecosystem, free. |
| **Eternl / Lace / Yoroi** | 4 | 2 | 1 | 3 | 4 | 5 | 4 | 5 | 3 | 1 | 4 | 5 | 2.80 | 4.67 | 3.25 | **3.52** | **3.40** | Cardano ecosystem wallets (Lace/Yoroi open-source, Eternl closed); strong HW wallet pairing & staking support, free. |
| **Leather / Xverse / UniSat** | 4 | 2 | 1 | 3 | 3 | 4 | 3 | 4 | 3 | 2 | 4 | 5 | 2.60 | 3.67 | 3.50 | **3.11** | **3.26** | Bitcoin Ordinals/Runes/Stacks wallets (Leather open-source, Xverse/UniSat partial/closed); UTXO-protection against accidentally spending inscriptions, free. |

---

### Category S3: Bitcoin-Focused Desktop & Mobile Software Wallets

| Wallet | A1 | A2 | A3 | A4 | A5 | B1 | B2 | B3 | C1 | C2 | C3 | C4 | Pillar A | Pillar B | Pillar C | **Vault** | **Burner** | Key Factual Evidence / Notes |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Sparrow Wallet** | 5 | 2 | 2 | 5 | 5 | 5 | 4 | 5 | 5 | 1 | 4 | 5 | 3.80 | 4.67 | 3.75 | **4.10** | **3.95** | Gold-standard open-source Bitcoin desktop coordinator; reproducible builds, full PSBT/multisig/UTXO control, custom node + Tor, pairs with virtually every HW wallet (A3=2 for watch-only/PSBT workflow), free. |
| **Bitcoin Core** | 5 | 2 | 1 | 4 | 4 | 5 | 5 | 5 | 5 | 1 | 2 | 5 | 3.20 | 5.00 | 3.25 | **3.84** | **3.59** | Reference full validating node & wallet; highest verification/privacy assurance, high disk/UX overhead, free. |
| **Electrum** | 5 | 2 | 2 | 4 | 5 | 4 | 4 | 5 | 5 | 1 | 3 | 5 | 3.60 | 4.33 | 3.50 | **3.84** | **3.70** | Open-source veteran Bitcoin SPV wallet, PSBT/multisig/HW support, Tor/custom server; past phishing-update UX issue (fixed years ago), free. |
| **Specter Desktop** | 5 | 2 | 2 | 4 | 5 | 5 | 3 | 5 | 5 | 1 | 3 | 5 | 3.60 | 4.33 | 3.50 | **3.84** | **3.70** | Open-source Bitcoin Core multisig coordinator for hardware wallets, privacy-first, free. |
| **Nunchuk** | 5 | 2 | 2 | 4 | 5 | 5 | 4 | 5 | 4 | 1 | 4 | 5 | 3.60 | 4.67 | 3.50 | **3.96** | **3.76** | Open-source Bitcoin multisig & inheritance coordinator, strong TapSigner/Coldcard/air-gap support, free base tier. |
| **BlueWallet** | 5 | 2 | 2 | 4 | 5 | 5 | 4 | 5 | 4 | 1 | 5 | 5 | 3.60 | 4.67 | 3.75 | **4.00** | **3.89** | Open-source mobile Bitcoin wallet with watch-only vaults, PSBT/QR HW pairing, and Lightning support, free. |
| **Wasabi Wallet** | 5 | 2 | 1 | 4 | 4 | 4 | 4 | 5 | 5 | 1 | 3 | 5 | 3.20 | 4.33 | 3.50 | **3.64** | **3.58** | Open-source Bitcoin privacy wallet (Tor by default, coin control, CoinJoin architecture), free. |
| **Phoenix / Breez / Zeus** | 5 | 2 | 1 | 3 | 4 | 5 | 4 | 4 | 4 | 1 | 5 | 5 | 3.00 | 4.33 | 3.75 | **3.58** | **3.64** | Open-source self-custodial Bitcoin Lightning mobile wallets; instant low-fee daily spending, hot key required for Lightning channels, free. |

---

### Category S4: Multi-Asset Desktop & Privacy Software Wallets

| Wallet | A1 | A2 | A3 | A4 | A5 | B1 | B2 | B3 | C1 | C2 | C3 | C4 | Pillar A | Pillar B | Pillar C | **Vault** | **Burner** | Key Factual Evidence / Notes |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Cake Wallet** | 5 | 2 | 1 | 3 | 4 | 5 | 4 | 5 | 5 | 3 | 4 | 5 | 3.00 | 4.67 | 4.25 | **3.77** | **3.96** | Fully open-source privacy-focused mobile/desktop wallet (Monero, BTC, LTC, EVM), Tor/custom node support, HW pairing, free. |
| **Feather Wallet** | 5 | 2 | 1 | 4 | 4 | 5 | 4 | 5 | 5 | 1 | 4 | 5 | 3.20 | 4.67 | 3.75 | **3.80** | **3.77** | Fully open-source Monero desktop wallet (Electrum-style), reproducible builds, Tor routing, Ledger/Trezor pairing, free. |
| **Exodus** | 1 | 2 | 1 | 3 | 3 | 4 | 2 | 4 | 2 | 5 | 5 | 5 | 2.00 | 3.33 | 4.25 | **2.80** | **3.39** | Closed-source multi-asset wallet with slick beginner UX and Trezor integration; no full public audits, closed code prevents verification, free. |
| **Atomic Wallet** | 1 | 2 | 1 | 2 | 3 | 1 | 1 | 4 | 2 | 5 | 4 | 5 | 1.80 | 2.00 | 4.00 | **2.20** | **2.94** | Closed-source multi-asset wallet; docked heavily on B1/B2 for June 2023 catastrophic exploit (>$100M stolen from users with opaque root-cause disclosure), free. |

---

### Category S5: Smart Contract & Multisig Wallets (Account Abstraction)

| Wallet | A1 | A2 | A3 | A4 | A5 | B1 | B2 | B3 | C1 | C2 | C3 | C4 | Pillar A | Pillar B | Pillar C | **Vault** | **Burner** | Key Factual Evidence / Notes |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Safe (Gnosis Safe)** | 5 | 4 | 2 | 4 | 5 | 4 | 5 | 5 | 3 | 4 | 3 | 5 | 4.00 | 4.67 | 3.75 | **4.20** | **4.01** | Open-source, formally verified EVM M-of-N multisig standard securing tens of billions; A2=4 when backed by multiple HW signers; B1=4 noting UI-targeted supply-chain risk (e.g., 2025 Bybit Safe{Wallet} UI exploit—contracts themselves remained intact), free (gas only). |
| **Squads** | 5 | 4 | 2 | 4 | 5 | 5 | 5 | 4 | 3 | 2 | 4 | 5 | 4.00 | 4.67 | 3.50 | **4.16** | **3.88** | Open-source, formally audited Solana M-of-N multisig standard (v4), strong treasury & spending-limit controls, free (gas only). |
| **Argent** | 5 | 3 | 1 | 4 | 4 | 5 | 5 | 4 | 3 | 2 | 5 | 5 | 3.40 | 4.67 | 3.75 | **3.90** | **3.83** | Open-source smart contract wallet (Starknet / EVM) with guardian social recovery, daily limits, and strong audits, free. |
| **Ambire Wallet** | 5 | 3 | 1 | 4 | 4 | 5 | 4 | 4 | 3 | 4 | 4 | 5 | 3.40 | 4.33 | 4.00 | **3.82** | **3.89** | Open-source EVM smart contract account + EOA hybrid with tx simulation, gas abstraction, and HW signer pairing, free. |

---

### Category S6: MPC / Seedless Software Wallets

| Wallet | A1 | A2 | A3 | A4 | A5 | B1 | B2 | B3 | C1 | C2 | C3 | C4 | Pillar A | Pillar B | Pillar C | **Vault** | **Burner** | Key Factual Evidence / Notes |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Zengo** | 3 | 3 | 1 | 4 | 3 | 5 | 5 | 3 | 2 | 4 | 5 | 4 | 2.80 | 4.33 | 3.75 | **3.48** | **3.58** | Open-source MPC cryptography library (app closed), 2-party threshold signatures eliminate seed-phrase phishing; strong audit/clean hack record; B3=3 due to server co-signing dependency (mitigated via Chill Storage escrow), freemium. |

---

### Category S7: Institutional / Enterprise Custody & MPC (Reference Only)

| Platform | A1 | A2 | A3 | A4 | A5 | B1 | B2 | B3 | C1 | C2 | C3 | C4 | Pillar A | Pillar B | Pillar C | **Vault** | **Burner** | Key Factual Evidence / Notes |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Fireblocks** | 1 | 5 | 2 | 4 | 4 | 4 | 5 | 2 | 2 | 5 | 4 | 1 | 3.20 | 3.67 | 3.00 | **3.33** | **3.19** | Closed-source MPC-CMP + SGX enclaves, enterprise policy engine, SOC2/ISO audited; high vendor lock-in & enterprise pricing (C4=1). |
| **Fordefi** | 1 | 5 | 2 | 5 | 4 | 5 | 5 | 2 | 2 | 5 | 4 | 1 | 3.40 | 4.00 | 3.00 | **3.55** | **3.32** | Closed-source institutional MPC with strong DeFi tx simulation & policy engine; enterprise pricing/lock-in. |
| **Copper (ClearLoop)** | 1 | 5 | 2 | 3 | 4 | 5 | 5 | 2 | 2 | 4 | 3 | 1 | 3.00 | 4.00 | 2.50 | **3.28** | **2.95** | Institutional MPC & off-exchange settlement network; closed-source, regulated enterprise model. |
| **Anchorage Digital** | 1 | 5 | 3 | 3 | 4 | 5 | 5 | 1 | 1 | 4 | 3 | 1 | 3.20 | 3.67 | 2.25 | **3.22** | **2.82** | Federally chartered US crypto bank (qualified custodian), HSM + biometric quorum; full custodial model (not self-custody). |
