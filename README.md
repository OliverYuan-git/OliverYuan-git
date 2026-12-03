# Hi, I'm Xianyu (Oliver) Yuan 👋

M.S. in Security Informatics, **Johns Hopkins University** (ISI, Dec 2026) · B.S. in Computer Science, **Case Western Reserve University** (2025)

I want to make AI and decentralized systems trustworthy by turning their security, privacy and accountability requirements into guarantees that can be checked, while keeping those systems practical.

🎓 Applying to CS PhD programs for Fall 2027.

## Research 🔬

### ⛓️ Blockchain Security: Transaction Ordering and MEV
- **Ordering auctions on Arbitrum TimeBoost**: I reconcile the public bid archive with on-chain settlement. Read on its own, the archive misstates sales, revenue and bidding structure. I also look at how far in-protocol fixes can go. (with Qinan Sun; advised by Prof. Matthew Green)
- **MEV detection on Layer 2**: which L1 detection heuristics still work on rollups. Cyclic-arbitrage detection carries over. Sandwich detection fails structurally under private mempools and FCFS sequencing.

### 🤖 AI Security: LLMs in High-Stakes Decisions
When an LLM's output drives a real decision, I want to know where it fails, how to contain the failure, and how to check it honestly. In my view the LLM should reason inside hard boundaries and should not have the final say. Its claims should be checked against ground truth, not against another model's opinion.

**NQ100 Market-Analysis System** (built solo, running live) puts these ideas into practice:
- **Containment architecture**: a deterministic Python engine does all quantitative work (key levels, market structure, anomaly signals). The LLM only does structured reasoning through a multi-round prompt chain, and hard-coded overrides enforce every safety-critical constraint.
- **Failure-driven iteration**: 4+ major versions, each one prompted by failures found in live evaluation.
- **Honest evaluation**: claims are tested against realized forward prices with day-clustered bootstrap and permutation tests (Westfall–Young maxT). LLM judges are only an independent cross-check, never ground truth. One finding: the classifier's *state* calls carry real signal but its *direction* calls do not, so I demoted the direction layer instead of tuning it.

### 📰 LLMs as Measurement Instruments
I use LLMs to turn news into structured, auditable signals and test how those signals move markets. One example is a trade-policy shock index built from 90k+ headlines, with a human-audit protocol. (with Prof. Wenwen Zhang, Sun Yat-sen University)

## Papers 📄
- **Bids Are Not Outcomes: Revenue and Concentration in TimeBoost Express-Lane Auctions.** X. Yuan, Q. Sun. *Manuscript, preprint forthcoming.*
- **Trade-policy shocks and oil volatility (TPSI).** W. Zhang, X. Yuan, et al. *Under review.*
- **MEV detection under shifting L2 infrastructure.** X. Yuan, K. Du, Q. Sun. *Manuscript.*

## Tech Stack 💻

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![Ethereum](https://img.shields.io/badge/Ethereum-3C3C3D?style=for-the-badge&logo=ethereum&logoColor=white)
![Dune](https://img.shields.io/badge/Dune_Analytics-F4603E?style=for-the-badge&logoColor=white)

## Connect 📫

Open to research conversations and collaborations.

[![Email](https://img.shields.io/badge/Email-0078D4?style=for-the-badge&logo=microsoftoutlook&logoColor=white)](mailto:ooliveryuan@outlook.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/OliverYuan-git)
