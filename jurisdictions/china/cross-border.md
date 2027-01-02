<!-- last checked: 2027-01-02 -->
# China (mainland): sending data out of China

Overview: [index](index.md). The Chinese text is authoritative; the summaries here are our own
and unofficial. Remote access from abroad to data held in China should be treated as a
transfer (`ASSUMED:` from the broad definitions; check the specific case).

## Which route applies

- **Status:** In force: Provisions on Promoting and Regulating Cross-border Data Flows
  (CAC Order 16, in force **22 March 2024**). They prevail over the older assessment and
  contract measures where they differ (art. 13).
- **Counting:** people whose data you sent abroad, cumulatively **since 1 January of the current
  year** (arts. 5, 7, 8). The count **restarted on 1 January 2027**. Important data is not part
  of the personal-information counts (art. 5).

**Authority and penalties (assessment and standard contract):** the CAC nationally; filings go
through the provincial cyberspace office (Assessment Measures art. 7; Standard Contract
Measures art. 7). Breaches are handled under PIPL and related laws (Assessment Measures
art. 18; Standard Contract Measures art. 12). Certification has its own line
[below](#certification).

**Check the exemptions first.** They override the assessment and contract rows (arts. 7 and 8,
closing sentences), and all of them except the 100,000 allowance are also open to CII operators.

| Exemption (no assessment, contract or certification) | CII operators too? | Article |
|---|---|---|
| Trade, transport, research, manufacturing or marketing data with no personal or important data | yes | 3 |
| Personal data collected abroad, processed in China and sent back, with no China personal or important data added | yes | 4 |
| Personal data needed for a contract with the individual (shopping, delivery, payment, account opening, booking, visa, exams) | yes | 5(1) |
| Employee data needed for cross-border HR under lawful employment rules and collective contracts | yes | 5(2) |
| Personal data in an emergency to protect life, health or property | yes | 5(3) |
| Fewer than 100,000 people this year, no sensitive data | **no** | 5(4) |
| Data outside a free trade zone negative list (zone processors) | yes | 6 |

The art. 5 exemptions cover personal information only, never important data.

| If no exemption applies | Route | Article |
|---|---|---|
| Not a CII operator: 100,000 to under 1 million people (no sensitive), or sensitive data of under 10,000 | standard contract **or** certification | 8 |
| Not a CII operator: 1 million or more people, or sensitive data of 10,000 or more | **security assessment** | 7(2) |
| Not a CII operator: important data | **security assessment** | 7(2) |
| CII operator: any personal information or important data | **security assessment** | 7(1) |

- Exemption from the three mechanisms does **not** remove PIPL notice, separate consent (where
  consent is the basis) and the impact assessment (art. 10), or data-security duties and
  incident reporting to the cyberspace office at provincial level or above (art. 11).
- The Network Data Regulations art. 35 list the same gateways, plus performance of a legal duty.
  For **small controllers** (under 100,000 people), Order 25 art. 10 lists the exemptions,
  including legal duties.
- Splitting volumes to stay under a threshold is forbidden (Standard Contract Measures art. 4;
  Certification Measures art. 5).
- **Necessity:** CAC's July 2026 Q&A says sending Chinese job applicants' data to a foreign
  head office or affiliate that takes no part in the **hiring decision** for them is not
  necessary. If it does take part in the decision, send only as many applicants and fields as
  the decision needs, and use the normal route, notice, separate consent and impact assessment.
- **For a software product:** record region and recipient for every personal-data flow; keep a
  per-calendar-year count of distinct people, split into sensitive and not; alert well before
  100,000, 1 million and 10,000.
- **Source:** [Provisions](https://www.cac.gov.cn/2024-03/22/c_1712776611775634.htm) ·
  [July 2026 Q&A](https://www.cac.gov.cn/2026-07/24/c_1786638883119336.htm)

## Security assessment

- **Status:** In force since 1 September 2022 (CAC Order 11, art. 20).
- **Duties:** self-assess risk (art. 5); file through the provincial office with application,
  self-assessment and the recipient agreement (arts. 4, 6); the agreement covers purpose,
  location, retention, onward transfer, change events, remedies and incident handling (art. 9).
- **Timing:** provincial completeness check 5 working days; national acceptance 7; assessment
  45 working days, extendable (arts. 7, 12). Re-examination request within 15 working days
  (art. 13).
- **Validity:** **3 years** from the result (Flow Provisions art. 9, replacing 2 years). Apply
  for a 3-year extension in the 60 working days before expiry. The July 2026 Q&A sets
  conditions, including unchanged purpose and parties and no more than 20% growth in people or
  important-data volume. A material change needs a new filing (Measures art. 14).
- **Earlier contract or certification volumes** of the same year go into the assessment filing
  (January 2026 Q&A).
- **Penalties:** under the Cybersecurity Law, DSL and PIPL (art. 18).
- **For a software product:** keep a data-flow map (data, volumes, purpose, location, retention,
  onward recipients) and the signed recipient agreement ready to file; log the expiry date and
  open the extension task before the 60-working-day window; alert on changes that force a new
  filing.
- **Source:** [Measures](https://www.cac.gov.cn/2022-07/07/c_1658811536396503.htm) ·
  [January 2026 Q&A](https://www.cac.gov.cn/2026-01/30/c_1771505108953002.htm)

## Standard contract

- **Status:** In force since 1 June 2023 (CAC Order 13, art. 13).
- **Duties:** impact assessment first (art. 5); sign the annexed contract unaltered, extra terms
  may not conflict (art. 6); transfer only after it takes effect; **file contract and assessment
  with the provincial office within 10 working days** (art. 7); redo on changes (art. 8).
- **Thresholds:** use the table above; the 2023 thresholds in art. 4 are overtaken by the 2024
  Provisions.
- **For a software product:** gate the export until the impact assessment is done and the
  contract is in effect; set a 10-working-day filing task; reopen it when purpose, data or
  recipient changes.
- **Source:** [Measures and contract](https://www.cac.gov.cn/2023-02/24/c_1678884830036813.htm)

## Certification

- **Status:** In force since **1 January 2026** (CAC and market regulator Order 20, art. 19).
- **Scope:** non-CII, 100,000 to under 1 million people, or sensitive data of under 10,000,
  counted from 1 January (art. 5).
- **Duties:** notice, separate consent and impact assessment first (art. 6); apply to a
  certification body, foreign controllers through their China entity or representative
  (art. 7). Certificate valid 3 years; renew 6 months before expiry (art. 8).
- **Bodies:** named in the CAC's September 2026 Q&A. It also says certification may be obtained
  at any volume to show that processing meets GB/T 35273 and GB/T 46068; that does not replace
  a required assessment.
- **Authority:** the market regulator and the CAC supervise certification (art. 13).
- **Penalties:** under PIPL, the Network Data Regulations and the Certification and
  Accreditation Regulations (art. 17).
- **For a software product:** record the notice, separate consent and impact assessment before
  the first transfer; a foreign vendor needs its China entity or representative to apply; diary
  the renewal 6 months before expiry.
- **Source:** [Measures](https://www.cac.gov.cn/2025-10/17/c_1762449728720008.htm) ·
  [September 2026 Q&A](https://www.cac.gov.cn/2026-09/11/c_1790876549989064.htm)

## Free trade zone negative lists

Zones may list what still needs a mechanism; data off the list is exempt for firms in the zone
(Flow Provisions art. 6). As of March 2026, nine zones had filed lists (Tianjin, Beijing,
Hainan, Shanghai, Zhejiang, Guangxi, Jiangsu, Chongqing, Fujian) covering 22 sectors
([CAC](https://www.cac.gov.cn/2026-03/23/c_1775999628849905.htm)). Further lists have appeared
since; check the zone's current one.

## Greater Bay Area standard contract (*optional route*)

Between nine Guangdong cities and Hong Kong, a separate standard contract is open to all
sectors: no volume cap, a shorter impact assessment, filing by each side within 10 working days
([Hong Kong Digital Policy Office](https://www.digitalpolicy.gov.hk/en/our_work/digital_infrastructure/mainland/gbacbdf/cross-boundary_data_flow/)).
A parallel Mainland–Macao guideline exists. Data received this way may not go on to parties
outside the Bay Area; doing so from the Mainland needs one of the national routes
([CAC Q&A](https://www.cac.gov.cn/2026-01/30/c_1771505108953002.htm)).

## Requests from foreign courts and authorities

Data or personal information stored in China may not be given to a foreign judicial or law
enforcement body without Chinese government approval (DSL art. 36; PIPL art. 41).
