<!-- last checked: 2027-01-02 -->
# China (mainland): data security and important data

Overview and deadlines: [index](index.md). The Chinese text is authoritative; the summaries
here are our own and unofficial. China's rules on AI (including generative-AI training data,
Network Data Regulations art. 19) belong in
[`EU-AI-Act`](https://github.com/bioztar/EU-AI-Act).

## Data Security Law (DSL)

- **Status:** In force since 1 September 2021 (art. 55). No amendment found on 2 January 2027.
- **Scope:** any data, electronic or not; processing in China, and processing abroad that harms
  China's security, public interest or people's rights (arts. 2–3).
- **Duties by role:**
  - Security management system across the data life cycle, training and technical measures,
    on top of the classified protection scheme for online processing (art. 27).
  - Handlers of important data name a person and a body responsible (art. 27).
  - Fix flaws at once; on an incident act, tell users and report (art. 29).
  - Important data: periodic risk assessment reported to the authority (art. 30) and export
    control (art. 31).
  - Collect lawfully; respect purpose limits set by law (art. 32).
  - Data brokers record source and identities (art. 33).
  - **Never give data stored in China to a foreign court or law-enforcement body without
    Chinese government approval** (art. 36). PIPL art. 41 says the same for personal
    information.
- **Data classes:** classification and grading; "core data" under stricter control; important
  data catalogues set by region and sector (art. 21).
- **Penalties:** RMB 50,000–500,000; if uncorrected or a large leak, RMB 500,000–2 million and
  possible licence revocation; core-data violations RMB 2–10 million (art. 45). Unlawful export
  of important data up to RMB 10 million (art. 46). Data to a foreign authority without
  approval: up to RMB 1 million, up to RMB 5 million if serious consequences (art. 48).
- **Authority:** CAC coordinates network data; sector departments, police and state security
  act in their fields (art. 6).
- **For a software product:** data inventory with classes; a legal-hold and foreign-request
  process that routes China-stored data to approval; incident plan.
- **Source:** [DSL on cac.gov.cn](https://www.cac.gov.cn/2021-06/11/c_1624994566919140.htm)

## Network Data Security Management Regulations (State Council Order 790)

- **Status:** In force since 1 January 2025 (art. 64).
- **Scope:** network data processing in China; PIPL art. 3(2) processing from abroad; harmful
  processing abroad (art. 2).
- **Duties, every processor:**
  - Encryption, backup, access control and authentication on top of classified protection
    (art. 9).
  - Product flaws: fix, tell users, report; within **24 hours** where national security or the
    public interest is at stake (art. 10).
  - Incident plan; report; tell affected people by phone, SMS, messaging, email or notice
    (art. 11).
  - Contracts and supervision when sharing or entrusting personal or important data; keep
    those records 3 years (art. 12).
  - Automated crawling: assess impact; no intrusion or disruption (art. 18).
  - A public complaints channel (art. 20).
  - Privacy notice shown in one prominent place, with data, purposes and recipients as lists
    (art. 21); consent rules (art. 22); delete or anonymise data collected unavoidably by
    automated tools and after account closure (art. 24); portability when four conditions are
    met (art. 25).
  - A controller abroad files its China representative with the city-level cyberspace office
    (art. 26). Regular personal-information compliance audits (art. 27).
- **10 million people or more:** the important-data duties in arts. 30 and 32 also apply
  (art. 28).
- **Important data:** identify and declare it (art. 29); security officer from management and a
  security body, background checks for key staff in defined cases (art. 30); risk assessment
  before sharing or entrusting (art. 31); report disposal plans on merger or dissolution
  (art. 32); yearly risk assessment report to the provincial authority (art. 33).
- **Platforms:** set third parties' security duties in terms (art. 40); app stores verify apps
  (art. 41); easy switch-off for personalised recommendations and deletion of user tags
  (art. 42).
- **Large platforms** (50 million registered or 10 million monthly active users, complex
  business, significant influence, art. 62): yearly personal-information responsibility report
  (art. 44), cross-border risk measures (art. 45), no deceptive or discriminatory use of data
  and rules (art. 46).
- **Penalties:** arts. 55–57. Examples: up to RMB 1 million for many processor and platform
  duties if not corrected or serious (art. 55); up to RMB 10 million for skipping national
  security review (art. 56); up to RMB 2 million for important-data duty failures (art. 57).
- **Authority:** CAC coordinates network data security and supervision (art. 47).
- **For a software product:** encryption, backup and access control by default; a public
  complaints channel; a one-place privacy notice with data, purposes and recipients as lists;
  account-closure deletion and portability jobs; three-year records of sharing and entrusting;
  a recommendation off-switch and tag deletion for platforms; a 24-hour path for product flaws
  that affect national security or the public interest.
- **Source:** [Regulations](https://www.cac.gov.cn/2024-09/30/c_1729384452307680.htm)

## Important data

- **What it is:** data that, if tampered with, destroyed, leaked or misused, could directly harm
  national security, the economy, social stability, public health or safety (Network Data
  Regulations art. 62).
- **How you find out:** catalogues are issued by region and sector; you identify and declare
  (Regulations art. 29). For export, data that no authority has told you or published as
  important need not be treated as important (Regulations art. 37; Cross-border Provisions
  art. 2).

### Measures for Network Data Security Risk Assessment (CAC, MIIT, MPS Order 24)

- **Status:** In force since 20 August 2026 (art. 25).
- **Duties:** important-data processors assess **yearly**, and again on major changes; others
  are encouraged to at least every 3 years (art. 5). Own staff or an assessor; no
  subcontracting by the assessor, and one firm (with its affiliates) may not do "3 or more"
  consecutive annual assessments (连续3次以上) of the same processor (arts. 7, 11, 12;
  `ASSUMED:` 以上 includes the number, so rotate after two).
  Keep reports 3 years (art. 15). File within **20 working days** of finishing (art. 16). The
  authority may order a certified assessor on serious risk or a major leak; you give access to
  systems and logs and report fixes within 15 working days (arts. 17–18).
- **For a software product:** produce the inventory, control evidence and operation logs an
  assessor will ask for.
- **Source:** [Measures](https://www.cac.gov.cn/2026-06/18/c_1783525609815499.htm)

## Sector rules

These sit on top of the laws above. Check the sector before selling into it.

| Sector | Rule | Status | What a vendor notices | Source |
|---|---|---|---|---|
| Central-bank business areas | PBOC Data Security Measures, Order 2025 No. 3 | In force from 30 June 2025 (art. 56) | Three data grades (art. 9); API and front-gateway inventory and testing (art. 36); important-data processors file a yearly assessment **by 15 January** (art. 42) | [gov.cn](https://www.gov.cn/zhengce/202606/content_7072643.htm) |
| Central-bank business areas, incidents | PBOC Cybersecurity Incident Reporting Measures | In force from 1 August 2025 | Larger incidents: short report in 1 hour, full report in 24 hours; major ones: progress every 2 hours, review within 10 working days | [Wuhan government explainer](https://jrj.wuhan.gov.cn/ztzl_57/xyrd/yxy/202506/t20250604_2590422.shtml) (`VERIFY:` against the rule text) |
| Banking and insurance | NFRA Data Security Measures (金规〔2024〕24号) | In force since publication (art. 81; text dated 27 December 2024) | Incident: report in 2 hours, written report in 24 hours, review within 5 working days of closing; especially major incidents also need updates every 2 hours (art. 69); report bulk sensitive-data sharing or entrusting 20 working days before signing (art. 73); yearly assessment **by 15 January** (art. 74) | [nfra.gov.cn](https://www.nfra.gov.cn/chinese/OFFICE/PDF/1192308.pdf) |
| Industry, telecom, radio | MIIT Data Security Measures (trial) | In force from 1 January 2023 (art. 42) | File catalogues of important and core data with the local regulator; update within 3 months of a 30% change (art. 12); export needs assessment where law requires local storage (art. 21) | [gov.cn](https://app.www.gov.cn/govdata/gov/202212/14/495298/article.html) |
| Automotive | Several Provisions on Automotive Data Security (trial) | In force from 1 October 2021 (art. 19) | Important data stored in China, export only after assessment (art. 11); yearly report **by 15 December** (art. 13) | [cac.gov.cn](https://www.cac.gov.cn/2021-08/20/c_1631049984897667.htm) |

Finance (April 2025) and automotive (February 2026) cross-border guides exist, as listed on a
[CAC page](https://www.cac.gov.cn/2026-03/23/c_1775999628849905.htm); their text was not
opened. Health and other sectors were not covered in this pass.

## Standards

China's national standards (GB, GB/T) shape how regulators read the rules. `GB/T` standards
are recommended, `GB` standards mandatory. Standard texts were not opened; numbers and dates
below are as shown on official pages.

| Standard | Use | Named on |
|---|---|---|
| GB/T 35273 Personal information security specification | Baseline practice; certification reference | [CAC Q&A, Sep 2026](https://www.cac.gov.cn/2026-09/11/c_1790876549989064.htm) |
| GB/T 46068 Cross-border processing certification requirements | Certification | same |
| GB/T 45574-2025 Sensitive personal information processing | Identifying sensitive data | [CAC Q&A, Jan 2026](https://www.cac.gov.cn/2026-01/09/c_1769688003183197.htm) |
| GB/T 42574-2023 Notice and consent | Consent design | [CAC Q&A, Jul 2026](https://www.cac.gov.cn/2026-07/24/c_1786638883119336.htm) |
| Compliance audit requirements for personal information | Audit frequency and content | [CAC Q&A, Apr 2026](https://www.cac.gov.cn/2026-04/29/c_1779200509387274.htm) |
| GB/T 20986-2023 Incident classification | Incident grading | [Incident Measures](https://www.cac.gov.cn/2025-09/15/c_1759583017717009.htm) art. 12 |
| GB/T 43697-2024 Data classification and grading rules (from 1 October 2024) | Grading data (`ASSUMED:` also used to identify important data) | [SAMR standards search](https://std.samr.gov.cn/search/stdPage?q=GB%2FT+43697-2024&tid=) |
| GB/T 22239-2019 Classified protection baseline requirements (from 1 December 2019) | MLPS controls | [SAMR standards search](https://std.samr.gov.cn/search/stdPage?q=GB%2FT+22239-2019&tid=) |
| GB 46864-2025 Erasing information from electronic products (mandatory, from 1 January 2027) | Device data erasure | [SAMR standards search](https://std.samr.gov.cn/search/stdPage?q=%E7%94%B5%E5%AD%90%E4%BA%A7%E5%93%81%E4%BF%A1%E6%81%AF%E6%B8%85%E9%99%A4&tid=) |
| GB 46859-2025 Safety requirements for children's watches (mandatory, from 1 January 2027) | Children's smartwatch makers | [SAMR standards search](https://std.samr.gov.cn/search/stdPage?q=GB+46859-2025&tid=) |

Also found on the first result page of three searches (titles and dates only):

| Standard | Status | Date |
|---|---|---|
| GB/T 47469-2026 Managing app personal-information processing on smart mobile terminals | In force, *voluntary* | 1 November 2026 |
| YD/T 7524-2026 Telecom industry: protecting users' personal information, basic telecom services | In force, *voluntary* (`ASSUMED:` from the /T) | 1 January 2027 |
| GB/T 20985.1-2026 and 20985.2-2026 Incident management | Adopted, not yet applying, *voluntary* | 1 February 2027 |
| GB/T 35278-2026 Mobile terminal security; GB/T 37002-2026 Email system security | Adopted, not yet applying, *voluntary* | 1 February 2027 |

([personal information search](https://std.samr.gov.cn/search/stdPage?q=%E4%B8%AA%E4%BA%BA%E4%BF%A1%E6%81%AF&tid=) ·
[cybersecurity search](https://std.samr.gov.cn/search/stdPage?q=%E7%BD%91%E7%BB%9C%E5%AE%89%E5%85%A8%E6%8A%80%E6%9C%AF&tid=))

### Electronic product data erasure (mandatory standard)

- **Status:** In force from **1 January 2027**.
- **What:** GB 46864-2025, "Data security technology: technical requirements for erasing
  information from electronic products", published 2 December 2025. Its stated aim is safe
  erasure in second-hand phone, tablet and similar trading.
- **For a software product:** if you make or recycle devices, or ship device wipe tooling, get
  the standard text. `VERIFY:` the exact duties on manufacturers; the text was not read.
- **Source:** [CAC release](https://www.cac.gov.cn/2025-12/13/c_1767269721368254.htm) ·
  [SAMR standards search](https://std.samr.gov.cn/search/stdPage?q=%E7%94%B5%E5%AD%90%E4%BA%A7%E5%93%81%E4%BF%A1%E6%81%AF%E6%B8%85%E9%99%A4&tid=)
