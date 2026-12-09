# Crypto Wallet Security Analysis Project

> **Live Interactive Visual Lab:** https://riyashdeenr.github.io/crypto-wallet/ *(or open `index.html` directly in any browser — 100% offline-capable, zero dependencies)*  
> **Current Phase:** Phase 3 Complete — Synthesis, Quadrants, Threat Model & Recommended Stacks  
> **Next Step:** Targeted factual deep-dives (CVEs, audit reports, live pricing) on shortlisted candidates.

---

## Methodology: Contextual Security Evaluation (MCDA)

This project is a **Threat-Informed Contextual Security Scorecard** built on **Multi-Criteria Decision Analysis (MCDA)**—the same **Base vs. Environmental** prioritization model used in **CVSS** and OT/ICS Risk-Based Vulnerability Management (RBVM):

* **Base Layer (12 Factual Criteria, `A1–C4`):** Objective, inherent properties of each wallet scored `1–5` (e.g., open-source status, Secure Element isolation, air-gap transport, clear signing, historical incidents).
* **Environmental / Stakeholder Layer (Role Weights & `0x–3x` Multipliers):** Because no single score fits every user, the lab re-weights those same factual Base scores against your specific context—**Cold Vault** vs. **Daily Burner**, plus optional `0x–3x` sub-criterion multipliers (e.g., Bitcoin-Only Purist vs. DeFi Power User).
* **Non-Compensatory Vault Security Gate (`≤ 3.00` Cap):** In risk engineering, strong UX or free open-source software cannot compensate for missing hardware key isolation. Therefore, any standalone wallet with **`A2 (Key Isolation) ≤ 2`** (hot software keys stored in general OS/browser memory) is **capped at `3.00` for standalone Cold Vault scoring** (marked with a `Cap` badge). Its full **Burner Score** is unaffected, and pairing it with a Hardware Signer in **Tab 4 (Paired-Stack Simulator)** shows the combined 2-wallet strength.
* **Framework Alignment & Verification:** Criteria and attack vectors are mapped to **WalletScrutiny**, **Common Criteria (ISO/IEC 15408)**, **CCSS**, **NIST SP 800-57**, **EIP-712/ERC-7730**, and **MITRE ATT&CK** (`T1566`, `T1555`, `T1195`, `T1200`). **17 flagship wallets** are live-verified as of **Dec 2026** (`✓ Verified` badge); maintainers can manually toggle `verified: true` in `BASELINE_WALLETS` inside `index.html` as additional entries are audited.

*(Note: This is a structured comparative evaluation scorecard rather than a formal STRIDE/DFD threat model for a single system.)*

---

## How to Use the Interactive Visual Lab (`index.html`)

The dashboard is a **zero-backend, client-side security lab**. Any visitor can customize scores, weights, prices, notes, or add new wallets—changes stay private in your own browser (`localStorage`) and never affect anyone else.

### 1. Navigating the 6 Tabs
| Tab | What You Can Do |
| :--- | :--- |
| **1. Individual Radar & Live Editor** | Select any wallet to inspect its **12-axis Radar Plot**, overlay a second wallet for head-to-head comparison, toggle **Weight-Scaled Radar**, and drag any criterion slider (`1–5`) or edit its price/notes to update all charts live. |
| **2. Scatter & Quadrant Plots** | Explore **Quadrant 1** (*Security & Trust vs. Usability*), **Quadrant 2** (*Vault Fitness vs. Burner Fitness*), and a **Custom Scatter Explorer** (plot any metric vs. any metric). Hover any dot for details, or **click a dot** to jump straight to its Radar editor. |
| **3. Benchmarks & Heatmap** | Compare architectural classes (`H1–S7`) with the **Category Min–Max Range & Average Chart**, and scan the color-coded **12-Criterion Risk Heatmap** to spot red flags (`1–2`) at a glance. |
| **4. Threat Model, Stack & Price** | Simulate a 2-wallet **Hardware Vault + Software Burner** combo on a combined radar, check the **Price-to-Security Efficiency Plot** (Hardware USD vs. Vault Score), and inspect the **6-Vector Attack Coverage Matrix**. |
| **5. Full Scored Table** | Search, filter (Hardware/Software/Category), and sort all 65+ wallets by Vault Score, Burner Score, or individual Pillars. |
| **6. Dynamic Weights & Rubric** | Apply 1-click threat-model presets (**Balanced Default**, **Bitcoin-Only Purist**, **DeFi Clear-Signing**), tune **Vault/Burner Pillar weights**, or open the **Advanced 12 Sub-Criterion Multipliers (`0x` Ignore → `3x` Critical)** drawer. |

### 2. Customizing, Saving & Sharing
* **Auto-Saved Diffs:** Only your changes (diffs from the official baseline) are saved in `localStorage`. If the official baseline is updated later, you automatically receive the latest baseline for every wallet you haven't manually edited.
* **`+ Add Wallet`:** Add any new Hardware or Software wallet—it immediately joins every chart, dropdown, heatmap, threat matrix, and price plot.
* **`Copy Share Link`:** Encodes your custom weights, edits, and custom wallets into a compact `#cfg=...` URL hash. Anyone opening your link previews your exact configuration and can choose **Save to My Browser** or **Return to Official Baseline**.
* **`Export JSON` / `Import JSON`:** Download your custom configuration to disk or load a previously saved JSON file.
* **`Reset Baseline`:** Click **Reset Baseline** (or clear browser site data) at any time to restore the official default scores and weights.

