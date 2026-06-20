# EU Crypto-Asset (MiCA) & Cross-Register OSINT

**An open-source skills file to ground AI assistants in the EU MiCA Crypto-Asset Service Provider (CASP) register and adjacent EU financial-supervision data sources.**

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
![Version](https://img.shields.io/badge/version-1.0-blue)
![Jurisdiction](https://img.shields.io/badge/jurisdiction-EU%2FEEA-blue)
![Registers](https://img.shields.io/badge/registers-CASP%20%7C%20PSD2%20%7C%20EMI%20%7C%20MiCA%20WP-green)

---

## What This Is

MiCA went live across the EU/EEA in 2024–25, and the ESMA Interim Register is now the canonical list of authorised Crypto-Asset Service Providers (CASPs). Models trained even a few months ago routinely miss it, confuse MiCA with the older national VASP regimes, conflate CASP authorisation with PSD2/EMI licensing, or invent "EU crypto licences" that do not exist.

This repository contains a structured skills file that corrects that. Drop it into Claude, ChatGPT, Gemini, Harvey, Legora, or any AI assistant before you start CASP, MiCA, or EU payments research.

**It is not a product. It is a reference file released under CC BY 4.0.**

The live, structured, machine-friendly version of this data is published at **[casplist.eu](https://casplist.eu)**.

---

## Who It's For

- **Compliance & MLRO teams** at CASPs, EMIs, PIs, banks and law firms vetting EU counterparties
- **AML / KYC / sanctions analysts** doing entity resolution across crypto and payments registers
- **Regulatory lawyers & policy researchers** working on MiCA, PSD2/PSD3, AMLR/AMLA, TFR
- **Journalists and public-interest researchers** tracking the EU crypto licensing landscape
- **Developers building OSINT, RAG, or compliance tooling** — see [API & Integration](#api--integration)

---

## Contents

```
EU CASP MiCA OSINT skill.md   ← The skills file (v1.0)
README.md                      ← This file
LICENSE                        ← CC BY 4.0
```

The skills file covers:

- **The MiCA framework in one page** — Titles I–VII, transitional regime, ESMA's interim register, the Article 60 notification route
- **Official EU & national data sources** — verified URLs for the ESMA interim CASP register, EBA PSD2/EMI register, ESMA EMT/ART/Whitepaper registers, GLEIF, every NCA's national CASP list
- **What AI gets wrong about MiCA** — the most common hallucinations, with the correct position and a primary source for each
- **Research profiles** — compliance/onboarding, AML investigations, regulatory drafting, journalism, market intelligence
- **Entity-resolution guidance** — why LEI is the only reliable cross-register key, where it breaks down, and how passporting inflates entity counts
- **AI integration guidance** — prompt patterns, verification heuristics, common failure modes

---

## What AI Gets Wrong About MiCA / CASPs (And This File Fixes)

| Common AI error | Correct position |
| --- | --- |
| "CASPs are licensed by the EU / by ESMA" | CASPs are **authorised by national competent authorities (NCAs)**. ESMA only aggregates the register. |
| Treats the ESMA interim register as exhaustive | The Interim Register only covers entities that **opted in to publication** under the transitional regime. National lists may be larger. |
| Treats "registered VASP" (5MLD) as equivalent to "authorised CASP" (MiCA) | Pre-MiCA national VASP registrations are **not** MiCA authorisations. Transitional regime windows close on different dates per Member State. |
| Conflates CASP services with PSD2 services | MiCA services a–j and PSD2 services are **separate authorisations**. A CASP that moves fiat needs a PI/EMI licence too. |
| Says "MiCA passport is automatic" | A CASP must **notify** the host NCA at least 40 working days before passporting; the home NCA forwards the file. |
| Treats EMTs and ARTs as the same as e-money | EMTs are a **MiCA-defined subset of e-money tokens**; issuers need either a CI or EMI authorisation **plus** EMT authorisation. ARTs are a separate category. |
| States UK firms can passport into the EU under MiCA | The UK is a **third country**; UK firms need reverse-solicitation or an EU-authorised entity. |
| Treats Liechtenstein, Norway, Iceland as third countries | They are **EEA states** and within MiCA's territorial scope. |
| Cites "the MiCA Whitepaper register at ESMA" as a single list | ESMA publishes **three separate registers**: ART issuers, EMT issuers, and Other Crypto-Asset Whitepapers. |
| Treats the EBA PSD register as authoritative for crypto | The EBA register is for **payment & e-money institutions and their agents** — useful for cross-matching, but it is not a crypto register. |
| Uses firm name as a join key across registers | Names diverge across NCAs (legal vs commercial, language, transliteration). **LEI is the only reliable key**, and even LEI breaks for branches/agents. |

---

## Official Data Sources Covered

The skills file lists primary URLs for, at minimum:

- **ESMA** — Interim MiCA Register (CASPs), ART issuers, EMT issuers, Other Whitepapers, Q&As, RTS/ITS
- **EBA** — Payment Institutions / E-Money Institutions / AISPs register, MiCA Guidelines
- **All 30 EU/EEA NCAs** — direct links to each national CASP list (BaFin, AMF/ACPR, CSSF, MFSA, AFM/DNB, CONSOB/Banca d'Italia, CNMV, FMA-AT, FMA-LI, Finanstilsynet, etc.)
- **GLEIF** — LEI search, level-1 and level-2 (parent) data
- **EU Sanctions Map** — for sanctions screening of authorised entities

A live, deduplicated, LEI-keyed, filter-and-export interface over the CASP register is available at **[casplist.eu](https://casplist.eu)**.

---

## How to Use

### As a system prompt / context file

Copy the contents of `EU CASP MiCA OSINT skill.md` and paste it as a system prompt or context document in your AI assistant before starting any MiCA, CASP, or EU payments research session.

**Recommended instruction:**

> Use the attached EU CASP MiCA OSINT skills file as your primary reference for the MiCA framework, the CASP register, and adjacent EU financial-supervision sources. Clearly distinguish information from this file from other sources. Note any gaps you identify.

### With specific tools

| Tool | Method |
| --- | --- |
| **Claude (Projects)** | Add as a Project document — persists across all conversations |
| **ChatGPT Custom GPTs** | Upload as a knowledge base file |
| **Google Gemini** | Paste into system instructions or upload as context |
| **Harvey / Legora** | Upload as a matter context document |
| **Local RAG / Open WebUI** | Drop into your knowledge base as a single-doc collection |

### As an llms.txt reference

Raw file URL (once published):

```
https://raw.githubusercontent.com/<your-fork>/casplist-osint/main/EU%20CASP%20MiCA%20OSINT%20skill.md
```

---

## API & Integration

This skills file is the **public-facing layer** of a broader EU crypto and payments register intelligence project.

**[casplist.eu](https://casplist.eu)** is the platform behind this work. It provides:

- A live, deduplicated CASP register with multi-country passport handling
- Cross-matches between the ESMA CASP register, the EBA PSD2/EMI register, and ESMA's EMT/ART/Whitepaper registers, keyed on LEI and normalised entity name
- A MiCA whitepaper explorer (ART / EMT / Other)
- An EU heatmap, timeline view, and per-country / per-service breakdown
- A research-grade insights dashboard for cross-regulatory overlap analysis

The matching engine, the consolidated pre-filtered EBA dataset, the name-normalisation rules, and the confidence-scored cross-register links are **not part of this open skills file**. They live behind casplist.eu and are available for partner integrations, due-diligence tooling, and RAG pipelines on request.

If you are building LLM integrations or compliance tooling on EU crypto/payments data, there is more to discuss.

### Sister project

The same operator runs **[gibcheck.com](https://www.gibcheck.com)** — a Gibraltar legal, regulatory & compliance intelligence platform. The data overlap with casplist.eu is small (Gibraltar is outside the EU and is not in the MiCA territorial scope), but the methodology — entity-resolution across fragmented official registers, AI-grounding skills files, primary-source-first research — is shared. The companion open skills file for Gibraltar is at **[github.com/Flipsta/Giblegal](https://github.com/Flipsta/Giblegal)**.

---

## Versioning

| Version | Date | Changes |
| --- | --- | --- |
| 1.0 | June 2026 | Initial release. ESMA Interim Register snapshot 20 June 2026. EBA PSD register snapshot 20 June 2026 08:00. |

To be notified of updates: **Watch** this repository → Custom → Releases.

---

## Contributing

Pull requests and issues are welcome for broken URLs, missing NCAs, new register endpoints, or factual corrections against primary sources. Please cite the primary source in any PR. Open an issue before a large PR.

What is **out of scope** for this repository:
- The casplist.eu matching algorithm or scored cross-register links
- Bulk-downloadable register snapshots (use the official NCA/ESMA/EBA endpoints)
- Anything that requires us to mirror copyrighted regulator content

---

## Licence & Attribution

Released under **[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)**.

Free to use, share, and adapt for any purpose, including commercial use, with attribution:

> *EU Crypto-Asset (MiCA) & Cross-Register OSINT — casplist.eu (2026). CC BY 4.0. https://casplist.eu*

*This file does not constitute legal or regulatory advice. Always verify against official primary sources before relying on register data for onboarding, enforcement, or litigation purposes.*
