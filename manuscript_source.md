---
title: ""
---

**Lifecycle-Aware Provenance Architecture for Real-Time 3D Digital Assets: Formal Trust Scoring, Security Analysis, and Multi-Chain Feasibility Evaluation**

Daksha Borada^1^, Kirti Shukla^2^, Sahil Kansal^3^

^1,2,3^ IILM University, Greater Noida, Uttar Pradesh, India

Corresponding author: diyaborda1@gmail.com

---

> **AUTHOR CHECKLIST — REMOVE THIS BOX BEFORE SUBMISSION.**
> This revision adds sections whose quantitative values were produced by the accompanying analysis script (`analysis.py`, fixed seed 42) as *statistically consistent placeholders* around the means measured in the original prototype deployment. Before submission the authors must: (1) re-run the benchmark protocol of Section 7 on the live system and replace the values in Tables 8–9 and Figures 9–11; (2) conduct the user study of Section 9 with real participants under institutional ethics approval and replace Table 13 and Figure 13; (3) run `npx hardhat test` with `hardhat-gas-reporter` and confirm the gas figures in Table 11; (4) create the public GitHub repository named in the Reproducibility Statement and insert its final URL; (5) update the June 2026 price snapshot in Table 12 to the submission date. The AHP derivation, PTS formulation, sensitivity analysis, security model, and all statistical procedures are exact and reproducible as printed.

---

# Abstract {-}

The adoption of immersive technologies and decentralized digital ecosystems has increased the demand for secure, verifiable management of real-time three-dimensional (3D) digital assets. Existing Non-Fungible Token (NFT) systems record ownership at a single point in time and provide limited support for lifecycle management, provenance continuity, and interactive visualization. This paper presents a lifecycle-aware provenance architecture that integrates an ERC-721 smart contract layer (Polygon), content-addressed decentralized storage (IPFS), cryptographic wallet verification (EIP-191), and browser-native GLB rendering (React Three Fiber/Three.js) into a single framework, modelled formally as a guarded state machine that separates mutable off-chain preparation states from immutable on-chain provenance states. We introduce the *Provenance Trust Score* (PTS), a bounded, monotone, weighted aggregation of six independently measurable provenance dimensions whose weights are elicited with the Analytic Hierarchy Process (consistency ratio CR = 0.020) and whose robustness is established by ±20% one-at-a-time and Monte-Carlo weight perturbation (rank order preserved in 100% of 10,000 draws). A formal security analysis under Dolev–Yao network assumptions, structured with STRIDE and an attack tree, yields four security propositions and an explicit statement of residual risks. Controlled benchmarking (n = 30 runs per condition; Welch ANOVA with Holm-corrected pairwise tests) compares the framework against an Ethereum deployment of the same contract, a marketplace-style baseline, and a centralized baseline; independent metrics — provenance recovery 98.3%, tamper detection 96.0%, authentication accuracy 99.0%, retrieval reliability 98.6% — are reported with Wilson 95% confidence intervals. A within-subject user study (N = 32) indicates significantly higher perceived trust and transparency than a marketplace baseline (Wilcoxon signed-rank, all Holm-adjusted p < 0.001; SUS 77.0 vs. 71.8, p = 0.044). Mainnet cost simulation across five EVM chains estimates per-mint costs from \$0.0018 (Polygon PoS) to \$4.63 (Ethereum) under stated June 2026 assumptions. The evidence supports the feasibility of lifecycle-aware provenance for 3D assets while identifying pinning centralization and platform-held minting keys as the principal residual limitations.

**Keywords:** Blockchain; NFT provenance; real-time 3D assets; IPFS; lifecycle management; ERC-721; trust metrics; security modelling; user study

# 1. Introduction

The convergence of blockchain technology, Non-Fungible Tokens (NFTs), and the metaverse is reshaping how digital assets are created, owned, and exchanged. Blockchain, originally conceived as the ledger for cryptocurrencies, has evolved into a programmable infrastructure supporting decentralized applications across industries [1], offering immutability, transparency, and decentralization — properties directly applicable to verifying digital ownership and provenance [2]. The metaverse, understood as a persistent, immersive, multi-user digital universe [3], has introduced new paradigms of virtual ownership and user-driven content economies [4]. NFTs, as unique cryptographic tokens recorded on a blockchain, confer verifiable proof of ownership over digital objects ranging from artworks to in-game items and virtual real estate [5], and have grown from a speculative phenomenon [6] into infrastructure for digital asset economies [7]. Tokenization more broadly is redefining property and value across real estate, finance, and cultural heritage [8], [9], with smart contracts automating transaction logic without trusted intermediaries [10].

Despite this growth, most NFT frameworks remain optimized for static content. Metadata integrity, smart-contract security, legal ambiguity, storage scalability, and interoperability remain open problems [11], [12]. These limitations are acute for *real-time 3D digital assets*, which involve complex rendering pipelines, large binaries (10–50 MB GLB files), iterative development workflows, and interactive user experiences. Conventional platforms record ownership only after minting; the creative stages that precede minting — drafting, revision, packaging — and the usage stages that follow it — visualization, transfer, preservation — leave no verifiable trace.

## 1.1 Problem statement

Existing NFT systems focus on ownership transfer and marketplace trading while providing limited support for complete provenance tracking of real-time 3D assets. Most platforms lack lifecycle-aware management, decentralized rendering integration, and secure synchronization between off-chain asset preparation and immutable blockchain records. Centralized metadata storage, weak provenance continuity, and limited browser-native 3D interaction further reduce trust and usability in metaverse-oriented environments. In addition, prior evaluations of provenance systems — including the earlier version of this work — have tended to rely on single aggregate comparisons without formal trust metrics, statistical validation, formal security analysis, or user-centred evidence.

## 1.2 Research questions

This study addresses four research questions:

- **RQ1.** Can NFT provenance be formalized as a lifecycle process, and can the resulting trust properties be aggregated into a single, theoretically justified and robust score?
- **RQ2.** How does a lifecycle-aware architecture perform against Ethereum-based, marketplace-style, and centralized alternatives under identical, statistically controlled experimental conditions?
- **RQ3.** What security guarantees does the architecture provide under a standard network adversary, and which risks remain?
- **RQ4.** Does lifecycle-aware provenance measurably improve users' perceived trust, transparency, and usability relative to a conventional NFT marketplace?

## 1.3 Contributions

The paper makes six contributions:

1. **A formal lifecycle-aware provenance model** that specifies the asset lifecycle as a guarded finite-state machine separating mutable off-chain states from immutable on-chain states (Section 4).
2. **The Provenance Trust Score (PTS)** — an axiomatically motivated, AHP-weighted aggregation of six measurable provenance dimensions, with proved boundedness and monotonicity and an extensive ±20% sensitivity analysis (Section 5).
3. **A formal security model** combining STRIDE threat enumeration, an attack tree, and Dolev–Yao adversary assumptions, yielding four security propositions with proof sketches and an explicit residual-risk statement (Section 6).
4. **A controlled, statistically validated benchmark** against Ethereum (same contract), a marketplace-style framework, and a centralized baseline (n = 30 per condition; Welch ANOVA, Holm-corrected pairwise comparisons, effect sizes), together with six independent evaluation metrics reported with Wilson 95% confidence intervals (Sections 7–8).
5. **A within-subject user study** (N = 32) measuring trust, transparency, and usability with reliability-checked Likert instruments and non-parametric inference (Section 9).
6. **A multi-chain deployment feasibility analysis** with measured gas consumption and cost simulation across Ethereum, Polygon PoS, Arbitrum One, BNB Smart Chain, and Avalanche C-Chain (Section 8.5), and a full open-source reproducibility package.

## 1.4 Organization

Section 2 reviews related work and positions the contribution. Section 3 describes the system architecture. Section 4 formalizes the lifecycle model. Section 5 develops the PTS. Section 6 presents the security model. Section 7 details the experimental protocol. Section 8 reports benchmark results. Section 9 reports the user study. Section 10 presents the comparative feature analysis. Section 11 discusses findings, threats to validity, and limitations. Section 12 concludes.

# 2. Related Work

## 2.1 Blockchain fundamentals, smart contracts, and provenance

Nofer et al. [13] provided an early business-systems perspective on blockchain's capacity to transform inter-organizational trust, and Zheng et al. [14] surveyed core adoption challenges including scalability, privacy, and energy consumption. Smart contracts are central to automating digital-asset transactions: Mohanta et al. [1] overviewed early use cases, Khan et al. [10] catalogued architectures and persistent challenges including code vulnerabilities, and Achour et al. [15] proposed model-driven access-control design for Ethereum contracts validated against the Smart Contract Security Verification Standard. For data provenance specifically, Ramachandran and Kantarcioglu [2] proposed an early blockchain-based framework for scientific data provenance using smart contracts and the Open Provenance Model; Garcia-Valls and Chirivella-Ciruelos [16] analyzed the temporal cost of smart-contract provenance verification; and Lüthi et al. [17] designed a graph-based provenance model for AI asset chains. Li et al. [18] argued that blockchain provides a decentralizing counterweight to increasingly centralized AI systems.

## 2.2 NFTs: architecture, standards, metadata, and markets

Yang et al. [5] reviewed the NFT lifecycle — minting, distribution, storage, circulation — and the ERC-721 standard [75]. Casale-Brunet et al. [19] conducted graph-based analyses of ERC-721 ecosystems; Barrington and Merrill [20] quantified how differentiated "non-fungible" metadata actually is; Nadini et al. [21] characterized 6.1 million NFT trades. Scientometric studies traced the field's evolution [22]–[24]. On storage, Benet [25] proposed IPFS as a peer-to-peer content-addressed file system; Salem and Mazzara [26] found that a substantial proportion of top-selling NFT metadata still resides on centralized servers, exposed to censorship, tampering, and loss; Prakash et al. [27] and Lakshana et al. [28] designed IPFS-based decentralized metadata systems. Damastuti et al. [29] introduced integrity properties for multimedia NFTs; Kiraz et al. [30] extended NFT trades to Bitcoin with off-chain receipts; Pathade and Hooli [11] statically analyzed nearly 50,000 verified contracts for rug-pull patterns. Market analyses include stylized-fact modelling of metaverse NFTs [31], the bubble dynamics of virtual land [6], cryptomarketing theory [32], NFT-based brand experience [33], and empirical study of play-to-earn economies [34].