### 3. How Scoring, Pillar Weights & Multipliers Work (With Examples)

Every wallet's **factual score stays on a `1–5` scale** across all 12 criteria. Instead of forcing you to edit factual scores to match your preferences, you adjust **Pillar Weights** and **Sub-Criterion Multipliers (`0x`, `0.5x`, `1x`, `2x`, `3x`)**—and the math automatically normalizes back to a `1.00–5.00` scale.

#### Example 1: Sub-Criterion Multipliers — Coldcard's Pillar C (Bitcoin-Only Purist)
Coldcard's factual `1–5` scores in Pillar C are:
`C1 Privacy = 5` · `C2 Ecosystem Scope = 1` *(Bitcoin-only)* · `C3 UX = 3` · `C4 Cost/Attest = 4`

* **Default (`1x` on all four criteria):**
  ```text
  (5×1 + 1×1 + 3×1 + 4×1) / (1 + 1 + 1 + 1) = 13 / 4 = 3.25
  ```
* **Bitcoin-Only Purist (`C2 Scope = 0x Ignore`, `C1 Privacy = 2x High`, others `1x`):**
  ```text
  (5×2 + 1×0 + 3×1 + 4×1) / (2 + 0 + 1 + 1) = 17 / 4 = 4.25
  ```
Coldcard's factual `1/5` multi-chain score stays honest, while its Pillar C score jumps from **3.25 → 4.25** to reflect that a Bitcoin-only user doesn't care about altcoin support.

#### Example 2: Sub-Criterion Multipliers — DeFi Power User (Pillar A)
Suppose you interact with complex EVM smart contracts daily: you are terrified of **Blind Signing (`A4`)**, but comfortable with a **USB-C connection (`A3`)**.
* In Tab 6 (**Advanced Multipliers**), set **`A4 Clear Signing = 3x (Critical)`** and **`A3 Air-Gap = 0.5x (Low)`**.
* Immediately, wallets with strong transaction decoding/simulation (**GridPlus Lattice1**, **Rabby Wallet**, **Keystone 3 Pro**) rise in your rankings, while screenless NFC cards (`A4 = 1`) drop sharply—without altering any underlying factual scores.

#### Example 3: Why One Wallet Gets Two Scores (Vault vs. Burner) + The Security Gate
* **Vault Profile (Cold Storage):** `50% Pillar A (Security) + 35% Pillar B (Trust) + 15% Pillar C (Ops/UX)` — with a **non-compensatory `3.00` cap** if `A2 (Key Isolation) ≤ 2`.
* **Burner Profile (Active Daily):** `30% Pillar A (Security) + 20% Pillar B (Trust) + 50% Pillar C (Ops/UX)`.
* As a result, an open-source hardware signer like **BitBox02** or **Foundation Passport** scores **4.55 / 4.58 Vault**, while an EVM browser wallet like **Rabby** is capped at **3.00 (Cap) standalone Vault** yet leads software wallets at **4.02 Burner**—highlighting why pairing **1 Hardware Vault + 1 Software Burner** (testable in **Tab 4**) beats trying to force one wallet to do both jobs.

---

## Project Roadmap

| Phase | Scope | Status |
| :--- | :--- | :--- |
| **Phase 1: Inventory & Framework** | Catalog known hardware & software wallets, establish categories, and define the evaluation matrix & scoring rubric. | **Complete** |
| **Phase 2: Evidence & Scoring** | Populate the matrix with verifiable facts, incident history, audit status, and weighted scores per wallet. | **Complete** |
| **Phase 3: Synthesis & Quadrants** | Plot interactive quadrants, scatter/radar/heatmap/threat-model visuals, and publish Vault + Burner stack conclusions. | **Complete** |

---

## Project Files

- [01-wallet-catalog.md](./01-wallet-catalog.md) — Categorized inventory of known Hardware and Software wallets (factual baseline).
- [02-evaluation-matrix.md](./02-evaluation-matrix.md) — Evaluation dimensions, sub-criteria, measurement scales, and weighting profiles.
- [03-phase2-scoring.md](./03-phase2-scoring.md) — Full Phase 2 scoring matrix (12 criteria, Pillar A/B/C, Vault & Burner weighted scores, and factual evidence notes for all 65 wallets).
- [04-phase3-conclusions.md](./04-phase3-conclusions.md) — Phase 3 synthesis, quadrant takeaways, threat-model defenses, and recommended Vault + Burner stacks by user profile.
- [index.html](./index.html) — Interactive vanilla JS visual lab (Live Radar & Editor, Quadrant & Scatter Explorer, Category Benchmarks, Risk Heatmap, Attack-Vector Matrix, Paired-Stack Simulator, and Price-to-Security Plot).

---

## Scope & Definitions

- **Hardware Wallet (Cold / Dedicated Signer):** Physical device designed to generate and store private keys in an isolated environment and sign transactions offline.
- **Software Wallet (Hot / Interface):** Application (browser extension, mobile app, desktop client, or smart contract interface) running on a general-purpose connected device.
- **Vault vs. Burner Context:** This study evaluates wallets with the dual-role model in mind—long-term cold storage (**Vault**) vs. active daily interaction (**Burner**)—without pre-judging which specific products win either role.
