<!-- last checked: 2027-01-02 -->
# US federal: financial data

CFR text read in the eCFR as of 30 December 2026. Sources: [sources.md](sources.md).
Overview: [index.md](index.md).

## Gramm-Leach-Bliley Act privacy rules (15 U.S.C. 6801–6809)

- **Status:** **In force**.
- **Scope:** "financial institutions" and consumers' nonpublic personal information. Rule text
  depends on the regulator: Regulation P (12 CFR part 1016) for CFPB-regulated institutions,
  16 CFR part 313 for the FTC's remaining area, Regulation S-P (17 CFR part 248) for SEC firms.
- **Duties:** privacy notice to customers (15 U.S.C. 6803); before sharing with nonaffiliated third
  parties, notice and a chance to opt out, subject to exceptions (6802); the annual notice can be
  dropped if sharing stays within the listed exceptions and policies are unchanged (6803(f)).
- **Penalties:** enforced by the functional regulators and the FTC. `ASSUMED:` no private right
  of action under the privacy subchapter.
- **For a software product:** record notice delivery and opt-out state per consumer, and enforce
  the opt-out in every outbound data flow to third parties.
- **Source:** [15 U.S.C. 6802](https://www.govinfo.gov/link/uscode/15/6802),
  [6803](https://www.govinfo.gov/link/uscode/15/6803),
  [12 CFR 1016](https://www.ecfr.gov/current/title-12/part-1016)

## FTC Safeguards Rule (16 CFR part 314)

- **Status:** **In force**; the FTC breach notice in 314.4(j) applies since **13 May 2024**
  (314.5).
- **Scope:** financial institutions under FTC jurisdiction, meaning non-bank businesses engaged in
  financial activities (314.1(b), 314.2).
- **Duties** (314.4 unless noted):
  - A written security programme (314.3) with a Qualified Individual (a) and a written risk
    assessment (b).
  - Access control and least privilege (c)(1); data and system inventory (c)(2); encryption in
    transit over external networks and at rest, or approved compensating controls (c)(3); secure
    development and app testing (c)(4); multi-factor authentication for any individual accessing
    any information system (c)(5).
  - Dispose of customer information no later than two years after last use, unless an exception
    applies (c)(6); change management (c)(7); activity monitoring and logging (c)(8).
  - Continuous monitoring, or else annual penetration testing and vulnerability assessments every
    six months (d)(2).
  - Training (e), service-provider oversight with contract terms (f), written incident response
    plan (h), annual written report to the board (i).
  - **FTC notice:** unauthorised acquisition of unencrypted information of **500 or more
    consumers**: as soon as possible and within **30 days** of discovery, on the FTC web form (j).
    Access is presumed to be acquisition unless shown otherwise (314.2).
  - Institutions with fewer than 5,000 consumers are exempt from (b)(1), (d)(2), (h) and (i)
    (314.6).
- **Penalties:** `VERIFY:` the penalty route for a Safeguards Rule violation (no penalty figure is
  set in part 314).
- **For a software product:** MFA everywhere, encryption with keys held apart from data (a leaked
  key makes data "unencrypted"), a retention job with the two-year default, audit logging, a
  30-day FTC notice timer with a 500-consumer threshold.
- **Source:** [16 CFR 314](https://www.ecfr.gov/current/title-16/part-314)

## SEC Regulation S-P, safeguards and customer notice (17 CFR 248.30)

- **Status:** **In force** for all covered institutions. Amendments of 3 June 2024 (89 FR 47688) applied to larger entities 18 months after publication (3 December 2025) and to smaller
  entities 24 months after (**3 June 2026**).
- **Scope:** brokers and dealers, investment companies, registered investment advisers and transfer
  agents (248.30(d)(3)).
- **Duties:**
  - Written safeguards and an incident response programme (248.30(a)(1), (a)(3)).
  - Notify affected individuals as soon as practicable and within **30 days** of becoming aware of
    unauthorised access to or use of customer information, unless a reasonable investigation shows
    that sensitive information has not been and is not likely to be used harmfully
    (248.30(a)(3)(iii), (a)(4)(i), (a)(4)(iii)). Contents are listed in (a)(4)(iv).
  - Oversee service providers, including notice from them within **72 hours** (248.30(a)(5)(i)(B)).
  - Dispose properly (248.30(b)); keep records (248.30(c)).
- **Penalties:** SEC enforcement. `VERIFY:` applicable amounts.
- **For a software product:** if you serve these firms, expect a 72-hour notice clause. Keep the
  harm determination and its basis as a record, and template the notice.
- **Source:** [17 CFR 248](https://www.ecfr.gov/current/title-17/part-248),
  [2024 release](https://www.federalregister.gov/documents/2024/06/03/2024-11116/regulation-s-p-privacy-of-consumer-financial-information-and-safeguarding-customer-information)

## Banking and credit union cyber incident notices

- **Status:** **In force**.
- **Banks:** notify the regulator as soon as possible and within **36 hours** of determining that a
  notification incident occurred (OCC: 12 CFR 53.3; FDIC: 12 CFR 304.23; Federal Reserve:
  12 CFR 225.302).
- **Bank service providers:** notify each affected bank customer as soon as possible when an
  incident disrupts or degrades, or is reasonably likely to, covered services for **four or more
  hours** (12 CFR 53.4, 225.303, 304.24). Scheduled, announced maintenance is excluded.
- **Federally insured credit unions:** notify NCUA within **72 hours** of reasonably believing a
  reportable cyber incident occurred (12 CFR 748.1(c)).
- **For a software product:** if you sell to banks, store each customer's designated incident
  contact and alert on the four-hour degradation threshold.
- **Source:** [12 CFR 53](https://www.ecfr.gov/current/title-12/part-53),
  [12 CFR 225](https://www.ecfr.gov/current/title-12/part-225),
  [12 CFR 304](https://www.ecfr.gov/current/title-12/part-304),
  [12 CFR 748](https://www.ecfr.gov/current/title-12/part-748)

## Fair Credit Reporting Act (15 U.S.C. 1681 et seq.; Regulation V, 12 CFR part 1022)

- **Status:** **In force**.
- **Scope:** consumer reporting agencies, those who furnish data to them and those who use consumer
  reports. A product that assembles data on people for credit, employment, insurance or tenant
  decisions can become a consumer reporting agency (`ASSUMED:` from the statutory definitions,
  15 U.S.C. 1681a, not quoted here).
- **Duties:** pull or give a report only for a permissible purpose (1681b); notice to the consumer
  on adverse action (1681m); agencies reinvestigate disputes, generally within 30 days (1681i);
  furnisher accuracy and dispute duties (1681s-2).
- **Penalties:** willful violation: actual damages or **$100 to $1,000** statutory damages, plus
  punitive damages and fees; private right of action (1681n). FTC civil penalty up to **$4,983**
  per violation (16 CFR 1.98).
- **Changes since 2025:**
  - The CFPB medical debt rule (90 FR 3276) is **Blocked**: set aside and vacated on 11 July 2025
    (E.D. Tex., No. 4:25-cv-00016).
  - The proposed data broker rule was **Blocked, repealed or lapsed**: withdrawn on 15 May 2025.
  - An interpretive rule of 28 October 2025 (90 FR 48710) states that the FCRA generally preempts
    state laws touching broad areas of credit reporting.
  - **From 1 January 2027** the maximum charge for a file disclosure is **$16.50**
    (91 FR 80835).
  - **Mortgage "trigger leads":** the Homebuyers Privacy Protection Act (Public Law 119-36,
    approved 5 September 2025) applies 180 days after approval (4 March 2026). A consumer
    reporting agency may not pass a prescreened report to another person because of a residential
    mortgage enquiry unless it is a firm offer of credit or insurance and that person has the
    consumer's authorisation, originated or services the consumer's current mortgage, or is a
    bank or credit union holding the consumer's account (15 U.S.C. 1681b(c)(4)).
- **For a software product:** log who pulled which report and for what purpose; build the adverse
  action notice into decision flows; give disputes a 30-day timer.
- **Source:** [15 U.S.C. 1681b](https://www.govinfo.gov/link/uscode/15/1681b),
  [1681n](https://www.govinfo.gov/link/uscode/15/1681n),
  [judgment](https://www.govinfo.gov/content/pkg/USCOURTS-txed-4_25-cv-00016/pdf/USCOURTS-txed-4_25-cv-00016-0.pdf)

## CFPB Personal Financial Data Rights rule, section 1033 (12 CFR part 1033)

- **Status:** **Blocked**. On 29 October 2025 the US District Court for the Eastern District of
  Kentucky enjoined the CFPB from enforcing the rule until it finishes reconsidering it
  (*Forcht Bank v. CFPB*, No. 5:24-cv-00304). Reconsideration is **Proposed** stage (advance
  notice of 22 August 2025, 90 FR 40986).
- **Trap:** the eCFR still shows compliance dates of 1 April 2026 to 1 April 2030 (1033.121).
  The CFPB notice says a court order had already stayed them by 90 days, before the injunction.
- **For a software product:** do not schedule work on the 2024 dates. Watch the replacement rule.
- **Source:** [order](https://www.govinfo.gov/content/pkg/USCOURTS-kyed-5_24-cv-00304/pdf/USCOURTS-kyed-5_24-cv-00304-1.pdf),
  [reconsideration notice](https://www.federalregister.gov/documents/2025/08/22/2025-16139/personal-financial-data-rights-reconsideration),
  [12 CFR 1033](https://www.ecfr.gov/current/title-12/part-1033)