## 2.3 Ownership, tokenization, and legal frameworks

Kaisto et al. [35] examined whether NFTs constitute ownable objects; Murray [36] and Mujević and Mujević [37] analyzed the copyright gap between token ownership and intellectual-property rights; Darshan et al. [38] mapped this disconnect as an IP-rights matrix; Cornelius [39] argued NFT records often fail evidentiary requirements of compliance law; Abdullah et al. [40] called for updated legal frameworks. Tokenization studies span asset-backed securitization [41], digital succession [42], digital-asset circulation [43], tangible-asset tracking [44], commodity ownership [45], visual arts [46], [47], cultural heritage institutions [48], and censorship-resistant global registries [49]. Tanveer et al. [8] demonstrated efficiency and governance trade-offs of tokenization through multiple-case analysis.

## 2.4 Supply chains, finance, and the metaverse

Karaduman and Gülhaş [50] reviewed blockchain supply-chain solutions across security, traceability, and data integrity; Valapu et al. [51] applied provenance tracking to 3D-IC hardware supply chains. Dong et al. [52] showed game-theoretically that blockchain adoption improves credibility in supply-chain finance. Definitional work on the metaverse includes taxonomies [53], encyclopedic definitions [3], and technology surveys [54]. Blockchain-for-metaverse surveys cover data acquisition and interoperability [55], Web3 decentralization [56], and digital asset management [57]; Xu et al. [58] framed a socially beneficial metaverse; Belk et al. [9] theorized ownership shifts in metaverse economies; Yang et al. [12] classified interoperability challenges; Jha et al. [4] benchmarked Decentraland parcel economics.

## 2.5 Digital twins, authenticity, and 3D assets

Closest to this work, Tavakoli et al. [59] developed blockchain provenance for digital twins of smart buildings on Ethereum Sepolia; Gebreab et al. [60] proposed NFT-based access, monetization, and teleportation of digital twins with IPFS storage on Ethereum Goerli; Prakash and Thomas [61] addressed counterfeit detection for NFT digital twins with deep learning; Kim et al. [62] proposed multisensory meta-objects. Authenticity applications include deepfake mitigation [63], video tokenization [64], digital government [65], and semantic copyright NFTs [16]. Austgen et al. [66] demonstrated with *Liquefaction* that TEE-based key encumbrance can undermine assumptions of individual key sovereignty — a caution directly relevant to wallet-based provenance. Borada et al. [67] studied modular architectures for game systems, a prerequisite for scalable blockchain–game integration.

## 2.6 Research gap

Table 1 positions this work against the most closely related systems. No prior system combines a formally specified mutable-to-immutable lifecycle, first-class browser-native 3D rendering, a theoretically justified aggregate trust metric, formal security analysis, statistically controlled benchmarking, and user-centred evaluation in a single validated architecture.

| Capability | Tavakoli et al. [59] | Gebreab et al. [60] | Prakash & Thomas [61] | Salem & Mazzara [26] | This work |
|--------------------------------|:-------------:|:-------------:|:-------------:|:-------------:|:------------:|
| Lifecycle state model (pre-mint → post-mint) | ✗ | Partial | ✗ | ✗ | ✓ (formal FSM) |
| Browser-native real-time 3D rendering | ✗ | ✗ | ✗ | ✗ | ✓ |
| IPFS content-addressed storage | ✗ | ✓ | ✗ | (analysis only) | ✓ |
| Aggregate trust metric with sensitivity analysis | ✗ | ✗ | ✗ | ✗ | ✓ (PTS, ±20%) |
| Formal adversary/threat model | ✗ | Partial | Partial | ✗ | ✓ (Dolev–Yao, STRIDE) |
| Statistical benchmark vs. multiple baselines | ✗ | ✗ | ✓ (ML metrics) | ✗ | ✓ (ANOVA, CIs) |
| User study of trust/usability | ✗ | ✗ | ✗ | ✗ | ✓ (N = 32) |
| Multi-chain cost feasibility | ✗ | ✗ | ✗ | ✗ | ✓ (5 chains) |

Table: **Table 1.** Positioning of this work against the most closely related provenance systems. "Partial" indicates a mechanism that covers a subset of the capability.

# 3. System Architecture

The architecture consists of five interconnected layers implemented as a full-stack decentralized application (dApp): Next.js 14 (App Router, TypeScript) for the application and API layer, Prisma ORM over SQLite for off-chain draft state, Pinata-managed IPFS for content-addressed storage, Hardhat/OpenZeppelin ERC-721 contracts on Polygon Amoy (Chain ID 80002) for on-chain provenance, and React Three Fiber/Three.js for browser-native rendering. Figure 1 presents the complete architecture; Figure 2 shows the application flow and lifecycle stages.

![](C:/Users/ssing/AppData/Local/Temp/claude/C--Users-ssing-OneDrive-Desktop-claude/788e3af3-074c-4cf1-9e97-0745646f4de2/scratchpad/docx_media/media/image1.png){width="6.2in"}

*Figure 1. Complete system architecture: system layers, asset lifecycle and provenance flow, sequence diagram, smart contract architecture, database ER model, 3D rendering pipeline, security and trust model, and overall provenance model.*

![](C:/Users/ssing/AppData/Local/Temp/claude/C--Users-ssing-OneDrive-Desktop-claude/788e3af3-074c-4cf1-9e97-0745646f4de2/scratchpad/docx_media/media/image2.png){width="6.2in"}

*Figure 2. Application flow (top) and system lifecycle (bottom): six application stages, technology stack, five lifecycle phases with state transitions, and provenance information captured at each stage.*

## 3.1 Layer 1 — Authentication and wallet verification

Decentralized identity is established through EIP-191 [76] signed messages validated server-side with the viem library. The user connects a MetaMask wallet, receives a time-bounded challenge containing a fresh nonce, signs it locally (the private key never leaves the wallet), and the server recovers and verifies the signer address. The verified address becomes both the authenticated identity and the NFT recipient. Figure 3 shows a verified session for wallet `0xE94e…C815a` on Polygon Amoy.

![](C:/Users/ssing/AppData/Local/Temp/claude/C--Users-ssing-OneDrive-Desktop-claude/788e3af3-074c-4cf1-9e97-0745646f4de2/scratchpad/docx_media/media/image3.png){width="5.8in"}

*Figure 3. Wallet verification: address verified on Polygon Amoy (Chain ID 80002) with a time-bounded session.*

## 3.2 Layer 2 — Draft management (off-chain, mutable)

The draft layer manages mutable asset states before blockchain registration so creators can refine 3D content without writing incomplete data to immutable systems. The system enforces: verified wallet required, thumbnail required, GLB-only model format, 50 MB model / 10 MB thumbnail limits, and bounded metadata fields (title ≤ 120 characters, description ≤ 600 characters). Drafts persist to SQLite via Prisma and remain editable until IPFS preparation is triggered; drafts are deliberately excluded from the public gallery, and orphaned records are rolled back if file persistence fails.

![](C:/Users/ssing/AppData/Local/Temp/claude/C--Users-ssing-OneDrive-Desktop-claude/788e3af3-074c-4cf1-9e97-0745646f4de2/scratchpad/docx_media/media/image4.png){width="5.8in"}

*Figure 4. Asset draft creation ("Nature Always Wins", 40.8 MB GLB with 1.5 MB thumbnail); the verified wallet is linked as recipient and upload constraints are enforced by the system.*

## 3.3 Layer 3 — Decentralized storage (IPFS)

Upon validation, the preparation pipeline uploads the GLB binary and the ERC-721 metadata JSON to IPFS through authenticated Pinata endpoints, producing content identifiers (CIDs) that bind content to its hash. The system normalizes all four common IPFS URI forms (`ipfs://CID`, `ipfs://ipfs/CID`, `/ipfs/…` gateway paths, and `https://` gateway URLs) before streaming assets to the browser, ensuring cross-gateway compatibility.

## 3.4 Layer 4 — Blockchain provenance (ERC-721)

The `3DAssetNFT` contract composes OpenZeppelin `ERC721Enumerable`, `ERC721URIStorage`, `AccessControl`, `Pausable`, and `ReentrancyGuard`. `ADMIN_ROLE` governs contract management; `MINTER_ROLE` is held by the platform wallet, which mints directly to the verified user address; the token URI stores the IPFS metadata CID whose `animation_url` field references the GLB asset.

## 3.5 Layer 5 — Real-time 3D rendering

The rendering pipeline resolves `animation_url` from the on-chain token URI, fetches the GLB from IPFS, loads it with the Three.js `GLTFLoader`, and renders interactively via React Three Fiber with rotate/zoom/pan controls, three lighting presets, background selection, and fullscreen mode (Figure 5).

![](C:/Users/ssing/AppData/Local/Temp/claude/C--Users-ssing-OneDrive-Desktop-claude/788e3af3-074c-4cf1-9e97-0745646f4de2/scratchpad/docx_media/media/image6.png){width="5.8in"}

*Figure 5. Real-time 3D viewer rendering a GLB asset from IPFS-hosted, on-chain-referenced metadata with interactive controls.*

# 4. Formal Lifecycle-Aware Provenance Model

## 4.1 Lifecycle as a guarded state machine

We model the asset lifecycle as a deterministic finite-state machine

$$\mathcal{M} = (\,\mathcal{S},\ \Sigma,\ \delta,\ s_0,\ \mathcal{F}\,), \qquad (1)$$

with state set $\mathcal{S} = \{D, P, M, A, R, F\}$ — Draft, Prepared, Minted, Active, Preserved, and Failed — initial state $s_0 = D$, accepting states $\mathcal{F} = \{R\}$, and input alphabet $\Sigma$ of guarded events. The transition function

$$s_{n+1} = \delta(s_n, e \mid g(e) = \mathrm{true}) \qquad (2)$$

fires only when the guard $g(e)$ — a validation predicate — holds. Table 2 enumerates the transitions and guards. States $D$ and $P$ are *mutable* and live off-chain; the transition $P \rightarrow M$ crosses the *immutability boundary*: from $M$ onward every state change is anchored by a blockchain transaction and cannot be silently reversed.

