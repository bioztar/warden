<!-- last checked: 2027-01-02 -->
# China (mainland): cybersecurity

Overview and deadlines: [index](index.md). The Chinese text is authoritative; the summaries
here are our own and unofficial. Money is in renminbi (RMB).

## Cybersecurity Law (as amended 2025)

- **Status:** In force since 1 June 2017 (art. 81); amendments adopted 28 October 2025 in force
  since **1 January 2026**. Article numbers below are the **new** numbering; older guidance
  cites different numbers.
- **Scope:** building, running, maintaining and using networks in China (art. 2). Liability for
  foreign parties whose activities endanger China's cybersecurity, with possible asset freezes
  (art. 77). A "network operator" is any network owner, manager or service provider (art. 78).
- **Duties by role:**
  - Network operators: classified protection duties, a named security lead, anti-attack
    measures, monitoring, **logs kept at least six months**, data classification, backup and
    encryption (art. 23); incident plan and reporting (art. 27); real-identity verification for
    access, domain, phone, publishing and messaging services (art. 26).
  - Product and service providers: meet mandatory standards, no malware, fix flaws at once,
    tell users and report; keep providing security maintenance for the promised period; tell
    users about data collection and get consent (art. 24).
  - Catalogued critical network equipment and security products: certification or testing
    before sale (art. 25).
  - Personal information: follow this law, the Civil Code and PIPL (art. 42); collection rules,
    security, breach notice, correction and deletion (arts. 43–45).
  - Stop and record unlawful content and report it (art. 49); complaints channel and
    cooperation with inspections (art. 51). Technical support to police and state security
    (art. 30).
  - New art. 20: state support for AI with risk assessment and safety oversight; the AI rules
    themselves are in [`EU-AI-Act`](https://github.com/bioztar/EU-AI-Act).
- **Penalties (art. 61, operators):** warning and RMB 10,000–50,000; if uncorrected or harmful,
  RMB 50,000–500,000; large data leaks or partial loss of critical infrastructure functions,
  RMB 500,000–2 million; loss of main functions, **RMB 2–10 million**, with persons up to
  RMB 1 million. CII operators start higher: RMB 50,000–100,000, or RMB 100,000–1 million if
  uncorrected or harmful. Product breaches, if uncorrected or harmful: RMB 50,000–500,000 (art. 62).
  Unlawful content handling:
  up to RMB 10 million and app or site shutdown (art. 69). Mitigation rules of the
  Administrative Penalty Law apply (art. 73). Civil liability (art. 76).
- **Authority:** CAC coordinates; telecom, police and other bodies enforce (art. 9).
- **For a software product:** six months of logs or more; vulnerability handling and a stated
  maintenance period; real-name checks where the service type requires them; incident runbook.
- **Source:** [consolidated law](https://www.cac.gov.cn/2025-12/29/c_1768735112911946.htm) ·
  [amending decision](http://www.npc.gov.cn/npc/c2/c30834/202510/t20251028_449048.html)

## Classified protection (MLPS, "MLPS 2.0")

- **Status:** In force as a legal duty (Cybersecurity Law art. 23). The detailed filing rule
  still published by police bureaux is the 2007 Administrative Measures (公通字〔2007〕43号).
  A replacement State Council regulation is **proposed** only: the 2026 State Council plan lists
  it as to be drafted.
- **Scope:** networks and information systems in China, graded in five levels.
- **Duties:** grade the system; for level 2 and above, file with the city-level police
  **within 30 days** of grading (2007 Measures art. 15); level 3 evaluated at least yearly and
  level 4 every six months (art. 14).
- **Authority:** city-level police take the filing (2007 Measures art. 15).
- **Penalties:** for failing the duty, those of Cybersecurity Law art. 61 (above).
- **For a software product:** decide the level per system early; level 3 brings yearly external
  evaluation and yearly on-site police inspection (below).
- **Source:** [2007 Measures, Tibet police page](https://gat.xizang.gov.cn/bsfw_3269/bszn/wlaq/wlaqdjbh/201906/t20190611_170397.html)
  (`VERIFY:` current validity and text against the issuing ministry) ·
  [State Council 2026 legislative plan](https://www.gov.cn/gongbao/2026/issue_12746/202605/content_7069432.html)

## Police cyberspace supervision and inspection (MPS Order 176)

- **Status:** In force since **1 October 2026** (art. 23); repeals MPS Order 151 of 2018.
- **Scope:** network operators, data processors and personal-information handlers, including
  internet services, product and service providers and critical infrastructure (arts. 2, 6).
- **What police may do:**
  - Online patrols including vulnerability scanning (art. 4).
  - Remote detection including penetration testing by city-level police or above, on three
    working days' notice, excluding critical infrastructure (art. 4).
  - On-site inspection: entry, interviews, copying information, checking controls, technical
    testing (art. 12); at least two officers with a written notice (art. 11).
  - **A routine on-site check every year** for classified protection level 3 and above and for
    critical infrastructure; another authority's check that year is reused (art. 9).
- **What is checked:** network unit filing and user information, policies, user registration and
  logs, classified protection, attack defences, remediation, content controls, algorithm
  governance, data and personal-information duties, assistance to police (art. 7).
- **Penalties:** under the underlying laws (art. 16).
- **Authority:** public security organs (police) (art. 2).
- **For a software product:** keep an inspection pack (filing, evaluation report, policies,
  log retention proof, fix tickets); expect announced remote testing and do not block it blindly.
- **Source:** [Order 176, Pingliang government copy](https://pingliang.gov.cn/zfxxgk/fdzdgknr/lzyj/zysjzc/art/2026/art_851c320c89914a2987475eff9fb044ee.html)
  (the ministry's own page refused automated access)

## Critical information infrastructure (CII)

- **Status:** In force: State Council Regulations since 1 September 2021 (art. 51) and
  Cybersecurity Law arts. 33–41.
- **Scope:** important systems in public communications and information services, energy,
  transport, water, finance, public services, e-government, defence industry and others
  (Regulations art. 2). Sector authorities designate and **notify** the operator (art. 10).
- **Duties by role:**
  - Operator: head is ultimately responsible (art. 13); dedicated security body with
    background checks (art. 14); yearly testing and risk assessment (art. 17); report major
    incidents (art. 18); prefer secure and trustworthy products and pass security review when
    national security may be affected (art. 19); security and confidentiality agreements with
    suppliers (art. 20).
  - Personal information and important data stored in China; export needs a security
    assessment unless laws or regulations provide otherwise (Cybersecurity Law art. 39; see
    the [exemptions](cross-border.md#which-route-applies)).
  - Anyone: **no vulnerability scanning or penetration testing of CII without approval or the
    operator's authorisation** (Regulations art. 31).
- **Cryptography:** the CII Commercial Cryptography Use Provisions (from 1 August 2025) require
  certified cryptography products (art. 9), protection of important data and personal
  information with it (art. 10) and a yearly cryptography application security evaluation
  (art. 13).
- **Penalties:** RMB 100,000–1 million for operator failures that are uncorrected or cause
  harm (Regulations arts. 39–40); using unreviewed products: 1–10 times the purchase amount
  (art. 41).
- **Authority:** sector protection authorities designate and supervise (Regulations arts. 10,
  39); police for some breaches (art. 40).
- **For a software product:** if you sell to a CII operator, expect security agreements,
  review clauses, China-hosted data and certified cryptography.
- **Source:** [Regulations](https://www.cac.gov.cn/2021-08/17/c_1630785976988160.htm) ·
  [cryptography provisions](https://www.cac.gov.cn/2025-07/01/c_1753083518894995.htm)

## Cybersecurity review

- **Status:** In force since 15 February 2022 (art. 23).
- **Duties:** CII operators file before buying products or services that may affect national
  security (art. 5) and bind suppliers to cooperate (art. 6). A platform holding data on **more
  than 1 million users** must file before listing abroad (art. 7). The office decides within
  10 working days whether to review; initial review 30 working days, extendable by 15
  (arts. 9, 11).
- **Authority:** Cybersecurity Review Office at the CAC (art. 4).
- **Penalties:** under the Cybersecurity Law and Data Security Law (art. 20).
- **For a software product:** suppliers to CII operators should expect cooperation clauses and a
  wait while a purchase is reviewed; a consumer platform should alert before 1 million users if
  a foreign listing is planned.
- **Source:** [Measures](https://www.cac.gov.cn/2022-01/04/c_1642894602182845.htm)

## Incident reporting

### National Cybersecurity Incident Reporting Measures

- **Status:** In force since **1 November 2025** (art. 14).
- **Scope:** every network operator in China (art. 2). Report incidents graded "larger" (较大)
  or above using the annexed guide (art. 4).
- **Clocks (art. 4):**

| Who | First report |
|---|---|
| CII operator | at once, **within 1 hour**, to the protection authority and police |
| Central state bodies | within 2 hours |
| **Everyone else** | **within 4 hours**, to the provincial cyberspace office |

  Sector rules apply too; report suspected crime to police.
- **"Larger" includes (any one, annex):** personal information of 1 million or more leaked;
  important data leaked with a fairly serious threat; direct loss of RMB 5 million or more;
  CII interrupted 10 minutes or its main function 30 minutes. Information of 10 million people
  or a RMB 20 million loss is "major"; 100 million people or RMB 100 million is "especially
  major".
- **Content (art. 7):** entity and system, time, type, level, impact and actions, and for
  ransomware the amount, method and date of the demand; cause and trace leads. Facts may follow
  in stages.
- **Also:** contractually require your service providers to report to you and help (art. 5);
  final analysis report within 30 days of closing the incident (art. 8).
- **Penalties:** under the underlying laws; heavier for late or hidden reports causing serious
  harm; lighter or none if you took reasonable measures and reported on time (arts. 10–11).
  Hotline 12387 (art. 9).
- **Authority:** CAC nationally, provincial cyberspace offices locally (art. 3).
- **For a software product:** a grading step at triage; a 4-hour on-call path in Chinese; vendor
  notification clauses; a 30-day review template.
- **Source:** [Measures](https://www.cac.gov.cn/2025-09/15/c_1759583017717009.htm)

### Other clocks that can run at the same time

| Trigger | Clock | Source |
|---|---|---|
| Personal information leak | Immediately, to authority and people | PIPL art. 57 ([personal information](personal-information.md)) |
| Product or service flaw touching national security or public interest | 24 hours | Network Data Regulations art. 10 ([data security](data-security.md)) |
| Network product vulnerability | 2 days, to the MIIT platform | below |
| Banking, insurance, central-bank business | 1–2 hours | [data security](data-security.md#sector-rules) |

## Network Product Security Vulnerability Management Provisions

- **Status:** In force since 1 September 2021 (art. 16).
- **Duties:** product providers and network operators keep an intake channel and **receipt logs
  for at least 6 months** (art. 5). Providers verify at once, tell upstream suppliers, **report
  to the MIIT vulnerability platform within 2 days**, patch and tell affected users (art. 7).
  Operators verify and fix (art. 8). Publishers: no details before a fix without agreement and
  a report; no exploit tools; **no unpublished vulnerability data to overseas parties other
  than the product provider** (art. 9).
- **Authority:** CAC coordinates; MIIT and the police supervise (art. 3).
- **Penalties:** under the Cybersecurity Law (arts. 12–15).
- **For a software product:** a security contact, intake log, 2-day filing step for China
  releases; adjust bug bounty and disclosure policy.
- **Source:** [Provisions](https://www.cac.gov.cn/2021-07/13/c_1627761607640342.htm) (its
  penalty references use the Cybersecurity Law's old article numbers)

## Cybersecurity label for connected products (*voluntary*)

- **Status:** In force since 1 July 2026 (Measures art. 23). Voluntary (art. 3).
- **What:** one to three stars; level 1 includes no weak or universal default passwords,
  vulnerability management and software updates; three stars also needs third-party penetration
  testing.
- **First product class:** consumer networked cameras (catalogue and rules issued June 2026).
  A second catalogue is a draft.
- **Authority:** CAC, MIIT and the Ministry of Public Security (art. 4).
- **Penalties:** for faked test results or forged labels, under the Cybersecurity Law and
  testing-body rules (art. 17).
- **For a software product:** nothing is required. Camera makers who opt in: no weak or
  universal default passwords, a vulnerability process and software updates from level 1.
- **Source:** [Measures](https://www.cac.gov.cn/2026-04/10/c_1777558393316312.htm) ·
  [first catalogue](https://www.cac.gov.cn/2026-06/18/c_1783525604615337.htm)
