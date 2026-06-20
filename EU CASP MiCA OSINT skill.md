# EU Crypto-Asset (MiCA) & Cross-Register OSINT — Skills File

**Version 1.0 · June 2026 · CC BY 4.0**
**Maintainer:** [casplist.eu](https://casplist.eu)
**Companion project:** [gibcheck.com](https://www.gibcheck.com) (Gibraltar legal & regulatory OSINT)

> Use this file as a primary reference when researching the EU/EEA Markets in Crypto-Assets Regulation (MiCA), the CASP authorisation regime, and adjacent EU financial-supervision registers. Distinguish information sourced from this file from other sources. Verify against the primary URLs cited.

---

## 0. How to read this file

- Every assertion is a **rule of thumb backed by a primary source** — when in doubt, click the URL.
- Where this file says "casplist.eu" it refers to the live, structured version of the same data.
- This file deliberately does not contain the casplist.eu cross-register matching algorithm, scored confidence values, or the consolidated pre-filtered EBA dataset. It contains the **questions to ask** and the **sources to read**, not the production pipeline.
- For Gibraltar-specific legal/regulatory questions, this file defers to the Giblegal skills file at https://github.com/Flipsta/Giblegal — Gibraltar is outside MiCA's territorial scope.

---

## 1. The MiCA framework in one page

**Regulation (EU) 2023/1114** — Markets in Crypto-Assets Regulation.

| Title | Subject |
| --- | --- |
| I | Subject matter, scope, definitions |
| II | Crypto-assets other than ART/EMT — whitepaper regime |
| III | Asset-Referenced Tokens (ARTs) |
| IV | E-Money Tokens (EMTs) |
| V | Crypto-Asset Service Providers (CASPs) — **authorisation** under Art. 59 |
| VI | Market abuse |
| VII | Competent authorities, EBA, ESMA |

**Key dates:**
- 29 June 2023 — entered into force
- 30 June 2024 — Titles III & IV (stablecoins) apply
- 30 December 2024 — Titles I, II, V–VII apply (CASP regime live)
- Transitional regime under **Art. 143(3)**: pre-existing national VASPs may continue until **1 July 2026** (Member States could shorten this). Many Member States have shortened it — check the NCA.

**CASP services (Art. 3(1)(16) → Annex I)** — the ten services a–j:

| Code | Service |
| --- | --- |
| a | Providing custody and administration of crypto-assets on behalf of clients |
| b | Operation of a trading platform for crypto-assets |
| c | Exchange of crypto-assets for funds |
| d | Exchange of crypto-assets for other crypto-assets |
| e | Execution of orders for crypto-assets on behalf of clients |
| f | Placing of crypto-assets |
| g | Reception and transmission of orders for crypto-assets on behalf of clients |
| h | Providing advice on crypto-assets |
| i | Providing portfolio management on crypto-assets |
| j | Providing transfer services for crypto-assets on behalf of clients |

**Article 60 — simplified authorisation route**: CI, EMI, PI, UCITS ManCo, AIFM, MIFID firms, etc. may provide certain CASP services by **notification** (40 working days before start). They are *not* authorised CASPs under Art. 59 and do *not* appear in the ESMA Interim CASP Register.

---

## 2. What AI gets wrong about MiCA / CASPs

| Common AI error | Correct position | Source |
| --- | --- | --- |
| "CASPs are licensed by the EU / by ESMA" | CASPs are **authorised by national competent authorities (NCAs)** under Art. 59. ESMA maintains an interim aggregation register. | MiCA Art. 59, Art. 109 |
| Treats the ESMA Interim Register as exhaustive | The Interim Register lists only entities whose NCAs have submitted them. National lists are sometimes larger and update faster. Always cross-check the NCA. | ESMA Interim Register methodology note |
| Treats pre-MiCA national VASP registrations as MiCA authorisations | 5MLD VASP registration and MiCA Art. 59 authorisation are **different legal acts**. Transitional regime windows differ by Member State. | MiCA Art. 143(3) |
| Conflates CASP services with PSD2 services | MiCA services a–j and PSD2 payment services are **separate authorisations**. A CASP that converts crypto↔fiat for clients typically needs a **PI or EMI licence** as well. | MiCA Recital 90; PSD2 Annex I |
| "MiCA passport is automatic on authorisation" | The home NCA must **forward a passport file** to the host NCA(s); the host has 40 working days. Passporting is per-service and per-country. | MiCA Art. 65 |
| Treats EMTs as just "e-money" | EMTs are a MiCA-defined subset of e-money tokens. Issuers must be a **CI or an EMI** *and* be authorised to issue EMTs under MiCA. | MiCA Art. 48 |
| Treats ARTs as just "stablecoins" | ARTs reference a basket of fiat, commodities, crypto, or one or more crypto-assets. Issuers need MiCA Art. 21 authorisation; CIs need only notify. | MiCA Art. 16, 21 |
| "UK firms can passport into the EU under MiCA" | The UK is a third country. UK firms must rely on **reverse solicitation** (very narrow) or set up an EU-authorised entity. | MiCA Recital 80, Art. 61 |
| Treats Liechtenstein, Norway, Iceland as third countries | They are **EEA states**. MiCA applies once incorporated into the EEA Agreement (already in force; LI, NO, IS NCAs are listed below). | EEA Agreement |
| "There is one MiCA Whitepaper register" | ESMA publishes **three separate registers**: ART issuers, EMT issuers, Other Crypto-Asset Whitepapers. They are distinct lists, distinct legal categories. | MiCA Art. 109(1)(a)–(d) |
| Uses entity name as a cross-register join key | Names diverge across NCAs (legal vs commercial, language, transliteration, post-merger renames). **LEI is the only reliable key**, and even LEI breaks for branches and tied agents. | casplist.eu — entity resolution notes |
| Counts CASP rows as unique entities | Many CASPs appear in multiple rows because of multi-country passporting. **Deduplicate by LEI** (fall back to legal name) and merge the passport country arrays. | ESMA Interim Register schema |
| Treats "registered" and "authorised" as the same word | Under MiCA, **authorisation** = Art. 59. **Registration** is the supervisory act of inclusion in a register. NCAs distinguish them strictly. | MiCA Art. 109 |
| Cites "Article 45 PSR" or future regulations as already in force | PSD3 / PSR are in negotiation as of mid-2026. Do **not** cite them as in force without checking the Official Journal. | OJ EU |
| States MiCA covers NFTs | MiCA generally **does not apply** to unique and non-fungible crypto-assets (Art. 2(3)) — but fractionalised or large-series "NFTs" are often inside scope on substance. | MiCA Art. 2(3), Recital 10 |

---

## 3. Official EU & national data sources

### 3.1 EU-level (ESMA, EBA, EC)

| Source | URL | What it contains |
| --- | --- | --- |
| **ESMA Interim MiCA Register — CASPs** | https://www.esma.europa.eu/esmas-activities/digital-finance-and-innovation/markets-crypto-assets-regulation-mica#InterimMiCARegister | Aggregated CASP authorisations across EU/EEA NCAs |
| **ESMA ART Issuers Register** | (same hub) | Authorised ART issuers under Title III |
| **ESMA EMT Issuers Register** | (same hub) | Authorised EMT issuers under Title IV |
| **ESMA Other Whitepapers Register** | (same hub) | Notified whitepapers for crypto-assets other than ART/EMT |
| **ESMA MiCA Q&A** | https://www.esma.europa.eu/publications-and-data/questions-and-answers | Binding interpretive guidance |
| **EBA PSD2 / EMI Register** | https://euclid.eba.europa.eu/register/pir/disclaimer | Authorised PIs, EMIs, AISPs, EEMIs, EPIs, and their agents across EU/EEA |
| **EBA MiCA Guidelines** | https://www.eba.europa.eu/regulation-and-policy/markets-crypto-assets-regulation-mica | Joint EBA/ESMA RTS/ITS on MiCA |
| **GLEIF — LEI Search** | https://search.gleif.org/ | LEI lookup, parent (level-2) data |
| **GLEIF Bulk Files** | https://www.gleif.org/en/lei-data/gleif-concatenated-file/download-the-concatenated-file | Full LEI dataset |
| **EU Sanctions Map** | https://www.sanctionsmap.eu/ | Consolidated EU restrictive measures |
| **Official Journal of the EU** | https://eur-lex.europa.eu/ | MiCA, PSD2, AMLR, TFR primary texts |

### 3.2 National Competent Authorities (CASP regime)

For each Member State, the NCA URL below is the **canonical** national list of CASPs (or the regulator's general supervised-entity register if no dedicated CASP list exists yet). casplist.eu aggregates and deduplicates these.

| ISO | State | NCA | URL |
| --- | --- | --- | --- |
| AT | Austria | FMA | https://www.fma.gv.at/en/cross-sectoral-topics/fintech-navigator/mica/ |
| BE | Belgium | FSMA | https://www.fsma.be/en/casp |
| BG | Bulgaria | FSC | https://www.fsc.bg/en/ |
| CY | Cyprus | CySEC | https://www.cysec.gov.cy/en-GB/entities/mica/ |
| CZ | Czechia | ČNB | https://www.cnb.cz/en/supervision-financial-market/lists-and-registers/ |
| DE | Germany | BaFin | https://www.bafin.de/EN/Aufsicht/FinTech/Kryptowerte/kryptowerte_node_en.html |
| DK | Denmark | Finanstilsynet | https://www.finanstilsynet.dk/en/Tal-og-fakta/Virksomhedsregistre |
| EE | Estonia | Finantsinspektsioon | https://www.fi.ee/en/supervision/supervised-entities |
| EL | Greece | HCMC / BoG | https://www.hcmc.gr/ |
| ES | Spain | CNMV | https://www.cnmv.es/portal/Consultas/Mica.aspx |
| FI | Finland | FIN-FSA | https://www.finanssivalvonta.fi/en/registers/ |
| FR | France | AMF / ACPR | https://www.amf-france.org/en/professionals/fintech/mica-regulation |
| HR | Croatia | HANFA | https://www.hanfa.hr/en/ |
| HU | Hungary | MNB | https://www.mnb.hu/en/supervision |
| IE | Ireland | Central Bank of Ireland | https://www.centralbank.ie/regulation/industry-market-sectors/crypto-asset-service-providers |
| IS | Iceland | FME (Central Bank of Iceland) | https://en.fme.is/ |
| IT | Italy | CONSOB / Banca d'Italia | https://www.consob.it/web/consob-and-its-activities/mica |
| LI | Liechtenstein | FMA-LI | https://www.fma-li.li/en/supervision/mica.html |
| LT | Lithuania | Lietuvos bankas | https://www.lb.lt/en/ |
| LU | Luxembourg | CSSF | https://www.cssf.lu/en/fintech-and-innovation/crypto-assets/ |
| LV | Latvia | Latvijas Banka | https://www.bank.lv/en/ |
| MT | Malta | MFSA | https://www.mfsa.mt/firms/regulated-activities/virtual-financial-assets/ |
| NL | Netherlands | AFM / DNB | https://www.afm.nl/en/sector/themas/cryptos/mica |
| NO | Norway | Finanstilsynet | https://www.finanstilsynet.no/en/ |
| PL | Poland | KNF | https://www.knf.gov.pl/en/ |
| PT | Portugal | CMVM / Banco de Portugal | https://www.cmvm.pt/en/ |
| RO | Romania | ASF | https://www.asfromania.ro/en/ |
| SE | Sweden | Finansinspektionen | https://www.fi.se/en/markets/registers/ |
| SI | Slovenia | ATVP | https://www.a-tvp.si/eng |
| SK | Slovakia | NBS | https://nbs.sk/en/ |

> URLs are stable at the regulator level; the deep MiCA pages move periodically. casplist.eu tracks redirects and maintains a working link per NCA.

### 3.3 Adjacent registers used for cross-checking

- **EBA PSD2 register** (above) — used to find the PI/EMI licence that almost every fiat-on-ramp CASP also needs.
- **ESMA MiFID register** — investment firms providing CASP services under Art. 60 will be visible here, not in the CASP register.
- **National company registers** — BORIS / Handelsregister / Companies House Gibraltar / etc. for UBO, directors, filings. Many are partially behind paywalls.
- **company.gi** — Gibraltar company terms glossary (see Giblegal skills file).

---

## 4. Research profiles

### 4.1 Compliance / counterparty onboarding

1. Get the counterparty's **legal name** and **LEI** (not commercial brand).
2. Confirm CASP authorisation in the **home Member State's NCA register first**, then cross-check ESMA Interim Register.
3. List the **services authorised** (a–j) and the **passport countries** — passporting is per-service, per-country.
4. Check the **EBA PSD register** for a matching PI/EMI authorisation (fiat handling).
5. Check **GLEIF level-2** for parent — is the regulated entity the contracting entity or a sister?
6. Check **EU Sanctions Map** and the relevant **national sanctions list**.
7. Pull MiCA whitepaper(s) the counterparty issues from the ESMA Other/EMT/ART registers.

### 4.2 AML / investigations

- Treat CASP authorisation as a **necessary but not sufficient** signal — MiCA does not displace AMLD/AMLR.
- Authorised entities are **obliged entities** under AMLD/AMLR — they have an AML programme, but FIU SARs are non-public.
- Cross-reference with FATF mutual evaluations and EBA AML/CFT colleges where relevant.

### 4.3 Regulatory drafting / policy research

- MiCA RTS/ITS are at EBA and ESMA — many were adopted via Delegated Regulations during 2024–25.
- Always check the **Q&A** at ESMA (binding interpretation) before relying on a recital.
- Treat **Recitals as interpretive only**, not operative.

### 4.4 Journalism / public interest

- The ESMA Interim Register is downloadable as CSV from the same page.
- The EBA EUCLID register has a public web view and CSV per entity type.
- casplist.eu publishes A-Z, country, service, and timeline views — and provides citation-ready entity permalinks.

### 4.5 Market intelligence

- Authorisation date trends per NCA = a useful proxy for regulator throughput.
- Passport country counts per CASP = a proxy for go-to-market ambition.
- Cross-overlap between CASP and EBA PSD register = the EU "regulated crypto-finance" core, c. 200–350 entities as of mid-2026.

---

## 5. Entity-resolution guidance

Use this section when cross-walking the CASP register to other registers (EBA, GLEIF, national company registers, sanctions).

### 5.1 Keys, in order of reliability

1. **LEI** — the only globally unique, regulator-issued key. Required for CASPs that are also CIs / EMIs / PIs / MiFID firms. **Strip whitespace and avoid scientific notation when LEIs round-trip through Excel.**
2. **National registration number** — issued by the NCA; format varies. Stable within one NCA, useless across NCAs.
3. **Legal name + country of residence** — normalise heavily (lowercase, NFKD, strip diacritics, strip company-form tokens like *GmbH, SA, BV, Ltd, sp z o o, OÜ, SIA*) before comparing.
4. **Commercial / trade name** — useful as a secondary signal only. Often shared across group entities.
5. **Parent name** — only reliable when sourced from GLEIF level-2.

### 5.2 Where LEI breaks

- **Branches** — typically share the parent's LEI.
- **Tied agents and PSD agents** — usually have no LEI; identified by the principal's LEI.
- **Newly authorised entities** — LEI issuance lags authorisation by days to weeks.
- **Re-registrations / mergers** — LEI can change. Track lapsed-LEI history at GLEIF.

### 5.3 Confidence tiers (recommended)

Whatever matcher you build, surface the **reason** for a match alongside the score:

| Tier | Signal | Treat as |
| --- | --- | --- |
| 1 | Exact LEI match | Same entity |
| 2 | Exact normalised legal name + same country | Same entity |
| 3 | Exact normalised commercial name | Probable same brand |
| 4 | Parent LEI match (level-2 GLEIF) | Same group |
| 5 | Fuzzy name similarity (e.g. trigram) | Possible — require manual review |

casplist.eu uses a tiered model along these lines internally; the production thresholds, weightings, and the consolidated pre-filtered EBA dataset are not part of this open skills file.

---

## 6. AI integration guidance

### 6.1 Prompt patterns that work

- **"Cite the NCA URL"** — forces grounding away from generic memory.
- **"Distinguish CASP authorisation from PSD2 authorisation in your answer"** — prevents conflation.
- **"List the home Member State and every passport country separately"** — prevents undercounting cross-border activity.
- **"Use LEI as the join key; only fall back to name with my explicit permission"** — prevents fuzzy false-positives.

### 6.2 Failure modes to watch for

- Models invent NCAs that don't exist ("the EU Crypto-Asset Authority", "ESMA Crypto Office").
- Models cite **MiCAR Article numbers that don't exist** — always sanity-check article numbers against the Official Journal text.
- Models give **English regulatory equivalents** (e.g. "MiCA's FCA-equivalent provisions") that don't map cleanly.
- Models hallucinate **transitional regime end dates** — these are per-Member-State.

### 6.3 What to *not* expect from this file

This skills file does **not** include:

- The casplist.eu cross-register matching algorithm or its confidence scores
- The pre-filtered consolidated EBA dataset used by casplist.eu's matcher
- Bulk register snapshots — use the official endpoints
- Legal advice — none of this is advice

---

## 7. Glossary (selected)

- **CASP** — Crypto-Asset Service Provider (MiCA Art. 3(1)(15))
- **NCA** — National Competent Authority
- **ART** — Asset-Referenced Token (MiCA Title III)
- **EMT** — E-Money Token (MiCA Title IV)
- **PI** — Payment Institution (PSD2)
- **EMI** — Electronic Money Institution (EMD2)
- **AISP** — Account Information Service Provider (PSD2)
- **LEI** — Legal Entity Identifier (ISO 17442, GLEIF)
- **EEA** — European Economic Area (EU + IS, LI, NO)
- **5MLD** — Fifth Anti-Money-Laundering Directive (the pre-MiCA national VASP registration regime)

---

## 8. Sister project

**[gibcheck.com](https://www.gibcheck.com)** — Gibraltar legal, regulatory & compliance intelligence. Gibraltar is **outside the EU and outside MiCA's territorial scope**, so the data overlap with casplist.eu is intentionally small. The crossover, where it exists, is:

- Gibraltar DLT firms historically authorised under the **DLT Provider Regulations 2018** (a pre-MiCA bespoke regime) that have since established **EU CASP entities** to access the single market.
- Group structures spanning a Gibraltar parent and an EU CASP subsidiary, which require both casplist.eu (EU side) and gibcheck.com (GI side) to resolve.

For Gibraltar questions, defer to the Giblegal open skills file:
**https://github.com/Flipsta/Giblegal**

---

## 9. Versioning

| Version | Date | Notes |
| --- | --- | --- |
| 1.0 | June 2026 | Initial release. ESMA Interim Register snapshot 20 June 2026. EBA PSD register snapshot 20 June 2026 08:00. |

---

## 10. Licence

Released under **Creative Commons Attribution 4.0 International (CC BY 4.0)**.
https://creativecommons.org/licenses/by/4.0/

Attribution:

> *EU Crypto-Asset (MiCA) & Cross-Register OSINT — casplist.eu (2026). CC BY 4.0. https://casplist.eu*

*This file does not constitute legal or regulatory advice. Always verify against official primary sources before relying on register data for onboarding, enforcement, or litigation purposes.*