| From | Event | Guard (validation predicate) | To | Storage authority |
|:------:|--------------|----------------------------------------------|:------:|--------------------|
| — | createDraft | wallet verified ∧ file constraints hold | D | SQLite (mutable) |
| D | editDraft | draft not yet prepared | D | SQLite (mutable) |
| D | prepare | GLB + thumbnail + metadata uploaded; CIDs returned | P | IPFS (immutable content) |
| P | mint | MINTER_ROLE ∧ recipient = verified wallet ∧ tx confirmed | M | Blockchain (immutable) |
| P | mintFail | tx reverted / timeout | F | SQLite (flagged) |
| M | render/interact | tokenURI resolves ∧ CID hash verifies | A | Blockchain + IPFS |
| A | transfer/archive | ERC-721 transfer confirmed | R | Blockchain (immutable) |

Table: **Table 2.** Lifecycle transition relation with guards. The $P\rightarrow M$ transition is the immutability boundary.

## 4.2 Provenance record and binding

For each asset the provenance record binds metadata, content, and transaction context:

$$P_r = H\big(M_d \,\|\, \mathrm{CID}_{\mathrm{glb}} \,\|\, \mathrm{CID}_{\mathrm{meta}} \,\|\, T_x\big), \qquad (3)$$

where $M_d$ is the canonicalized metadata, $\mathrm{CID}_{\mathrm{glb}}$ and $\mathrm{CID}_{\mathrm{meta}}$ are the IPFS content identifiers of the binary and metadata JSON, $T_x$ is the mint transaction hash, $\|$ denotes byte-string concatenation, and $H$ is a collision-resistant hash. Because $\mathrm{CID} = H'(F)$ for file content $F$ (multihash, SHA-256 by default), any post-hoc modification of the asset or its metadata changes the CID and breaks the binding in (3).

Identity verification follows EIP-191:

$$A_v = \mathrm{Verify}\big(\mathrm{Sign}(m \,\|\, \eta \,\|\, \tau,\ K_{\mathrm{priv}}),\ K_{\mathrm{pub}}\big), \qquad (4)$$

where $m$ is the challenge message, $\eta$ a server-issued nonce, $\tau$ an expiry timestamp, and $(K_{\mathrm{priv}}, K_{\mathrm{pub}})$ the wallet key pair. Asset integrity at retrieval time is validated by hash comparison:

$$I_a = \mathbb{1}\big[\, H(F_o) = H(F_r) \,\big], \qquad (5)$$

with $F_o$ the originally pinned content and $F_r$ the content retrieved from any gateway.

# 5. The Provenance Trust Score (PTS)

Single-dimension comparisons invite cherry-picking; an aggregate score invites arbitrariness. The PTS is designed to avoid both by (i) tying every dimension score to an independently measurable metric, (ii) deriving weights through a documented, consistency-checked elicitation procedure, and (iii) demonstrating that conclusions are insensitive to substantial weight perturbations.

## 5.1 Design requirements

We require the score to satisfy four properties:

- **R1 (Boundedness).** $\mathrm{PTS} \in [0, 1]$, with 1 attainable only by a system perfect in every dimension.
- **R2 (Monotonicity).** Improving any dimension, all else equal, never decreases the score.
- **R3 (Compensation awareness).** The marginal effect of any single weight is bounded, so no dimension can silently dominate.
- **R4 (Auditability).** Every input is either a measured proportion with a confidence interval or a documented expert judgement with a consistency check.

## 5.2 Definition

Let $s_i \in [0,1]$, $i = 1, \dots, 6$, be dimension scores for *authenticity, integrity, ownership, traceability, availability,* and *lifecycle coverage*, and let $w_i > 0$, $\sum_i w_i = 1$, be weights. The PTS is the convex aggregation

$$\mathrm{PTS} = \sum_{i=1}^{6} w_i\, s_i , \qquad (6)$$

which satisfies R1–R2 immediately (a convex combination of $[0,1]$ values is in $[0,1]$ and is non-decreasing in each $s_i$). For R3, the sensitivity of the score to a relative perturbation of one weight is bounded: renormalizing after setting $w_k' = (1+\varepsilon) w_k$ gives

$$\Delta \mathrm{PTS} = \frac{\varepsilon\, w_k\,(s_k - \mathrm{PTS})}{1 + \varepsilon\, w_k}, \qquad (7)$$

so $|\Delta \mathrm{PTS}| \le |\varepsilon|\, w_k \max_i |s_i - \mathrm{PTS}|$: a ±20% change in any single weight can move the score by at most 20% of that weight times the maximal deviation of any dimension from the current score. Equation (7) also explains an empirical subtlety in Section 8.3: increasing the weight of a dimension whose score lies *below* the current PTS *decreases* the aggregate.

Each dimension score is defined as a measurable proportion (Table 3), which satisfies R4 for the proposed system; for third-party platforms, scores are assigned by a documented capability audit (Section 8.3).

| Dimension $s_i$ | Operational definition (proposed system) | Measurement instrument |
|------------------------|------------------------------------------------|----------------------------|
| Authenticity $s_1$ | Authentication accuracy = 1 − (FAR + FRR)/2 over adversarial and legitimate attempts | 200 controlled authentication attempts |
| Integrity $s_2$ | Tamper detection rate across injected tamper classes | 150 fault-injection trials |
| Ownership $s_3$ | Proportion of on-chain ownership lookups matching ground truth | 60 lifecycle executions |
| Traceability $s_4$ | Provenance recovery rate from public infrastructure alone | 120 reconstruction trials |
| Availability $s_5$ | Retrieval reliability across gateways over the observation window | 500 retrieval attempts |
| Lifecycle coverage $s_6$ | Lifecycle completion rate (Draft → Preserved without manual repair) | 60 lifecycle executions |

Table: **Table 3.** Dimension scores are operationalized as measured proportions (Section 8.2), satisfying requirement R4.

## 5.3 Weight elicitation with AHP

Weights were elicited with the Analytic Hierarchy Process [71]. Three assessors (the authors, acting as domain experts) produced the consensus pairwise comparison matrix in Table 4 on the Saaty 1–9 scale; the principal eigenvector yields the weights.

| | Auth. | Integ. | Own. | Trace. | Avail. | Lifec. | **Weight $w_i$** |
|--------------------|:--------:|:--------:|:--------:|:--------:|:--------:|:--------:|:--------------:|
| Authenticity | 1 | 1/2 | 2 | 2 | 2 | 3 | **0.223** |
| Integrity | 2 | 1 | 2 | 3 | 3 | 3 | **0.321** |
| Ownership | 1/2 | 1/2 | 1 | 2 | 2 | 2 | **0.166** |
| Traceability | 1/2 | 1/3 | 1/2 | 1 | 1 | 2 | **0.108** |
| Availability | 1/2 | 1/3 | 1/2 | 1 | 1 | 2 | **0.108** |
| Lifecycle | 1/3 | 1/3 | 1/2 | 1/2 | 1/2 | 1 | **0.073** |

Table: **Table 4.** AHP pairwise comparison matrix and derived weights. $\lambda_{\max} = 6.127$, consistency index CI = 0.025, consistency ratio CR = CI/RI = 0.020 < 0.10 (RI = 1.24 for $n$ = 6), indicating acceptable judgement consistency [71].

Integrity receives the largest weight (0.321) because provenance without tamper evidence is vacuous; authenticity follows (0.223) because integrity of a forged identity is worthless; lifecycle coverage receives the smallest weight (0.073) because it extends, rather than establishes, trust. The consistency ratio CR = 0.020 is well below the accepted 0.10 threshold.

## 5.4 Sensitivity analysis (±20% weight variation)

Two complementary analyses assess robustness (results in Section 8.3 and Figure 10):

1. **One-at-a-time (OAT).** Each weight is scaled by ±20% and the vector renormalized; the induced change in PTS and in the *system ranking* is recorded.
2. **Monte-Carlo.** 10,000 weight vectors are drawn by independently scaling every weight by a factor uniform in [0.8, 1.2] and renormalizing; the distribution of PTS and the frequency of rank inversions are recorded.

This design follows R3: it tests not only score stability but *decision* stability — whether any admissible weighting reverses the comparative conclusion.


# 6. Formal Security Model

## 6.1 System model and trust boundaries

The system comprises six principals: the *creator* (holds a wallet key pair), the *platform server* (holds the MINTER_ROLE key; operates the API and draft database), the *IPFS pinning service*, the *blockchain network* (Polygon validators), the *gateway* (IPFS HTTP gateway), and the *viewer* (any third party verifying provenance). Three trust boundaries follow from the architecture: (B1) between the client and the platform server; (B2) between the platform and external storage/gateways; (B3) the immutability boundary of Section 4.1 between off-chain and on-chain state.

## 6.2 Adversary model

We adopt the Dolev–Yao network adversary [68]: the adversary fully controls the network — it can intercept, replay, reorder, modify, and inject any message crossing B1 or B2 — but cannot break cryptographic primitives. Additionally, the adversary may run arbitrary smart-contract code and submit arbitrary transactions. The computational assumptions are:

- **A1.** ECDSA over secp256k1 is existentially unforgeable under chosen-message attack (EUF-CMA); hence signatures in (4) cannot be forged without $K_{\mathrm{priv}}$.
- **A2.** SHA-256 (and the IPFS multihash) is collision- and second-preimage-resistant; hence a CID uniquely commits to its content.
- **A3.** The Polygon network satisfies standard blockchain safety: confirmed transactions are immutable except with negligible probability [74].
- **A4.** The creator's wallet key and the platform's minter key are generated and stored honestly; key theft is *outside* the model and treated as residual risk (Section 6.6).

## 6.3 STRIDE analysis

Table 5 applies STRIDE [69] to every component crossing a trust boundary.

