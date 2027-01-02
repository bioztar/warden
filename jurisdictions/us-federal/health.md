<!-- last checked: 2027-01-02 -->
# US federal: health data

CFR text read in the eCFR as of 30 December 2026. Sources: [sources.md](sources.md).
Overview: [index.md](index.md).

## HIPAA Privacy, Security and Breach Notification Rules (45 CFR parts 160 and 164)

- **Status:** **In force**. A final rule amending the Privacy Rule is **Adopted, not yet applying**
  (next section).
- **Scope:** health plans, health care clearinghouses, and providers that transmit health
  information electronically for covered transactions (covered entities), plus their business
  associates and the associates' subcontractors (45 CFR 160.103). A software vendor that creates,
  receives, maintains or transmits protected health information (PHI) for a covered entity is a
  business associate. More stringent state law survives preemption (45 CFR 160.203).
- **Duties by role:**
  - Covered entity and business associate: risk analysis, risk management, sanction policy and
    review of system activity logs (45 CFR 164.308(a)(1)(ii)); a named security official
    (164.308(a)(2)); incident procedures with documented outcomes (164.308(a)(6)); backup,
    disaster recovery and emergency mode plans (164.308(a)(7)).
  - Both: unique user IDs and emergency access (required), automatic logoff and encryption at
    rest (addressable) (164.312(a)); audit controls (164.312(b)); integrity (164.312(c));
    authentication (164.312(d)); transmission security, with encryption addressable (164.312(e)).
  - "Addressable" is not optional: assess it, implement it if reasonable and appropriate, otherwise
    document why and implement an equivalent where reasonable (164.306(d)(3)).
  - Both: a business associate agreement down the whole chain (164.308(b), 164.314(a), 164.504(e)).
  - Use and disclose only as permitted (164.502(a)), limited to the minimum necessary
    (164.502(b)). De-identify under expert determination or safe harbor (164.514(b)).
  - Covered entity: notice of privacy practices (164.520); access (164.524), amendment (164.526)
    and accounting of disclosures for six years back (164.528).
- **Breach notification:**
  - An impermissible use or disclosure is presumed a breach unless a documented four-factor risk
    assessment shows low probability of compromise (164.402).
  - Covered entity to each individual: without unreasonable delay, at most **60 calendar days**
    after discovery (164.404(b)).
  - Media: more than 500 residents of a state or jurisdiction, same deadline (164.406).
  - HHS: 500 or more individuals, at the same time as individual notice; fewer than 500, log and
    report within 60 days after the calendar year ends (164.408).
  - Business associate to covered entity: at most 60 days after discovery, naming affected
    individuals where possible (164.410).
  - Discovery includes what reasonable diligence would have found (164.404(a)(2), 164.410(a)(2)).
- **Current access deadline:** act within **30 days**, one 30-day extension (164.524(b)(2)), until
  the amendment below applies.
- **Records:** keep policies and required documentation six years from creation or last effective
  date (164.316(b)(2)(i), 164.530(j)(2)).
- **Penalties** (45 CFR 160.404, amounts from 45 CFR 102.3 as adjusted on 28 January 2026,
  91 FR 3665; per violation, with a calendar-year cap for identical violations):

  | Culpability | Minimum | Maximum | Annual cap in the table |
  |---|---|---|---|
  | Did not know | $145 | $73,011 | $2,190,294 |
  | Reasonable cause | $1,461 | $73,011 | $2,190,294 |
  | Willful neglect, corrected within 30 days | $14,602 | $73,011 | $2,190,294 |
  | Willful neglect, not corrected | $73,011 | $2,190,294 | $2,190,294 |

  Under a 2019 notice of enforcement discretion, effective indefinitely, HHS applies lower annual
  caps to the first three tiers (stated there, before inflation, as $25,000, $100,000 and
  $250,000, with $1,500,000 for the fourth) (84 FR 18151).
  Criminal penalties apply to knowing wrongful obtaining or disclosure (42 U.S.C. 1320d-6). State
  attorneys general can sue in federal court (42 U.S.C. 1320d-5(d)). `ASSUMED:` no private right
  of action, because the enforcement provisions give none.
- **Authority:** HHS Office for Civil Rights (OCR). `VERIFY:` current OCR guidance; hhs.gov
  refused automated access.
