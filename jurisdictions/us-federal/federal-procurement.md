<!-- last checked: 2027-01-02 -->
# US federal: selling to the government (FISMA, FedRAMP, CMMC, NIST)

CFR text read in the eCFR as of 30 December 2026. Sources: [sources.md](sources.md).
Overview: [index.md](index.md).

These bind federal agencies directly and software companies through contracts. NIST
publications are voluntary unless a law or contract calls them up.

## FISMA (44 U.S.C. 3551 and following)

- **Status:** **In force**.
- **Scope:** federal agencies, including information systems "used or operated by an agency or by
  a contractor of an agency or other organization on behalf of an agency" (44 U.S.C. 3554).
- **Duties (agencies):** risk-based security programs, testing at least annually, annual
  reporting, and notice of a major incident to Congress within **7 days** of having a reasonable
  basis to conclude it occurred.
- **For a software product:** if you run a system for an agency, expect the agency's security
  controls, testing and incident escalation to flow into your contract.

## FedRAMP (44 U.S.C. 3607-3616; FedRAMP Consolidated Rules for 2026)

- **Status:** **In force**. **The Consolidated Rules for 2026 became mandatory on 1 January 2027**,
  subject to area-specific effective dates. The statute is **due to be repealed on 23 December
  2027** unless Congress reauthorises it (Pub. L. 117-263, § 5921(d)).
- **Scope:** cloud services used by federal agencies.
- **Dates:**
  - 28 July 2026: no more FedRAMP Ready submissions.
  - 3 August 2026: 20x Class A applications opened; 31 August 2026: Class B and C.
  - 11 June 2027: no more new Rev5 certification applications.
- **Duties:** obtain and keep a FedRAMP certification for the cloud service an agency uses,
  following the 2026 rules (20x, or a legacy Rev5 certification during the transition).
- **Authority:** General Services Administration (FedRAMP) and the FedRAMP Board.
- **For a software product:** plan new work on the 20x path and check the per-ruleset deadlines
  on fedramp.gov. Also: a defense contractor using your cloud for covered defense information
  must require FedRAMP Moderate-equivalent security from you (see below).

## DFARS 252.204-7012: safeguarding defense information

- **Status:** **In force**.
- **Scope:** defense contractors and subcontractors with covered defense information.
- **Duties:**
  - NIST SP 800-171 in the revision in effect when the solicitation is issued, or as the
    contracting officer authorises. `VERIFY:` the class deviation that fixes this at Revision 2
    (the official pages refused access or could not be fetched); CMMC itself uses Revision 2.
  - Report cyber incidents within **72 hours** of discovery; preserve images of affected systems
    for at least **90 days**; submit discovered malicious software to the DoD Cyber Crime Center.
  - Require FedRAMP Moderate-equivalent security, and the incident duties, from cloud providers
    that handle the information.
- **For a software product:** be able to meet a 72-hour report and keep 90 days of images and
  packet capture. As a cloud provider, have evidence of Moderate equivalence.

## CMMC (32 CFR part 170; DFARS 252.204-7021)

- **Status:** **In force** since 10 November 2025 (Phase 1). **Phase 2 is suspended** (announced
  13 July 2026; it had been due on 10 November 2026). No new date was found.
- **Scope:** DoD contracts and subcontracts at all tiers where federal contract information or
  controlled unclassified information (CUI) is processed, stored or transmitted.
- **Levels (32 CFR 170.14):** Level 1, the 15 basic requirements of FAR 52.204-21; Level 2, the
  110 requirements of **NIST SP 800-171 Revision 2**; Level 3, Level 2 plus 24 requirements from
  SP 800-172.
- **Duties:**
  - Hold the required status in SPRS (the DoD supplier risk system) before award and option
    exercise.
  - An affirming official affirms compliance after each assessment and **annually** (§ 170.22).
  - Level 2 and 3 assessments every **three years** (§§ 170.16-170.18).
  - Level 2 and 3 may be conditional with a score of at least 80% and only permitted gaps, closed
    within **180 days**; Level 1 allows no gaps (§ 170.21).
  - Flow the level down to subcontractors (§ 170.23).
- **Phases as written in § 170.3(e):** Phase 2 adds third-party (C3PAO) Level 2; Phase 3, one year
  later, extends it and adds Level 3; Phase 4, full implementation, one year after that. DFARS
  204.7504 applies the full rule from 10 November 2028. The rule text still shows these phases.
  `VERIFY:` how the suspension affects Phases 3 and 4, which assessment levels contracting
  officers may require now, and any recommendation of the reform task force.
- **Penalties:** no award without the status; false affirmations carry contract and legal risk
  (`VERIFY:` False Claims Act treatment, not opened).
- **For a software product:** keep a system security plan mapped to all 110 Revision 2
  requirements, a dated self-assessment score, the affirmation and the remediation plan. Do not
  move your evidence to Revision 3 alone.

## FAR rule for controlled unclassified information

- **Status:** **Proposed**. Proposed on 15 January 2025 (90 FR 4278) and re-proposed within the
  FAR overhaul of part 40 on 23 June 2026 (91 FR 37550; comments closed 23 July 2026).
- **What it would do:** extend CUI duties beyond defense contracts, using NIST SP 800-171
  Revision 3, with CUI incident reports within **72 hours** of discovery.
- **For a software product:** nothing to file yet. Gap-assess against Revision 3 if civilian
  agencies are a market.

## NIST Cybersecurity Framework, SP 800-53 and SP 800-171

- **Status:** **In force** as publications, *voluntary* unless called up by law or contract.
- **CSF 2.0** (NIST CSWP 29, 26 February 2024): six functions, including Govern.
- **SP 800-53 Revision 5** (September 2020): the control catalogue used for federal systems.
  `VERIFY:` the latest patch release (csrc.nist.gov refused automated access).
- **SP 800-171 Revision 3** (May 2024) supersedes Revision 2 at NIST, but **CMMC still requires
  Revision 2**.
- **For a software product:** record which revision each contract names.

## Software supply chain attestation (OMB M-26-05)

- **Status:** the government-wide attestation requirement of OMB M-22-18 and M-23-16 is
  **Blocked, repealed or lapsed**: rescinded on 23 January 2026.
- Each agency now sets its own assurance requirements. It may still ask for the Secure Software
  Development Attestation Form or contract for a software bill of materials (for cloud, of the
  runtime production environment).
- **For a software product:** be able to produce an SBOM on request and map your development
  practice to NIST SP 800-218; ask each agency what it requires.
