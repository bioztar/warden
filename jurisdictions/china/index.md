<!-- last checked: 2027-01-02 -->
# China

Mainland data and security law, with short separate pages for
[Hong Kong](hong-kong.md), [Macao](macao.md) and [Taiwan](taiwan.md). Correct as of
**2 January 2027**. A summary for software teams, not legal advice. The original-language text
is authoritative. Law about AI is in [`EU-AI-Act`](https://github.com/bioztar/EU-AI-Act).

## In short

- Three laws bind almost any software company touching China: the Cybersecurity Law (amended
  from 1 January 2026), the Data Security Law and the Personal Information Protection Law, with
  the Network Data Security Management Regulations adding detail since 2025.
- PIPL reaches abroad: selling to, or analysing the behaviour of, people in China is enough.
- There is no "legitimate interests" basis; many steps need **separate** consent.
- For firms that are not critical infrastructure operators, sending personal data abroad needs
  no filing below 100,000 people a year if no sensitive or important data is included; above
  that, or with sensitive or important data, a contract, certification or government
  assessment is generally needed (exemptions in [cross-border](cross-border.md)).
- Incidents graded "larger" or worse must be reported within **4 hours** (1 hour for critical
  infrastructure) since November 2025.
- Near-term: year-counters for exports restarted on 1 January; minors' audit reports are due by
  the end of January.

## Files

| File | Covers |
|---|---|
| [personal-information.md](personal-information.md) | PIPL, audits, filings, minors, facial recognition, small controllers, apps |
| [data-security.md](data-security.md) | Data Security Law, network data rules, important data, sector rules, standards |
| [cybersecurity.md](cybersecurity.md) | Cybersecurity Law, MLPS, critical infrastructure, reviews, police inspection, incidents, vulnerabilities, product labels |
| [cross-border.md](cross-border.md) | Export routes, thresholds, assessment, contract, certification, Greater Bay Area |
| [hong-kong.md](hong-kong.md), [macao.md](macao.md), [taiwan.md](taiwan.md) | Short separate sections |
| [sources.md](sources.md) | Every official page opened |

## Dates to act on

| When | What | Where |
|---|---|---|
| 1 January 2027 | Cumulative cross-border counts start again from zero | [cross-border](cross-border.md) |
| 1 January 2027 | Mandatory standards apply: erasing data from electronic products (GB 46864-2025) and children's watches (GB 46859-2025) | [data security](data-security.md#standards) |
| 1 January 2027 | Telecom industry standard YD/T 7524-2026 on users' personal information (*voluntary*) | [data security](data-security.md#standards) |
| by 15 January 2027 | Yearly data-security assessment report: central-bank business (important data), banking and insurance | [sector rules](data-security.md#sector-rules) |
| by end of January 2027 | Minors' personal-information audit report for 2026 | [minors](personal-information.md#minors) |
| 1 February 2027 | Several recommended cybersecurity standards apply, including incident management (GB/T 20985) | [data security](data-security.md#standards) |
| each year | Important-data risk assessment; file within 20 working days of finishing | [data security](data-security.md#important-data) |
| by 15 December each year | Automotive important-data annual report | [sector rules](data-security.md#sector-rules) |

## Overview (mainland)

| Instrument | Type | Status | Key date | Who it binds | Official text |
|---|---|---|---|---|---|
| Cybersecurity Law, amended | Law | In force | 1 Jun 2017; amendments 1 Jan 2026 | Network operators, product providers, CII | [cac](https://www.cac.gov.cn/2025-12/29/c_1768735112911946.htm) |
| Data Security Law | Law | In force | 1 Sep 2021 | Anyone processing data | [cac](https://www.cac.gov.cn/2021-06/11/c_1624994566919140.htm) |
| Personal Information Protection Law | Law | In force | 1 Nov 2021 | Controllers, including abroad | [cac](https://www.cac.gov.cn/2021-08/20/c_1631050028355286.htm) |
| CII Security Protection Regulations | State Council | In force | 1 Sep 2021 | Designated operators | [cac](https://www.cac.gov.cn/2021-08/17/c_1630785976988160.htm) |
| Minors Online Protection Regulations | State Council | In force | 1 Jan 2024 | Online services, controllers, device makers | [cac](https://www.cac.gov.cn/2023-10/24/c_1699806932316206.htm) |
| Network Data Security Management Regulations | State Council | In force | 1 Jan 2025 | Network data processors | [cac](https://www.cac.gov.cn/2024-09/30/c_1729384452307680.htm) |
| Cybersecurity Review Measures | Rule | In force | 15 Feb 2022 | CII operators, large platforms | [cac](https://www.cac.gov.cn/2022-01/04/c_1642894602182845.htm) |
| Classified protection (MLPS) Measures 2007, with CSL art. 23 | Rule | In force (`VERIFY:` text) | duty since 1 Jun 2017 | Network operators | [police copy](https://gat.xizang.gov.cn/bsfw_3269/bszn/wlaq/wlaqdjbh/201906/t20190611_170397.html) |
| Children's Personal Information Provisions | Rule | In force | 1 Oct 2019 | Controllers of under-14s' data | [cac](https://www.cac.gov.cn/2019-08/23/c_1124913903.htm) |
| Necessary Personal Information for Apps | Rule | In force | 1 May 2021 | App operators | [cac](https://www.cac.gov.cn/2021-03/22/c_1617990997054277.htm) |
| CII Commercial Cryptography Use Provisions | Rule | In force | 1 Aug 2025 | CII operators | [cac](https://www.cac.gov.cn/2025-07/01/c_1753083518894995.htm) |
| Minor-heavy platform identification measures | Rule | In force | 1 Apr 2026 | Large services used by minors | [cac](https://www.cac.gov.cn/2026-02/28/c_1774010730056867.htm) |
| Vulnerability Management Provisions | Rule | In force | 1 Sep 2021 | Product providers, operators, researchers | [cac](https://www.cac.gov.cn/2021-07/13/c_1627761607640342.htm) |
| Cross-border assessment, contract, flow rules | Rules | In force | 2022, 2023, 22 Mar 2024 | Exporters | [cross-border](cross-border.md) |
| Compliance Audit Measures | Rule | In force | 1 May 2025 | Controllers | [cac](https://www.cac.gov.cn/2025-02/14/c_1741233507681519.htm) |
| Facial Recognition Measures | Rule | In force | 1 Jun 2025 | Users of face recognition | [cac](https://www.cac.gov.cn/2025-03/21/c_1744174262156096.htm) |
| Incident Reporting Measures | Rule | In force | 1 Nov 2025 | Network operators | [cac](https://www.cac.gov.cn/2025-09/15/c_1759583017717009.htm) |
| Export Certification Measures | Rule | In force | 1 Jan 2026 | Exporters choosing certification | [cac](https://www.cac.gov.cn/2025-10/17/c_1762449728720008.htm) |
| Network Data Risk Assessment Measures | Rule | In force | 20 Aug 2026 | Important-data processors | [cac](https://www.cac.gov.cn/2026-06/18/c_1783525609815499.htm) |
| Small Controller Simplified Measures | Rule | In force | 1 Sep 2026 | Controllers under 100,000 people | [cac](https://www.cac.gov.cn/2026-07/24/c_1786638889704872.htm) |
| Police Cyberspace Inspection Measures | Rule | In force | 1 Oct 2026 | Operators and processors | [copy](https://pingliang.gov.cn/zfxxgk/fdzdgknr/lzyj/zysjzc/art/2026/art_851c320c89914a2987475eff9fb044ee.html) |
| Cybersecurity Label Measures | Rule, *voluntary* | In force | 1 Jul 2026 | Product makers that opt in | [cac](https://www.cac.gov.cn/2026-04/10/c_1777558393316312.htm) |

## Proposed or pending

All **Proposed**: no duty yet.

- **Large personal-information handlers provisions** (CAC draft, 7 August 2026, comments closed
  7 September 2026): designation for handlers of 10 million people or more that meet further
  criteria; domestic storage and data-centre conditions; impact assessments filed for risky
  launches. Effective date blank.
  [Draft](https://www.cac.gov.cn/2026-08/07/c_1787851071612596.htm). It merges two earlier
  drafts, including the
  [large-platform one](https://www.cac.gov.cn/2025-11/22/c_1765543463511624.htm).
- **Internet application personal-information rules** (CAC draft, 10 January 2026): covers apps,
  SDKs, app stores and device makers; permissions only at time of use; account closure in
  15 working days. Effective date blank.
  [Draft](https://www.cac.gov.cn/2026-01/10/c_1769603446094128.htm)
- **Classified protection regulation** and **cybercrime prevention law**: on the
  [State Council 2026 plan](https://www.gov.cn/gongbao/2026/issue_12746/202605/content_7069432.html)
  as to be drafted or submitted.
- **Second catalogue of labelled products** (smart door locks, smart speakers, children's
  smartwatches): comments closed 20 December 2026.
  [Draft](https://www.cac.gov.cn/2026-11/20/c_1796931132798351.htm)

## Blocked, repealed or lapsed

- The Police Internet Security Supervision and Inspection Provisions (MPS Order 151, 2018) were
  repealed on 1 October 2026 by MPS Order 176.
- The two-year validity of export assessments and the 2022/2023 volume thresholds were
  overtaken on 22 March 2024 by the Flow Provisions (art. 13).
- No injunction, repeal or postponement of the instruments in the overview was found.
  `ASSUMED:` no amendment where a search found none; the national law database was not read.

## Could not verify

- The Ministry of Public Security page for Order 176 refused automated access (HTTP 521); a
  local government copy was used.
- The market regulator's page listing national standards effective 1 January 2027 refused
  access (HTTP 403). The standards search shows ten results a query. `VERIFY:` whether privacy
  or security standards beyond those found took effect that day.
- The MIIT page on the automotive export guide and the MIIT copy of the 2007 classified
  protection measures refused access (HTTP 403).
- Standard texts were not read; numbers, status and dates come from the SAMR standards search.
- `VERIFY:` police-industry data-security standards (including GA/T 2380, 2381, 2394 and
  2395) that search results showed as effective 1 June 2026; no official page for them was read.
- Attachments in PDF: the standard contract, the audit forms for small controllers.
- Sector rules for health, telecom consumer services, mapping and credit reporting, and local
  (provincial) data rules, were not covered.

## Check next

- End of January 2027: any change to the minors' filing; any final version of the large-handler
  or app rules.
- The 2027 legislative plans (NPC Standing Committee and State Council) for PIPL, DSL or
  telecom law changes.
- Hong Kong: the PDPO bill (48-hour breach notice proposed) and the Commissioner's practical
  guide due in the first quarter of 2027.
- Taiwan's commencement order for the 2025 amendments.
