# Crypto Wallet Security Analysis Project

> **Current Phase:** Phase 3 Complete — Synthesis, Quadrants, Threat Model & Recommended Stacks  
> **Next Step:** Targeted factual deep-dives (CVEs, audit reports, live pricing) on shortlisted candidates.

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