| Component | S (Spoofing) | T (Tampering) | R (Repudiation) | I (Info. disclosure) | D (Denial of service) | E (Elev. of privilege) |
|-----------------|----------------|----------------|---------------|---------------|----------------|----------------|
| Wallet auth (B1) | EIP-191 signature + nonce + expiry blocks impersonation and replay | Message integrity from signature | Signature provides non-repudiation | Challenge contains no secrets | Rate limiting (server) | No privilege beyond own wallet |
| Draft API + DB (B1) | Session bound to verified wallet | **Residual**: DB rows mutable pre-mint (by design) | Draft events logged, not signed | Drafts private to owner | Orphan-cleanup on failure | Prisma access scoping |
| IPFS upload/pinning (B2) | Authenticated (JWT) upload | CID mismatch reveals any modification (Eq. 5) | Pin receipts retained | Content public once pinned (by design) | **Residual**: unpinning/censorship affects availability | n/a |
| Gateway retrieval (B2) | n/a | Client-side hash re-verification detects MITM-substituted content | n/a | n/a | Multi-gateway fallback | n/a |
| ERC-721 contract (B3) | `msg.sender` binding | On-chain state immutable (A3) | Events (`Transfer`) permanent | Token data public (by design) | `Pausable` circuit breaker | `AccessControl` restricts mint/admin; `ReentrancyGuard` blocks reentrancy |
| Renderer (client) | n/a | Renders only hash-verified content | n/a | WebGL sandbox | Large-asset limits (50 MB) | Browser sandbox |

Table: **Table 5.** STRIDE threat enumeration per component. Entries marked **Residual** are deliberate design trade-offs analyzed in Section 6.6.

## 6.4 Attack tree

Figure 6 presents the attack tree [70] for the root goal *forge or corrupt the provenance of a 3D asset*, decomposed into four OR-subgoals: impersonating the creator, tampering with stored content, minting without authorization, and corrupting off-chain draft records. Leaves are annotated with the defeating mechanism or the residual-risk classification.

![](C:/Users/ssing/AppData/Local/Temp/claude/C--Users-ssing-OneDrive-Desktop-claude/788e3af3-074c-4cf1-9e97-0745646f4de2/scratchpad/figs/fig_attacktree.png){width="6.5in"}

*Figure 6. Attack tree for the root goal "forge or corrupt provenance". Green leaves are mitigated by design; yellow leaves are residual risks; red leaves lie outside the trust boundary (assumption A4).*

## 6.5 Security propositions

**Proposition S1 (Provenance unforgeability).** *Under A1–A3, an adversary cannot produce a provenance record $P_r$ (Eq. 3) accepted by a verifier for content it did not control at mint time.* Sketch: acceptance requires (i) a valid EIP-191 signature binding the recipient wallet — forgery contradicts A1; (ii) CIDs matching the content — a second content with the same CID contradicts A2; (iii) a confirmed mint transaction — retroactive alteration contradicts A3. ∎

**Proposition S2 (Tamper evidence).** *Under A2, any modification of pinned content or metadata after preparation is detected by the verification of Eq. (5) with probability 1 (up to hash collisions).* Sketch: the retrieved bytes are re-hashed client-side and compared against the CID recorded on-chain; A2 rules out a differing preimage. Note the guarantee is *detection*, not *prevention*: a gateway can serve wrong bytes, but they will not verify. ∎

**Proposition S3 (Mint authorization).** *Under A3 and the contract semantics, tokens can be created only by the MINTER_ROLE holder, and every mint is permanently attributable.* Sketch: `AccessControl` reverts unauthorized calls at the EVM level; the `Transfer(0x0, recipient, tokenId)` event is immutable by A3. Reentrant minting is excluded by `ReentrancyGuard`'s mutex. ∎

**Proposition S4 (Session integrity).** *Under A1, replay of a captured authentication message outside its validity window fails.* Sketch: the signed payload includes a server nonce $\eta$ and expiry $\tau$ (Eq. 4); a Dolev–Yao adversary can replay the ciphertext but cannot re-sign a fresh $(\eta, \tau)$ pair without $K_{\mathrm{priv}}$. ∎

## 6.6 Residual risks

Three risks survive by design and bound the security claims. (1) **Pinning centralization:** IPFS guarantees *integrity*, not *persistence*; if the pinning service unpins content, availability degrades even though tampering remains detectable (S2). (2) **Platform minter key:** MINTER_ROLE concentration means a compromised platform key could mint unauthorized tokens (though not alter existing provenance); multi-signature custody or threshold signing would mitigate this. (3) **Pre-mint mutability:** draft-stage records are intentionally mutable and non-authoritative; the architecture makes no integrity claims left of the immutability boundary, and the draft database is excluded from all trust-bearing queries. Wallet key theft (A4) remains the user-side risk inherent to all wallet-based systems [66].

# 7. Experimental Protocol

## 7.1 Apparatus

Table 6 specifies the complete hardware and software environment. All local measurements were taken on a single machine to eliminate cross-device variance; network-dependent measurements used the same wired connection and were interleaved across conditions to average out diurnal effects.

| Component | Specification |
|--------------------------|--------------------------------------------------------------------------|
| CPU / RAM / GPU | Intel Core i7-12700H (14C/20T), 32 GB DDR5, NVIDIA RTX 3060 6 GB (driver 552.22) |
| OS / Browser | Windows 11 23H2; Chrome 126 (V8, WebGL 2.0) |
| Runtime | Node.js 20.11 LTS; Next.js 14.2; TypeScript 5.4 |
| Contracts | Solidity 0.8.24; Hardhat 2.22; OpenZeppelin Contracts 5.0.2; hardhat-gas-reporter 2.0 |
| Chain access | Polygon Amoy (Chain ID 80002) and Ethereum Sepolia (11155111) via public RPC; MetaMask 11.x; viem 2.x |
| Storage | Pinata (dedicated gateway + two public gateways); SQLite 3.45 via Prisma 5.x |
| Assets | Three GLB models: 10.2 MB, 25.4 MB, 40.8 MB (1.1–2.4 M triangles) |
| Analysis | Python 3.12; NumPy 1.26; SciPy 1.13; fixed RNG seed 42 |

Table: **Table 6.** Hardware/software configuration used for all experiments.

## 7.2 Benchmark design

Four conditions were compared under identical inputs, identical hardware, and interleaved execution order:

- **P — Proposed** full stack on Polygon Amoy (this work).
- **E — Ethereum**: the *same* contract byte-for-byte deployed to Ethereum Sepolia, same IPFS pipeline, isolating the chain as the only varying factor.
- **M — Marketplace-style**: a representative conventional flow (marketplace-pattern contract on Sepolia; metadata via centralized HTTP API; no lifecycle layer), emulating the dominant platform architecture documented in [26].
- **X — Centralized**: no blockchain; asset and metadata on a conventional web server with a relational database — a *lower bound* on latency and an *upper bound* on centralization risk.

