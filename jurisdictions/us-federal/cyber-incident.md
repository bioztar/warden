<!-- last checked: 2027-01-02 -->
# US federal: cyber incident reporting and disclosure

CFR text read in the eCFR as of 30 December 2026. Sources: [sources.md](sources.md).
Overview: [index.md](index.md). Sector notices for health and finance are in
[health.md](health.md) and [finance.md](finance.md). There is no single federal breach
notification law covering all personal data (`ASSUMED:` none was found); state breach laws are
outside this folder.

## SEC cyber disclosure (Form 8-K Item 1.05; Regulation S-K Item 106)

- **Status:** **In force** (88 FR 51896, effective 5 September 2023).
- **Scope:** companies that file reports with the SEC, including foreign private issuers through
  Forms 6-K and 20-F.
- **Duties:**
  - Form 8-K Item 1.05 within **four business days** after determining that a cybersecurity
    incident is material; the materiality determination must be made without unreasonable delay
    after discovery (2023 release).
  - Annual report: processes for assessing and managing cyber risk, effects of risks, board
    oversight and management's role (17 CFR 229.106(b)-(c)).
- **Dates:** Item 106 from fiscal years ending on or after 15 December 2023; Item 1.05 from
  18 December 2023, smaller reporting companies from 15 June 2024 (release section II.I).
- **Penalties:** securities law enforcement. `VERIFY:` amounts.
- **For a software product:** if you are public, timestamp detection, escalation and the
  materiality decision, and keep who decided and why. If you sell to public companies, expect
  contract terms requiring fast notice and facts about impact.
- **Source:** [2023 release](https://www.federalregister.gov/documents/2023/08/04/2023-16194/cybersecurity-risk-management-strategy-governance-and-incident-disclosure),
  [17 CFR 229](https://www.ecfr.gov/current/title-17/part-229)

## Cyber Incident Reporting for Critical Infrastructure Act (CIRCIA; 6 U.S.C. 681-681g)

- **Status:** statute enacted, reporting duty **Adopted, not yet applying**. **No date is set:** the
  duties start on dates fixed by a final rule that has not been published (6 U.S.C.
  681b(a)(7)). The proposed rule of 4 April 2024 (89 FR 23644) is **Proposed**.
- **Timing:** the statute required a final rule within 18 months of the proposal (681b(b)(2)),
  which has passed. The Fall 2025 Unified Agenda targeted September 2026; no final rule was found
  in the Federal Register on 2 January 2027. CISA held further town halls in 2026 (91 FR 6794).
- **Scope:** "covered entities" in critical infrastructure sectors, to be defined by the rule.
- **Duties once in effect:** report covered cyber incidents within **72 hours** of reasonably
  believing one occurred (681b(a)(1)); report ransom payments within **24 hours** (681b(a)(2));
  supplement reports; preserve data (681b(a)(3)-(4)).
- **Penalties:** none applies yet. The statute's enforcement route is a request for information,
  then, after 72 hours without an adequate answer, a subpoena, a civil action to enforce it and
  contempt of court; information obtained by subpoena can be passed on for regulatory or criminal
  action (681d(b)-(d)). State, local, tribal and territorial government entities are excluded
  (681d(f)).
- **For a software product:** do not file under CIRCIA yet. Design the incident record so a
  72-hour report and a 24-hour ransom report can be produced, with data preservation switched on.
- **Source:** [6 U.S.C. 681b](https://www.govinfo.gov/link/uscode/6/681b),
  [agenda entry](https://www.reginfo.gov/public/do/eAgendaViewRule?pubId=202510&RIN=1670-AA04)

## Cybersecurity Information Sharing Act of 2015 (6 U.S.C. 1501 et seq.)

- **Status:** **In force, voluntary**, and **expiring on 19 March 2027** unless extended again.
- **History:** the sunset was 30 September 2025 (6 U.S.C. 1510(a)). Later laws moved it: to
  30 January 2026 (Public Law 119-37, section 149, approved 12 November 2025), to
  30 September 2026 (Public Law 119-75, section 5008), to 11 December 2026 (Public Law 119-103,
  section 2011), and to **19 March 2027** (section 105 of H.R. 1520, signed 12 December 2026).
  The printed US Code may still show 2025.
- `VERIFY:` whether activity between 1 October and 12 November 2025 is covered.
- **What it does:** authorises monitoring, defensive measures and sharing of cyber threat
  indicators with statutory protections. It creates no reporting duty.
- **For a software product:** if you share threat indicators, strip personal information not
  related to the threat and note that the protections have an end date.
- **Source:** [6 U.S.C. 1510](https://www.govinfo.gov/link/uscode/6/1510),
  [H.R. 1520 enrolled text](https://www.govinfo.gov/content/pkg/BILLS-119hr1520enr/html/BILLS-119hr1520enr.htm),
  [signing notice](https://www.whitehouse.gov/briefings-statements/2026/12/congressional-bill-h-r-1520-signed-into-law/)