- **For a software product:**
  - Sign a business associate agreement with each covered-entity customer and with each
    subprocessor that touches PHI.
  - Keep a written risk analysis; record the decision for every addressable specification.
  - Log authentication, PHI reads, writes, exports and disclosures with user ID, patient ID,
    action, time and source; schedule and record log review.
  - Keep disclosure records that can produce a six-year accounting.
  - Start a breach clock at first knowledge; store discovery date, risk assessment, affected
    residents per state, and notices sent. Contracts usually shorten the 60 days, so make the
    timer configurable.
  - Keep a log of under-500 breaches and file with HHS by about 1 March (60 days after year end).
- **Source:** [45 CFR 160](https://www.ecfr.gov/current/title-45/part-160),
  [45 CFR 164](https://www.ecfr.gov/current/title-45/part-164),
  [2026 penalty adjustment](https://www.federalregister.gov/documents/2026/01/28/2026-01688/annual-civil-monetary-penalties-inflation-adjustment)

### Litigation that changes what the text says

- **Reproductive health privacy amendments (89 FR 32976, 2024):** mostly **Blocked**. On
  18 June 2025 the US District Court for the Northern District of Texas in *Purl v. HHS* vacated
  most of the rule; an amended judgment of 3 July 2025 did not change the scope. The notice of
  privacy practices changes tied to Part 2 survived, with a compliance date of **16 February 2026**;
  only 164.520(b)(1)(ii)(F), (G) and (H) of the notice changes were vacated (HHS account of the
  order, 91 FR at 74860–74861). The eCFR still prints vacated text, including the attestation
  rule at 164.509. Do not build from it.
- **Online tracking technologies:** on 20 June 2024 the same district (Fort Worth), in *American
  Hospital Association v. Becerra*, No. 4:23-cv-01110, declared unlawful and vacated the part of
  the HHS bulletin that treated an IP address plus a visit to an unauthenticated page about a
  condition or provider as protected information. HIPAA still applies to tracking tools that
  receive PHI, for example inside a patient portal (`ASSUMED:` from the general rule at
  164.502(a)).

## HIPAA Privacy Rule amendments of November 2026 (91 FR 74848)

- **Status:** **Adopted, not yet applying**. Published 19 November 2026, effective
  19 January 2027, **compliance date 19 July 2027**.
- **Scope:** covered entities and, through them, business associates.
- **Main changes** (amended sections of 45 CFR):
  - Access requests: as soon as practicable, at most **15 calendar days**, one extension of at
    most 30 days with written reasons (164.524(b)(2)). A shorter legal deadline elsewhere governs.
  - Electronic copies in the requested form if readily producible, including to a personal health
    application (164.524(c)(2)-(3)).
  - Fees: reasonable and cost-based; no fee for inspection or for the individual's own access to
    electronic PHI through an internet-based method (164.524(c)(4)).
  - A right to direct an electronic copy held in an electronic health record to a third party
    (164.524(d)).
  - Fee schedules for copies must be posted on the covered entity's website (164.525).
  - The written acknowledgment of the notice of privacy practices is no longer required, and the
    notice content changes (164.520).
  - Wider permission for care coordination and case management disclosures, including to social
    services and community organisations (summary of major provisions, 91 FR 74852).
- **For a software product:** before 19 July 2027, change the access-request timer from 30 to 15
  days, support electronic export to patient-chosen apps, mark patient self-service access as
  free, publish a fee schedule page, and update the notice of privacy practices template.
- **Source:** [final rule](https://www.federalregister.gov/documents/2026/11/19/2026-23429/hipaa-privacy-rule-changes-to-support-coordinated-care-and-individual-engagement-and-reduce)

## HIPAA Security Rule overhaul (proposed)

- **Status:** **Proposed** (90 FR 898, 6 January 2025; comments closed 7 March 2025). It creates no
  duty. The latest Unified Agenda entry found (Fall 2025) lists it as a long-term action with
  final action in **July 2027**.
- **What it would add** (proposed text, not law): a technology asset inventory and network map
  reviewed at least every 12 months; encryption and multi-factor authentication as requirements;
  vulnerability scans at least every six months; penetration tests and compliance audits at least
  every 12 months; restoring certain systems and data within 72 hours; business associates telling
  the covered entity within 24 hours of activating a contingency plan.
- **For a software product:** nothing is required yet. These items are a reasonable design target.
- **Source:** [proposed rule](https://www.federalregister.gov/documents/2025/01/06/2024-30983/hipaa-security-rule-to-strengthen-the-cybersecurity-of-electronic-protected-health-information),
  [agenda entry](https://www.reginfo.gov/public/do/eAgendaViewRule?pubId=202510&RIN=0945-AA22)

## Substance use disorder records (42 CFR part 2)

- **Status:** **In force**; the 2024 amendments (89 FR 12472) apply since **16 February 2026**.
- **Scope:** federally assisted substance use disorder programmes and others lawfully holding
  their patient records.
- **Duties:** consent and redisclosure limits; formal security policies, including
  de-identification to the HIPAA standard (42 CFR 2.16(a)); HIPAA breach notification applies to
  breaches of unsecured Part 2 records (2.16(b)).
- **Penalties:** the HIPAA civil and criminal penalty provisions apply in the same manner
  (42 U.S.C. 290dd-2(f)).
- **For a software product:** tag Part 2 records, store the consent that covers each disclosure,
  and run the HIPAA breach workflow for them.
- **Source:** [42 CFR 2](https://www.ecfr.gov/current/title-42/part-2),
  [2024 rule](https://www.federalregister.gov/documents/2024/02/16/2024-02544/confidentiality-of-substance-use-disorder-sud-patient-records)

## FTC Health Breach Notification Rule (16 CFR part 318)

- **Status:** **In force** (as amended at 89 FR 47054, 30 May 2024).
- **Scope:** vendors of personal health records, related entities and their service providers that
  are **not** HIPAA covered entities or business associates, including foreign ones holding data of
  US citizens or residents (318.1). "Health care services or supplies" expressly includes apps and
  connected devices tracking conditions, medication, fitness, fertility, sleep, mental health,
  diet and similar (318.2). A breach includes an unauthorised disclosure, not only a hack.
- **Duties:**
  - Notify affected individuals and, for 500 or more residents of a state, prominent media,
    without unreasonable delay and within **60 calendar days** of discovery (318.3(a), 318.4(a)).
  - Notify the FTC: 500 or more individuals, at the same time as individuals; fewer, an annual log
    within 60 days after year end (318.4(b), 318.5(c)).
  - Service providers notify the vendor, identify affected customers and get an acknowledgment
    (318.3(b)).
- **Penalties:** treated as a violation of an FTC trade rule (318.7): civil penalties up to
  **$53,088** per violation (16 CFR 1.98, adjustment of January 2025). The FTC enforces.
- **For a software product:** if a health or wellness app can pull data from more than one source,
  assume this rule may apply. Inventory third-party SDKs: sending health data to them without
  authorisation can be a reportable breach. Keep the same breach clock and log as above, with
  in-app or email notice (318.5(a)).
- **Source:** [16 CFR 318](https://www.ecfr.gov/current/title-16/part-318)

## Information blocking (45 CFR part 171)

- **Status:** **In force**.
- **Scope:** developers of certified health IT, health information networks and exchanges, and
  health care providers (171.103).
- **Duty:** do not engage in practices likely to interfere with access, exchange or use of
  electronic health information unless required by law or within an exception (171.103 and
  subparts B to D).
- **Penalties:** developers, networks and exchanges: up to **$1,327,209** per violation
  (42 U.S.C. 300jj-52(b)(2)(A), as adjusted in 45 CFR 102.3). Providers face disincentives instead
  (300jj-52(b)(2)(B)).
- **Pending:** deregulatory changes were **Proposed** on 29 December 2025 (FR 2025-23896); the
  same day the remaining unfinalised HTI-2 proposals were proposed for withdrawal (2025-23890).
- **For a software product:** if you sell certified health IT or run an exchange, do not throttle,
  paywall or withhold exports without a documented exception.
- **Source:** [45 CFR 171](https://www.ecfr.gov/current/title-45/part-171),
  [42 U.S.C. 300jj-52](https://www.govinfo.gov/link/uscode/42/300jj-52)