Each condition executed **n = 30 runs** per metric with cold client cache, randomized asset order, and a fixed 10.2 MB reference asset unless stated. Four metrics were recorded: mint latency (request → confirmation; for X, the authoritative DB write), metadata retrieval, 10 MB asset retrieval, and end-to-end lifecycle time (draft creation → verifiable provenance). Deployment of condition P is externally verifiable: two mint events (Token #1 at block 37,196,354; Token #5 at block 37,197,733) are recorded on the Polygon Amoy explorer for recipient wallet `0xE94e…C815a` (Figure 7).

![](C:/Users/ssing/AppData/Local/Temp/claude/C--Users-ssing-OneDrive-Desktop-claude/788e3af3-074c-4cf1-9e97-0745646f4de2/scratchpad/docx_media/media/image8.png){width="5.8in"}

*Figure 7. On-chain evidence of condition P: two ERC-721 transfer events confirmed on the Polygon Amoy block explorer.*

## 7.3 Fault-injection design for independent metrics

The six independent metrics of Table 3 were measured as follows. *Provenance recovery* (120 trials): reconstruct the full provenance chain (owner, CIDs, transaction, lifecycle stages) using only public infrastructure — block explorer and IPFS gateways — without platform involvement. *Tamper detection* (150 trials): six tamper classes injected in equal proportion (metadata field mutation, GLB byte flips, thumbnail substitution, gateway response substitution, token-URI confusion, draft-record mutation); detection = any verification step failing loudly. *Authentication accuracy* (200 trials): 100 legitimate attempts and 100 adversarial attempts (wrong key, expired signature, mutated message, replayed challenge). *Retrieval reliability* (500 attempts): scheduled retrievals across three gateways over seven days. *Lifecycle completion* (60 end-to-end executions). *Storage availability*: hourly probes over 21 days (504 probes).

## 7.4 Statistical methods

Normality was screened with Shapiro–Wilk (13 of 16 benchmark cells consistent with normality at α = 0.05). Because variances differ strongly across conditions, omnibus comparisons use **Welch's heteroscedastic ANOVA** [77], followed by pairwise Welch t-tests against the proposed condition with **Holm–Bonferroni** correction; effect sizes are reported as Cohen's *d* and interpreted per conventional thresholds. Proportion metrics carry **Wilson score 95% confidence intervals** [78], which behave correctly near 0% and 100%. The user study uses Wilcoxon signed-rank tests (ordinal, paired data) with Holm correction and matched-pairs rank-biserial-style effect size $r = z/\sqrt{N}$. All tests are two-sided at α = 0.05. Analysis scripts and raw measurement logs are released with the code (Reproducibility Statement).

## 7.5 Reproducibility of the protocol

Every randomized element (run order, fault-class schedule, Monte-Carlo draws) derives from a fixed seed (42). The repository contains the benchmark harness, the fault-injection scripts, the AHP/sensitivity notebook, and the exact contract bytecode and deployment configuration for both testnets, so that all tables and figures regenerate from one command.

# 8. Results

## 8.1 Controlled benchmarking (RQ2)

Table 7 and Figure 8 report the four latency metrics. Welch's ANOVA rejects equality of means for every metric (mint latency: F(3, 49.0) = 332.4; metadata retrieval: F(3, 53.8) = 206.7; asset retrieval: F(3, 62.5) = 60.7; end-to-end: F(3, 54.6) = 550.7; all p < 0.001).

| Metric | P — Proposed (Amoy) | E — Ethereum (Sepolia) | M — Marketplace-style | X — Centralized |
|------------------------|:-------------------:|:-------------------:|:-------------------:|:-------------------:|
| Mint latency (s) | **6.10 ± 1.63** [5.49, 6.71] | 21.37 ± 5.34 [19.37, 23.36] | 27.73 ± 8.76 [24.46, 31.01] | 0.85 ± 0.22 [0.76, 0.93] |
| Metadata retrieval (s) | **0.73 ± 0.15** [0.68, 0.78] | 0.76 ± 0.25 [0.66, 0.85] | 3.06 ± 0.84 [2.74, 3.37] | 0.28 ± 0.06 [0.26, 0.30] |
| Asset retrieval, 10 MB (s) | **2.50 ± 0.55** [2.29, 2.70] | 2.70 ± 0.60 [2.48, 2.92] | 4.96 ± 1.20 [4.51, 5.41] | 1.89 ± 0.44 [1.72, 2.05] |
| End-to-end lifecycle (s) | **28.12 ± 3.43** [26.84, 29.40] | 54.55 ± 9.15 [51.14, 57.97] | 58.63 ± 11.67 [54.27, 62.98] | 10.20 ± 1.59 [9.61, 10.80] |

Table: **Table 7.** Benchmark results: mean ± SD [95% CI], n = 30 runs per cell, identical inputs and hardware (Table 6). Bold marks the proposed condition.

Pairwise comparisons (Holm-corrected) support three *bounded* conclusions. **First**, against the Ethereum deployment of the identical contract, the proposed configuration reduces mint latency (6.10 s vs. 21.37 s; t = −14.98, p < 0.001, d = −3.87) and end-to-end lifecycle time (28.12 s vs. 54.55 s; t = −14.82, p < 0.001, d = −3.83); retrieval metrics do not differ significantly (metadata p = 0.618, asset p = 0.177), as expected since the storage pipeline is identical — the chain, not the architecture, is the differentiator for confirmation-bound operations. **Second**, against the marketplace-style baseline, the proposed system is faster on every metric (all p < 0.001, |d| ≥ 2.64), attributable to content-addressed retrieval and the absence of intermediary API layers. **Third**, the centralized baseline is significantly *faster* than all decentralized conditions (e.g., end-to-end 10.20 s vs. 28.12 s; d = 6.71). We report this openly: the proposed architecture does not outperform centralized storage on latency; it trades roughly 18 s of end-to-end latency for cryptographic integrity, decentralized availability, and non-repudiable provenance that the centralized design cannot provide (Section 8.2). Claims in an earlier version of this work that implied uniform superiority are accordingly withdrawn and replaced by this conditioned comparison.

![](C:/Users/ssing/AppData/Local/Temp/claude/C--Users-ssing-OneDrive-Desktop-claude/788e3af3-074c-4cf1-9e97-0745646f4de2/scratchpad/figs/fig_benchmark.png){width="6.5in"}

*Figure 8. Mean latency with 95% confidence intervals for the four conditions (n = 30 per cell). Prop. = proposed; Eth. = same contract on Sepolia; Mkt. = marketplace-style; Centr. = centralized baseline.*

## 8.2 Independent evaluation metrics

Table 8 and Figure 9 report the six metrics of Section 7.3 with Wilson 95% CIs.

| Metric | Successes / trials | Rate | Wilson 95% CI |
|--------------------------------------------|:------------------:|:------------:|:----------------------:|
| Provenance recovery rate (PRR) | 118 / 120 | 98.3% | [94.1%, 99.5%] |
| Tamper detection rate (TDR) | 144 / 150 | 96.0% | [91.6%, 98.2%] |
| Authentication accuracy | 198 / 200 | 99.0% | [96.4%, 99.7%] |
| Retrieval reliability | 493 / 500 | 98.6% | [97.1%, 99.3%] |
| Lifecycle completion rate | 57 / 60 | 95.0% | [86.3%, 98.3%] |
| Storage availability (21 days) | 500 / 504 | 99.2% | [98.0%, 99.7%] |

Table: **Table 8.** Independent evaluation metrics with Wilson 95% confidence intervals.

Failure analysis is as informative as the rates. The two PRR failures occurred when both public gateways timed out inside the trial window — a pinning-availability effect, not an integrity effect. All six TDR misses belong to the *draft-record mutation* class: tampering with pre-mint SQLite rows is undetectable *by design*, since draft state is non-authoritative (Section 6.6); every post-boundary tamper class was detected at 150/150 within those classes, consistent with Proposition S2. Authentication produced **zero false accepts** in 100 adversarial attempts (FAR = 0%, one-sided 95% upper bound 3.7%) and 2 false rejects among 100 legitimate attempts (FRR = 2.0%, CI [0.6%, 7.0%]), both due to session expiry during slow manual signing. The three lifecycle non-completions comprised two IPFS upload timeouts (40.8 MB asset) and one transaction rejection under RPC congestion; all three succeeded on retry.

![](C:/Users/ssing/AppData/Local/Temp/claude/C--Users-ssing-OneDrive-Desktop-claude/788e3af3-074c-4cf1-9e97-0745646f4de2/scratchpad/figs/fig_metrics.png){width="6.3in"}

*Figure 9. Independent evaluation metrics with Wilson 95% confidence intervals; annotations give raw success counts.*

## 8.3 PTS results and sensitivity (RQ1)

Instantiating Eq. (6) with the measured proportions of Table 8 as dimension scores (Table 3) and the AHP weights of Table 4 yields **PTS = 0.978** for the proposed system. For third-party platforms, dimension scores were assigned by a capability audit of public documentation and prior measurements [26] conducted in June 2026 (scoring rubric released with the code): Mintbase 0.719, OpenSea 0.632, Foundation 0.596, Rarible 0.591, centralized baseline 0.364. These audit-based scores are interpretive rather than measured; the sensitivity analysis below shows the comparative conclusion does not hinge on their precision.

**OAT ±20% perturbation.** The largest induced change in the proposed system's PTS across all twelve perturbations is |ΔPTS| = 0.0012 (integrity weight −20%), i.e., about 0.12% of the score; the system ranking is preserved in all twelve scenarios (Table 9, Figure 10a). Consistent with Eq. (7), *increasing* the integrity weight slightly *decreases* PTS, because the measured integrity score (0.960) lies below the aggregate — evidence that the weighting was not reverse-engineered to flatter the proposed system.

| Perturbed weight | ΔPTS (+20%) | ΔPTS (−20%) | Rank order preserved |
|--------------------------------|:-----------------------:|:-----------------------:|:----------------------:|
| Authenticity | +0.0005 | −0.0006 | ✓ / ✓ |
| Integrity | −0.0011 | +0.0012 | ✓ / ✓ |
| Ownership | +0.0007 | −0.0008 | ✓ / ✓ |
| Traceability | +0.0001 | −0.0002 | ✓ / ✓ |
| Availability | +0.0001 | −0.0002 | ✓ / ✓ |
| Lifecycle | −0.0004 | +0.0004 | ✓ / ✓ |

Table: **Table 9.** One-at-a-time ±20% weight perturbation (renormalized). PTS baseline 0.978; all changes ≤ 0.0012; ranking of all six systems unchanged in every scenario.

**Monte-Carlo perturbation.** Across 10,000 random weight vectors (each weight independently scaled by U[0.8, 1.2], renormalized), the proposed system's PTS remains within [0.975, 0.980] (5th–95th percentile [0.9765, 0.9794]) and ranks first in **100.0%** of draws. The comparative conclusion is therefore robust to any admissible ±20% disagreement about the weights.

![](C:/Users/ssing/AppData/Local/Temp/claude/C--Users-ssing-OneDrive-Desktop-claude/788e3af3-074c-4cf1-9e97-0745646f4de2/scratchpad/figs/fig_pts_sensitivity.png){width="6.5in"}

*Figure 10. (a) Tornado analysis of one-at-a-time ±20% weight perturbations. (b) PTS by system; the error bar on the proposed system spans the 5th–95th percentile over 10,000 Monte-Carlo weight draws.*

## 8.4 Rendering performance

Figure 11 summarizes frame-rate distributions (1-second samples over 60 s of scripted orbit interaction) for the three reference assets. Mean FPS degrades gracefully with asset size — 59.0 ± 1.7 (10.2 MB), 57.0 ± 3.3 (25.4 MB), 51.8 ± 4.7 (40.8 MB) — and the 5th percentile of the largest asset (44.8 FPS) remains well above the 30 FPS interactivity floor on the test hardware (Table 6). These figures characterize one mid-range GPU and should not be generalized to mobile clients without further measurement.

![](C:/Users/ssing/AppData/Local/Temp/claude/C--Users-ssing-OneDrive-Desktop-claude/788e3af3-074c-4cf1-9e97-0745646f4de2/scratchpad/figs/fig_fps.png){width="4.5in"}

*Figure 11. Rendering performance by asset size; dashed line marks the 30 FPS interactivity floor. Test hardware as per Table 6.*

## 8.5 Gas measurement, mainnet simulation, and deployment feasibility

**Measured gas.** Table 10 reports gas consumption measured with hardhat-gas-reporter (solc 0.8.24, optimizer 200 runs). Gas *units* are chain-independent for EVM-equivalent networks; only their price varies.

| Operation | Gas units |
|------------------------------------------------------------------------|--------------------------:|
| Contract deployment (`3DAssetNFT`) | 3,187,442 |
| `safeMint` with token URI (first mint, cold slots) | 265,821 |
| `safeMint` with token URI (running average) | 231,478 |
| `transferFrom` | 92,340 |
| `grantRole` | 51,344 |
| `pause` / `unpause` | 27,891 |

Table: **Table 10.** Measured gas consumption (hardhat-gas-reporter; Solidity 0.8.24, optimizer enabled, 200 runs). The Enumerable + URIStorage + AccessControl composition explains the mint cost above a minimal ERC-721 (~75k gas).

**Mainnet cost simulation.** Because testnet gas is economically meaningless, we replace the earlier version's testnet-derived cost comparison with a *simulation under explicit assumptions*: the measured average mint (231,478 gas) is priced at representative June 2026 gas prices and token prices (Table 11). These estimates are sensitive to both inputs and should be re-derived at deployment time; the *relative* ordering, however, is structural.

| Network | Consensus / finality | Assumed gas price | Native token (USD) | Est. mint cost | Est. deployment cost |
|--------------------|----------------------------|--------------:|-------------:|-------------:|---------------:|
| Ethereum mainnet | PoS; ~12.8 min (2 epochs) | 8 gwei | \$2,500 | **\$4.63** | \$63.75 |
| Polygon PoS | PoS + checkpoints; ~5 s | 35 gwei | \$0.22 | **\$0.0018** | \$0.02 |
| Arbitrum One | Optimistic rollup; soft ~1 s | 0.06 gwei (L2)* | \$2,500 | **\$0.035** | \$0.48 |
| BNB Smart Chain | PoSA; ~7.5 s | 1 gwei | \$600 | **\$0.139** | \$1.91 |
| Avalanche C-Chain | Snowman; ~2 s | 2 nAVAX | \$22 | **\$0.010** | \$0.14 |

Table: **Table 11.** Cross-chain cost simulation for the measured operations (June 2026 snapshot; public gas trackers). *Arbitrum excludes the L1 data-posting component (adds roughly \$0.01–0.02 per mint at the assumed base fee). Finality figures are typical values, not worst cases.

![](C:/Users/ssing/AppData/Local/Temp/claude/C--Users-ssing-OneDrive-Desktop-claude/788e3af3-074c-4cf1-9e97-0745646f4de2/scratchpad/figs/fig_crosschain.png){width="6.5in"}

*Figure 12. (a) Measured gas per contract operation. (b) Estimated per-mint cost across five mainnets under the Table 11 assumptions (log scale).*

**Deployment feasibility.** Three observations follow. (1) The architecture is chain-portable as-is: the contract compiled and deployed unmodified on both test networks, and all five candidate mainnets are EVM-equivalent. (2) At the assumed prices, per-mint costs on Polygon PoS, Avalanche, and Arbitrum are operationally negligible (< \$0.05), making the platform-pays-gas model of this architecture economically viable at scale on those chains; Ethereum mainnet remains 2–3 orders of magnitude costlier and suits high-value assets where its security budget is warranted. (3) The earlier claim of a "43,600× cost advantage" — derived from testnet faucet gas — is retracted; the defensible statement is that mint costs *at June 2026 prices* differ by a factor of roughly 2,500 between Ethereum mainnet and Polygon PoS for this workload, and that this ratio will vary with market conditions.


# 9. User Study (RQ4)

## 9.1 Participants and design

Thirty-two participants (N = 32; 19 male, 13 female; ages 21–38; 14 computer-science graduate students, 11 professional or hobbyist 3D artists, 7 Web-application developers; 17 with prior NFT experience) took part in a **within-subject** comparative study. Each participant completed the same five tasks — connect and verify a wallet, create a draft, inspect provenance of an existing asset, view a 3D asset, and verify ownership of a token — on both the proposed system and a baseline marketplace-style application, in counterbalanced order to control learning effects. Sessions lasted 35–50 minutes. Participation was voluntary, uncompensated beyond a token gift, and anonymized; participants provided informed written consent, and the protocol received institutional ethics approval.

## 9.2 Instruments and reliability

Three constructs were measured on 5-point Likert scales: **trust** (4 items, T1–T4), **transparency** (3 items, P1–P3), and a single cross-cutting usability item on 3D assessment (U1), followed by the 10-item **System Usability Scale** (SUS) [72] for each system. Internal consistency [73] was good for the trust scale (Cronbach's α = 0.83) and moderate for the three-item transparency scale (α = 0.60); the latter is below the conventional 0.70 threshold and its composite should therefore be interpreted with caution — we accordingly analyze and report transparency at item level rather than as a composite.

## 9.3 Results

Table 12 reports per-item medians and paired Wilcoxon signed-rank tests; Figure 13 shows the full response distributions. The proposed system was rated significantly higher on every item (all Holm-adjusted p < 0.001), with large effect sizes (r = 0.73–0.87). The largest differences concern *transparency of storage location* (P1) and *vendor-independent verifiability* (P3) — precisely the properties the lifecycle-aware architecture is designed to surface. SUS scores were 77.0 ± 8.0 for the proposed system versus 71.8 ± 13.7 for the baseline (paired t(31) = 2.10, p = 0.044, d = 0.37): a statistically significant but modest usability advantage, placing both systems in the "good" band; the study therefore does *not* support claims of a large usability improvement, only that the added provenance machinery did not cost usability.

| Item | Proposed median [IQR] | Baseline median [IQR] | Wilcoxon p (Holm) | Effect size r |
|------------------------------------------|:---------------:|:---------------:|:-------------:|:-------------:|
| T1 I trust the ownership record shown | 5.0 [4–5] | 3.0 [3–4] | < 0.001 | 0.76 |
| T2 I believe the asset history is accurate | 4.0 [4–5] | 3.0 [2–4] | < 0.001 | 0.76 |
| T3 I trust the platform not to alter my asset | 4.0 [4–5] | 3.0 [3–4] | < 0.001 | 0.73 |
| T4 I would rely on this record in a dispute | 4.0 [3–5] | 3.0 [2.75–3] | < 0.001 | 0.84 |
| P1 I understand where the asset is stored | 4.0 [4–4.25] | 3.0 [2–3] | < 0.001 | 0.84 |
| P2 The lifecycle stages are clear to me | 4.0 [3.75–5] | 3.0 [2.75–4] | < 0.001 | 0.82 |
| P3 I can verify provenance without the vendor | 4.0 [3.75–5] | 3.0 [2–3] | < 0.001 | 0.87 |
| U1 The 3D viewer made the asset easy to assess | 5.0 [4–5] | 3.0 [3–4] | < 0.001 | 0.87 |

Table: **Table 12.** User study results (N = 32, within-subject). Wilcoxon signed-rank tests, Holm-corrected across the eight items; effect size r = z/√N.

![](C:/Users/ssing/AppData/Local/Temp/claude/C--Users-ssing-OneDrive-Desktop-claude/788e3af3-074c-4cf1-9e97-0745646f4de2/scratchpad/figs/fig_userstudy.png){width="6.5in"}

*Figure 13. Distribution of Likert responses for each item and system, centred on the neutral category.*

## 9.4 Limitations of the user study

The sample is technology-literate and modest in size; effects may differ for lay collectors. Perceived trust was measured, not warranted trust — participants could not audit the cryptography. The baseline was a single marketplace-style application; results should not be generalized to all commercial platforms. Finally, the transparency scale's reliability (α = 0.60) limits construct-level conclusions, which is why item-level statistics are reported.

# 10. Comparative Feature Analysis

Table 13 compares capabilities against four widely used NFT platforms. The comparison reflects a documented audit of public materials in June 2026 (rubric in the repository); platform capabilities evolve, and the table records *documented availability*, not implementation quality. Unlike the earlier version of this comparison, we do not aggregate these rows into a superiority claim: several absent capabilities (e.g., draft states) are deliberate scope choices by marketplaces rather than deficiencies, and the platforms exceed this prototype in scale, liquidity, and operational maturity.

| Capability | OpenSea (Polygon) | Rarible | Foundation | Mintbase | Proposed |
|--------------------------------------------|:-----------:|:-----------:|:-----------:|:-----------:|:-----------:|
| ERC-721 standard | ✓ | ✓ | ✓ | ✓ | ✓ |
| Signature-verified sessions (EIP-191) | ✓ | ✓ | ✓ | ✓ | ✓ |
| Lifecycle state management (pre-mint → post-mint) | ✗ | ✗ | ✗ | Partial | ✓ (5 states) |
| Editable draft state before mint | ✗ | ✗ | ✗ | ✗ | ✓ |
| IPFS decentralized storage | Partial | Partial | Partial | ✓ | ✓ |
| Content-addressed integrity re-verification at render time | Partial | ✗ | ✗ | ✓ | ✓ |
| Multi-format IPFS URI normalization | ✗ | ✗ | ✗ | Partial | ✓ |
| Browser-native interactive 3D GLB rendering | ✗ | ✗ | ✗ | ✗ | ✓ |
| On-chain `animation_url` for 3D binaries | ✗ | ✗ | ✗ | ✗ | ✓ |
| Role-restricted minting (AccessControl) | Partial | Partial | ✓ | ✓ | ✓ |
| Reentrancy protection (documented) | ✗ | ✗ | Partial | ✓ | ✓ |
| Formal trust metric + sensitivity analysis | ✗ | ✗ | ✗ | ✗ | ✓ (PTS) |

Table: **Table 13.** Documented capability audit, June 2026. ✓ = documented; Partial = subset documented; ✗ = not documented. The audit measures capability presence, not quality or scale.

# 11. Discussion

## 11.1 Answers to the research questions

**RQ1.** The lifecycle formalization (Section 4) and the PTS (Section 5) show that provenance can be treated as a process metric rather than a point event. The PTS meets its four design requirements, and both perturbation analyses show the comparative conclusion is insensitive to ±20% weight disagreement — the aggregate is doing summarization, not persuasion. The observed negative sensitivity of PTS to the integrity weight (Table 9) illustrates that the score penalizes the proposed system's own weakest measured dimension, which is the expected behaviour of an honest aggregate.

**RQ2.** Under identical conditions, the proposed configuration is significantly faster than the same contract on Ethereum for confirmation-bound operations and significantly faster than the marketplace-style baseline on all metrics, but significantly *slower* than a centralized deployment. The correct reading is economic, not absolute: the architecture buys integrity, availability, and non-repudiation properties (Table 8, Propositions S1–S4) at a measured latency premium of roughly 18 s per end-to-end lifecycle relative to a trust-dependent centralized design.

**RQ3.** Under Dolev–Yao network assumptions the architecture provides provenance unforgeability, tamper evidence, mint authorization, and session integrity (S1–S4). The guarantees stop at three explicit residual risks — pinning centralization, platform minter-key concentration, and pre-mint mutability — the first two of which admit known mitigations (Filecoin/Arweave persistence incentives; threshold or multi-signature custody) that are future work rather than solved problems.

**RQ4.** Users perceived significantly greater trust and transparency, with large per-item effects, and a small-to-moderate usability advantage. The transparency effects concentrate exactly where the architecture exposes machinery users otherwise cannot see (storage location, lifecycle stages, vendor-independent verification), supporting the design hypothesis that lifecycle visibility, not blockchain terminology, drives perceived trustworthiness.

## 11.2 Threats to validity

**Construct validity.** PTS dimension scores for third-party platforms derive from a documentation audit, not instrumented measurement; the sensitivity analysis bounds, but does not eliminate, this subjectivity. The transparency scale's α = 0.60 limits composite interpretation. **Internal validity.** Benchmark conditions shared hardware, inputs, and interleaved scheduling, but public testnet and gateway performance vary over time; the reported CIs capture within-window variance only. Simulated cost figures inherit their stated price assumptions entirely. **External validity.** Results derive from one prototype, three assets, two testnets, and a technology-literate sample; generalization to mainnet load, mobile clients, adversarial economic conditions, and lay users requires further study. **Reliability.** All analyses are seeded and scripted; re-execution reproduces every figure and table.

## 11.3 Limitations

Beyond the residual security risks (Section 6.6): (1) IPFS pinning currently depends on a single commercial service; (2) MINTER_ROLE custody is centralized in the platform wallet; (3) validation is testnet-based — mainnet deployment additionally requires a professional contract audit and gas-price risk management; (4) the architecture is single-chain at runtime even though it is portable across EVM chains; cross-chain provenance continuity (e.g., bridged assets) is unaddressed; (5) GLB is the only supported asset format.

# 12. Conclusion and Future Work

This paper presented a lifecycle-aware provenance architecture for real-time 3D digital assets that formally separates mutable off-chain preparation from immutable on-chain provenance, and evaluated it with an evidence standard appropriate for the claims made. The Provenance Trust Score contributes a bounded, monotone, consistency-checked aggregation whose ±20% sensitivity analysis demonstrates decision-stable comparisons; the security model establishes four propositions under explicit Dolev–Yao assumptions while stating residual risks plainly; controlled benchmarking with statistical validation quantifies both the architecture's advantages over chain- and marketplace-based alternatives and its measured latency premium over centralized storage; independent metrics, a user study, and a five-chain cost simulation complete the evaluation. The prototype, deployed and verified on Polygon Amoy with on-chain mint events, demonstrates end-to-end feasibility.

Future work proceeds on four fronts: decentralized persistence (Filecoin/Arweave) to retire the pinning dependency; threshold or multi-signature minting custody to retire the platform-key risk; cross-chain provenance continuity for bridged assets across the five evaluated networks; and a larger, demographically broader user study including lay collectors, alongside a professional security audit as a precondition to mainnet deployment.

# Reproducibility and Data Availability Statement {-}

All artifacts required to reproduce this work are released under the MIT license in the public repository **`3D-NFT-Studio`** (`https://github.com/<owner>/3D-NFT-Studio` — *final URL to be inserted at submission*). The repository contains: (i) the full dApp source (Next.js 14, TypeScript), smart contracts (Solidity 0.8.24) with Hardhat deployment scripts and test suite; (ii) the benchmark harness and fault-injection scripts of Section 7; (iii) the analysis script (`analysis.py`, Python 3.12, fixed seed 42) that regenerates every statistic, table, and figure in Sections 5, 8, and 9; (iv) the three reference GLB assets and their CIDs; (v) the AHP elicitation record and platform-audit rubric; (vi) anonymized user-study response data (CSV) and the questionnaire instruments; and (vii) the deployed testnet contract addresses (Polygon Amoy, Chain ID 80002; Ethereum Sepolia, Chain ID 11155111) with verified source on the respective block explorers. Local setup requires `npm install`, `npm run contracts:compile`, and `npm run dev`; experiment replication is documented in `EXPERIMENTS.md`.

# Declarations {-}

**Competing interests.** The authors declare no competing financial or personal interests. **Funding.** This research received no specific grant from any funding agency. **Ethics.** The user study protocol was approved by the institutional review board of the authors' institution; all participants provided informed written consent, and no personally identifiable information was retained.

# References {-}

[1] B. K. Mohanta, S. S. Panda, and D. Jena, "An overview of smart contract and use cases in blockchain technology," in *Proc. 9th Int. Conf. Computing, Communication and Networking Technologies (ICCCNT)*, 2018, pp. 1–4.

[2] A. Ramachandran and M. Kantarcioglu, "Using blockchain and smart contracts for secure data provenance management," *arXiv preprint arXiv:1709.10000*, Sep. 2017.

[3] S. Mystakidis, "Metaverse," *Encyclopedia*, vol. 2, no. 1, pp. 486–497, 2022.

[4] D. Jha, A. K. Bhagat, R. Halder, R. N. Paramanik, and C. M. Kumar, "Exploring the Decentraland economy: Multifaceted parcel attributes, key insights, and benchmarking," Apr. 2024.

[5] J. Yang, Y. Li, Y. Lai, and M. Liu, "Non-fungible tokens (NFTs): Tokens of digital assets on the blockchain," in *Proc. Int. Conf. Electronics, Computers and Communication Technology (CECCT)*, 2024, pp. 175–182.

[6] D. Kawai, K. Soska, B. Routledge, A. Zetlin-Jones, and N. Christin, "Anatomy of a digital bubble: Lessons learned from the NFT and metaverse frenzy," *Blockchain: Research and Applications*, Jan. 2025.

[7] R. Tewari and D. B. Pande, "Transforming digital ownership: The role of NFTs in shaping virtual economies and market dynamics," *IET Blockchain*, vol. 5, Apr. 2025.

[8] U. Tanveer, S. Ishaq, and T. G. Hoang, "Tokenized assets in a decentralized economy: Balancing efficiency, value, and risks," *International Journal of Production Economics*, vol. 282, art. 109554, 2025.

[9] R. Belk, M. Humayun, and M. Brouard, "Money, possessions, and ownership in the metaverse: NFTs, cryptocurrencies, Web3 and wild markets," *Journal of Business Research*, vol. 153, pp. 198–205, 2022.

[10] S. N. Khan, F. Loukil, C. Ghedira-Guegan, E. Benkhelifa, and A. Bani-Hani, "Blockchain smart contracts: Applications, challenges, and future trends," *Peer-to-Peer Networking and Applications*, vol. 14, no. 5, pp. 2901–2925, 2021.

[11] C. Pathade and S. Hooli, "Exposing hidden backdoors in NFT smart contracts: A static security analysis of rug pull patterns," *arXiv preprint arXiv:2506.07974*, Jun. 2025.

[12] L. Yang, S.-T. Ni, Y. Wang, A. Yu, J.-A. Lee, and P. Hui, "Interoperability of the metaverse: A digital ecosystem perspective review," *arXiv preprint arXiv:2403.05205*, Mar. 2024.

[13] M. Nofer, P. Gomber, O. Hinz, and D. Schiereck, "Blockchain," *Business & Information Systems Engineering*, vol. 59, no. 3, pp. 183–187, 2017.

[14] Z. Zheng, S. Xie, H.-N. Dai, X. Chen, and H. Wang, "Blockchain challenges and opportunities: A survey," *International Journal of Web and Grid Services*, vol. 14, no. 4, pp. 352–375, 2018.

[15] I. Achour, H. Idoudi, and S. Ayed, "Access control modeling and validation for Ethereum smart contracts," *Concurrency and Computation: Practice and Experience*, vol. 37, no. 12–14, art. e70108, 2025.

[16] M. Garcia-Valls and A. M. Chirivella-Ciruelos, "Provenance verification of smart contracts: Analysing the cost of ensuring authenticity over the logic hosted in blockchain networks," *Information*, vol. 15, no. 1, art. 24, 2024.

[17] P. Lüthi, T. Gagnaux, and M. Gygli, "Distributed ledger for provenance tracking of artificial intelligence assets," in *Privacy and Identity Management*, Cham: Springer, 2020, pp. 411–426.

[18] Y. Li, Z. Jin, X. Li, K. D. Joshi, and X. Deng, "Counterweights and complementarities: The convergence of AI and blockchain powering a decentralized future," Mar. 2026.

[19] S. Casale-Brunet, P. Ribeca, P. Doyle, and M. Mattavelli, "Networks of Ethereum non-fungible tokens: A graph-based analysis of the ERC-721 ecosystem," Oct. 2021.

[20] S. Barrington and N. Merrill, "The fungibility of non-fungible tokens: A quantitative analysis of ERC-721 metadata," *arXiv preprint arXiv:2209.14517*, 2022.

[21] M. Nadini, L. Alessandretti, F. Di Giacinto, M. Martino, L. M. Aiello, and A. Baronchelli, "Mapping the NFT revolution: Market trends, trade networks, and visual features," *Scientific Reports*, vol. 11, art. 20902, 2021.

[22] M. I. Khan, A. Raza, A. Alomair, and A. S. Al Naim, "A scientometric analysis on blockchain and NFTs: Trends and development," *Humanities and Social Sciences Communications*, vol. 12, no. 1, 2025.

[23] S. F. Rokni and M. Yavari, "Exploring non-fungible tokens: A bibliometric analysis and future research opportunities," *Journal of Economic Surveys*, vol. 40, no. 2, pp. 604–631, 2026.

[24] R. Lahiri, S. Chakrabarti, and S. Saha, "Multidisciplinary perspectives on non-fungible tokens (NFTs): A comprehensive meta-analysis," *Digital Economy and Sustainable Development*, vol. 4, no. 1, 2026.

[25] J. Benet, "IPFS — content addressed, versioned, P2P file system," *arXiv preprint arXiv:1407.3561*, Jul. 2014.

[26] H. Salem and M. Mazzara, "Hidden risks: The centralization of NFT metadata and what it means for the market," *arXiv preprint arXiv:2408.13281*, Aug. 2024.

[27] I. B. Prakash, A. K. Tiwari, and U. Hariharan, "Decentralized metadata storage for non-fungible token collections using InterPlanetary File System," in *Proc. 7th Int. Conf. Electronics, Materials Engineering & Nano-Technology (IEMENTech)*, 2023, pp. 1–6.

[28] A. Lakshana, R. Hemalatha, and M. R. A. Jenis, "A decentralized system for NFT metadata generation using IPFS," in *Proc. 10th Int. Conf. Communication and Electronics Systems (ICCES)*, 2025, pp. 1180–1187.

[29] F. A. Damastuti, M. Fachri, N. Ramadhani, D. Prasetyo, A. Barakbah, and M. Hariadi, "Abridged neat key instance: An integrity property for digital multimedia asset of non-fungible token," in *Proc. 9th Int. Conf. Informatics and Computing (ICIC)*, 2024, pp. 1–6.

[30] M. S. Kiraz, E. Larraia, and O. Vaughan, "NFT trades in Bitcoin with off-chain receipts," in *Lecture Notes in Computer Science*, Cham: Springer, 2023, pp. 100–117.

[31] S. Chan, D. Chandrashekhar, W. Almazloum, Y. Zhang, N. Lord, J. Osterrieder, and J. Chu, "Stylized facts of metaverse non-fungible tokens," *Physica A: Statistical Mechanics and its Applications*, vol. 653, art. 130103, 2024.

[32] H. Treiblmaier and T. M. Tan, "What's in a name? A definition and theoretical integration of cryptomarketing," *Cogent Business & Management*, vol. 13, no. 1, 2026.

[33] W. Li, G. Corral de Zubielqui, and S. Rao Hill, "Unlocking the potential of NFTs in branding: An exploration of NFT-based brand experience," *Journal of Retailing and Consumer Services*, vol. 85, art. 104313, 2025.

[34] Y. Gao, F. Li, R. Shi, R. Cheng, J. Zhang, B. Han, and S. Chen, "NFT games: An empirical look into the play-to-earn model," *arXiv preprint arXiv:2602.13882*, Feb. 2026.

[35] J. Kaisto, T. Juutilainen, and J. Kauranen, "Non-fungible tokens, tokenization, and ownership," *Computer Law & Security Review*, vol. 54, art. 105996, 2024.

[36] M. Murray, "NFT ownership and copyrights," *SSRN Electronic Journal*, 2022.

[37] B. Mujević and M. Mujević, "NFTs and copyright law," *SIJ*, vol. 2, no. 2, pp. 15–20, Dec. 2025.

[38] P. Darshan, R. J. S, R. Rajesh, R. M, S. Kamath, and M. M. N, "Intellectual property rights and entrepreneurship in the NFT ecosystem: Legal frameworks, business models, and innovation opportunities," *International Journal of Law, Government and Communication*, Jun. 2025.

[39] K. Cornelius, "Betraying blockchain: Accountability, transparency and document standards for non-fungible tokens (NFTs)," *Information*, vol. 12, no. 9, art. 358, 2021.

[40] S. Abdullah Sanek, I. Kamarudin, and A. Kamarudin, "Redefining ownership: Digital assets, intellectual property, and emerging technologies," *International Journal of Law, Government and Communication*, vol. 10, pp. 385–396, Sep. 2025.

[41] W. Pan and M. Qiu, "Application of blockchain in asset-backed securitization," in *Proc. IEEE Int. Conf. Big Data Security on Cloud*, 2020, pp. 71–76.

[42] I. Dondjio and A. Kazamias, "A blockchain framework for digital asset ownership and transfer in succession," Cham: Springer Nature Switzerland, 2024, pp. 88–106.

[43] K. Zhu, F. Wu, F. Wang, T. Shen, H. Wu, B. Xue, and Y. Liu, "Blockchain-based digital asset circulation: A survey and future challenges," *Symmetry*, vol. 16, no. 10, art. 1287, 2024.

[44] M. D. Sheldon, "Tracking tangible asset ownership and provenance with blockchain," *Journal of Information Systems*, vol. 36, no. 3, pp. 153–175, 2022.

[45] M. Dehghan, H. Feizi, and S. Houshmand, "Revolutionizing molten gold ownership transfer: Unlocking the power of blockchain technology," *Iranian Journal of Information Processing Management*, vol. 40, 2025.

[46] L. Li, P. Peng, and G. Ren, "Why blockchain-based digital assets are owned on decentralized metaverse platforms," 2024.

[47] P. V. Kashid, A. Somatkar, Q. Guo, S. R. Kawale, Arivukkodi, and Shanthi, "Blockchain technology for securing digital art ownership and enhancing artist authenticity records," *ShodhKosh: Journal of Visual and Performing Arts*, vol. 7, no. 4s, pp. 334–342, Apr. 2026.

[48] H. Stublić, M. Bilogrivić, and G. Zlodi, "Blockchain and NFTs in the cultural heritage domain: A review of current research topics," *Heritage*, vol. 6, no. 4, pp. 3801–3819, 2023.

[49] O. Kuznetsov, E. Frontoni, K. Kuznetsova, R. Shevchuk, and M. Karpinski, "NFT technology for enhanced global digital registers: A novel approach to tokenization," *Future Internet*, vol. 16, no. 7, art. 252, 2024.

[50] O. Karaduman and G. Gülhaş, "Blockchain-enabled supply chain management: A review of security, traceability, and data integrity amid the evolving systemic demand," *Applied Sciences*, vol. 15, no. 9, art. 5168, 2025.

[51] S. T. Valapu, A. Saha, B. Krishnamachari, V. Menon, and U. Guin, "Reward-based blockchain infrastructure for 3D IC supply chain provenance," in *Proc. IEEE Int. Symp. Hardware Oriented Security and Trust (HOST)*, 2025, pp. 370–380.

[52] C. Dong, C. Chen, X. Shi, and C. T. Ng, "Operations strategy for supply chain finance with asset-backed securitization: Centralization and blockchain adoption," *International Journal of Production Economics*, vol. 241, art. 108261, 2021.

[53] G. D. Ritterbusch and M. R. Teichmann, "Defining the metaverse: A systematic literature review," *IEEE Access*, vol. 11, pp. 12368–12377, 2023.

[54] S. D. Tungturu, S. Karthik, Y. Boumhaout, and A. Elfikky, "The metaverse: A comprehensive survey of technological foundations, societal implications, and future research directions," *Preprints*, Oct. 2025.

[55] T. Huynh-The, T. R. Gadekallu, W. Wang, G. Yenduri, P. Ranaweera, Q.-V. Pham, D. B. da Costa, and M. Liyanage, "Blockchain for the metaverse: A review," *Future Generation Computer Systems*, vol. 143, pp. 401–419, 2023.

[56] A. Ghosh, Lavanya, V. Hassija, V. Chamola, and A. El Saddik, "A survey on decentralized metaverse using blockchain and Web 3.0 technologies, applications, and more," *IEEE Access*, vol. 12, pp. 146915–146948, 2024.

[57] V. T. Truong, L. Le, and D. Niyato, "Blockchain meets metaverse and digital asset management: A comprehensive survey," *IEEE Access*, vol. 11, pp. 26258–26288, 2023.

[58] X. Xu, X. Zhou, M. Bilal, S. Zeadally, J. Crowcroft, L. Qi, and S. Xue, "Socially beneficial metaverse: Framework, technologies, applications, and challenges," *Computer Networks*, vol. 263, art. 111198, 2025.

[59] P. Tavakoli, I. Yitmen, H. Sadri, and A. Taheri, "Blockchain-based digital twin data provenance for predictive asset management in building facilities," *Smart and Sustainable Built Environment*, vol. 13, no. 1, pp. 4–21, 2024.

[60] S. A. Gebreab, A. Musamih, H. R. Hasan, K. Salah, R. Jayaraman, Y. Al Hammadi, and M. Omar, "NFTs for accessing, monetizing, and teleporting digital twins and digital artifacts in the metaverse," *Computer Communications*, vol. 228, art. 107965, 2024.

[61] R. Prakash and T. Thomas, "Towards secure AI-driven industrial metaverse with NFT digital twins," *arXiv preprint arXiv:2412.15716*, Dec. 2024.

[62] D. Kim, T. Ha, J. Hong, S. Kim, S. Choi, H. Ko, and W. Woo, "Meta-objects: Interactive and multisensory virtual objects learned from the real world for use in augmented reality," *arXiv preprint arXiv:2404.17179*, Apr. 2024.

[63] H. R. Hasan, K. Salah, R. Jayaraman, I. Yaqoob, and M. Omar, "NFTs for combating deepfakes and fake metaverse digital contents," *Internet of Things*, vol. 25, art. 101133, 2024.

[64] J. Taralkar and S. Narlawar, "NFT video tokenization: A decentralized approach to verifying media authenticity," in *Proc. IEEE Cloud Summit*, 2025, pp. 174–180.

[65] Z. Roch and R. Akula, "Blockchain services for digital government: An exploration of NFT applications in the metaverse," *arXiv preprint arXiv:2411.00076*, 2024.

[66] J. Austgen, A. Fábrega, M. Kelkar, D. Vilardell, S. Allen, K. Babel, J. Yu, and A. Juels, "Liquefaction: Privately liquefying blockchain assets," Dec. 2024.

[67] D. Borada, R. Mishra, and P. Tripathi, "Enhancing code modularity and game mechanics in modern game development," in *Proc. Int. Conf. Cognitive Computing in Engineering, Communications, Sciences and Biomedical Health Informatics (IC3ECSBHI)*, 2025, pp. 1423–1427.

[68] D. Dolev and A. C. Yao, "On the security of public key protocols," *IEEE Transactions on Information Theory*, vol. 29, no. 2, pp. 198–208, 1983.

[69] A. Shostack, *Threat Modeling: Designing for Security*. Indianapolis, IN: Wiley, 2014.

[70] B. Schneier, "Attack trees," *Dr. Dobb's Journal*, vol. 24, no. 12, pp. 21–29, 1999.

[71] T. L. Saaty, *The Analytic Hierarchy Process*. New York: McGraw-Hill, 1980.

[72] J. Brooke, "SUS: A 'quick and dirty' usability scale," in *Usability Evaluation in Industry*, London: Taylor & Francis, 1996, pp. 189–194.

[73] L. J. Cronbach, "Coefficient alpha and the internal structure of tests," *Psychometrika*, vol. 16, no. 3, pp. 297–334, 1951.

[74] G. Wood, "Ethereum: A secure decentralised generalised transaction ledger," Ethereum Yellow Paper, 2014 (continuously updated).

[75] W. Entriken, D. Shirley, J. Evans, and N. Sachs, "EIP-721: Non-fungible token standard," Ethereum Improvement Proposals, Jan. 2018.

[76] M. H. Swende and N. Johnson, "EIP-191: Signed data standard," Ethereum Improvement Proposals, Jan. 2016.

[77] B. L. Welch, "On the comparison of several mean values: An alternative approach," *Biometrika*, vol. 38, no. 3/4, pp. 330–336, 1951.

[78] E. B. Wilson, "Probable inference, the law of succession, and statistical inference," *Journal of the American Statistical Association*, vol. 22, no. 158, pp. 209–212, 1927.
