<!-- last checked: 2027-01-02 -->
# US federal: consumer protection, children, education and communications

CFR text read in the eCFR as of 30 December 2026. Sources: [sources.md](sources.md).
Overview: [index.md](index.md). ftc.gov refused automated access, so FTC guidance and case
practice are not covered.

## FTC Act section 5 (15 U.S.C. 45)

- **Status:** **In force**.
- **Scope:** unfair or deceptive acts or practices in commerce. This is the general federal hook
  for privacy and security promises that are not kept.
- **Test for unfairness:** causes or is likely to cause substantial injury to consumers, not
  reasonably avoidable by them and not outweighed by benefits (45(n)).
- **Penalties:** orders first; civil penalties up to **$53,088** per violation for breaching a
  final order or a trade rule (15 U.S.C. 45(l), (m); 16 CFR 1.98, January 2025 amounts). No
  private right of action (`ASSUMED:` from section 45, which provides none).
- **For a software product:** make the privacy policy, marketing claims and actual data flows
  match. Keep evidence for every security claim. Review third-party SDKs and pixels.
- **Source:** [15 U.S.C. 45](https://www.govinfo.gov/link/uscode/15/45),
  [16 CFR 1.98](https://www.ecfr.gov/current/title-16/part-1)

## Children's Online Privacy Protection Rule (16 CFR part 312)

- **Status:** **In force**. Amendments of 22 April 2025 (90 FR 16918) took effect 23 June 2025,
  with compliance due **22 April 2026** (except certain safe harbor programme provisions in
  312.11).
- **Scope:** operators of sites and services directed to children under **13**, and operators with
  actual knowledge that they collect from a child (312.2, 312.3). "Personal information" includes
  persistent identifiers, government-issued identifiers and biometric identifiers (312.2).
- **Duties:**
  - Online notice and direct notice to parents (312.4).
  - Verifiable parental consent before collection, use or disclosure; separate option to consent to
    collection without consenting to third-party disclosure, unless integral (312.5(a)).
  - Parental review and deletion (312.6); no conditioning participation on excess data (312.7).
  - A **written information security programme** with a named coordinator, annual risk assessment,
    testing and annual evaluation; diligence and written assurances from recipients (312.8).
  - A **written retention policy** giving purposes, business need and deletion timeframe, published
    in the online notice. No indefinite retention (312.10).
- **Penalties:** FTC trade rule violation, up to $53,088 per violation (16 CFR 1.98). `ASSUMED:`
  no private right of action.
- **For a software product:** decide per product whether it is child-directed, mixed audience or
  general; age-screen where mixed; store consent method, time and scope (with a separate
  third-party flag); a parent dashboard for review and delete; a scheduled deletion job that
  matches the published retention policy.
- **Source:** [16 CFR 312](https://www.ecfr.gov/current/title-16/part-312),
  [2025 amendments](https://www.federalregister.gov/documents/2025/04/22/2025-05904/childrens-online-privacy-protection-rule)

## FERPA (20 U.S.C. 1232g; 34 CFR part 99)

- **Status:** **In force**.
- **Scope:** educational agencies and institutions receiving Department of Education funds, and
  their education records. Vendors are reached through their school customers.
- **Duties relevant to vendors:** a contractor may receive records without consent as a "school
  official" only if it performs a function the school would otherwise use employees for, is under
  the school's direct control as to use and maintenance of records, and follows the use and
  redisclosure limits (34 CFR 99.31(a)(1)(i)(B), 99.33(a)). Schools must limit access to
  legitimate educational interest (99.31(a)(1)(ii)) and authenticate recipients (99.31(c)).
  Access requests: within **45 days** (99.10(b)).
- **Penalties:** the lever is federal funding (20 U.S.C. 1232g). `ASSUMED:` no private right of
  action.
- **For a software product:** put direct control and no-secondary-use terms in school contracts;
  role-based access per school; export and deletion tools so the school can meet access requests.
- **Source:** [34 CFR 99](https://www.ecfr.gov/current/title-34/part-99),
  [20 U.S.C. 1232g](https://www.govinfo.gov/link/uscode/20/1232g)

## Video Privacy Protection Act (18 U.S.C. 2710)

- **Status:** **In force**. Read broadly by the Supreme Court on **9 December 2026**.
- **Scope:** "video tape service providers" (businesses renting, selling or delivering prerecorded
  video or similar audio-visual materials) and their "consumers" (renters, purchasers,
  subscribers).
- **New reading:** in *Salazar v. Paramount Global*, No. 25-459, the Court held unanimously that a
  person is a consumer if they rent, buy or subscribe to **any** good or service from a video tape
  service provider, not only a video one. The claimant had subscribed to an email newsletter and
  watched free videos on a site with a Meta pixel. The case was sent back to the lower courts.
- **Duties:** no knowing disclosure of personally identifiable viewing information without
  informed, written consent, which may be electronic, separate from other terms, and given at the
  time or in advance for at most two years, with clear ways to withdraw (2710(b)(2)(B)).
- **Penalties:** private right of action: actual damages but **not less than $2,500**, punitive
  damages and fees; two-year limitation from act or discovery (2710(c)).
- **For a software product:** if you serve video and any user signs up for anything, check every
  pixel and SDK on video pages. Block the video title or URL from third parties until a separate
  VPPA consent is recorded, with its expiry and withdrawal.
- **Source:** [18 U.S.C. 2710](https://www.govinfo.gov/link/uscode/18/2710),
  [opinion](https://www.supremecourt.gov/opinions/26pdf/25-459_new_o7jp.pdf)

## Telephone Consumer Protection Act (47 U.S.C. 227; 47 CFR 64.1200)

- **Status:** **In force**. New consent revocation rules apply since **25 November 2026**
  (91 FR 67214).
- **Scope:** calls and texts using autodialers or artificial or prerecorded voices, telemarketing,
  and the national do-not-call registry.
- **Duties:**
  - Prior express consent, written for telemarketing (64.1200(a)(1)-(2)).
  - No telephone solicitations to residential subscribers before 8 a.m. or after 9 p.m. local time
    or to registry numbers; use a registry copy no older than 31 days (64.1200(c)).
  - **Revocation** (64.1200(a)(10)-(11)): a caller may designate exclusive methods (automated
    voice or key press, reply words such as STOP, or a named website or number), disclosed on the
    call or text. Without a designation, any reasonable means counts. Honour within **10 business
    days**. A revocation from an informational message may be limited to that category; one from
    a marketing message stops all marketing from that caller. A confirmation text is allowed if it
    carries no marketing.
- **Penalties:** private right of action: actual loss or **$500** per violation, up to three times
  for wilful or knowing violations (227(b)(3), (c)(5)).
- **Changed or gone:** the 2023 "one-to-one consent" wording is **Blocked**: vacated by a court,
  mandate 30 April 2025, and removed from the rules on 29 August 2025 (90 FR 42137). The delayed
  "revoke-all" provision previously set for 31 January 2027 was **superseded** by the
  25 November 2026 rule. Further revocation changes are **Proposed** (91 FR 67239).
- **For a software product:** store consent text, time, number and source; an opt-out parser for
  the listed words; per-category and global suppression lists; a 10-business-day SLA measured and
  logged; registry scrub at least every 31 days; quiet hours by recipient time zone.
- **Source:** [47 U.S.C. 227](https://www.govinfo.gov/link/uscode/47/227),
  [47 CFR 64](https://www.ecfr.gov/current/title-47/part-64),
  [2026 revocation rule](https://www.federalregister.gov/documents/2026/10/26/2026-21821/enhancing-the-ability-of-consumers-to-control-the-robocalls)

## CAN-SPAM Act (15 U.S.C. 7701 et seq.; 16 CFR part 316)

- **Status:** **In force**.
- **Scope:** commercial email.
- **Duties:** no false headers or deceptive subjects (7704(a)(1)-(2)); a working opt-out that stays
  usable for at least 30 days (7704(a)(3)); stop within **10 business days** of an opt-out
  (7704(a)(4)); identify advertising, give opt-out notice and a physical postal address
  (7704(a)(5)).
- **Penalties:** enforced by the FTC as a trade rule violation, by sector regulators, state
  attorneys general and internet access providers (7706). No general consumer right of action
  (`ASSUMED:` from 7706).
- **For a software product:** one suppression list across all sending systems, an unsubscribe
  link and postal address in templates, and a deadline monitor.
- **Source:** [15 U.S.C. 7704](https://www.govinfo.gov/link/uscode/15/7704),
  [7706](https://www.govinfo.gov/link/uscode/15/7706),
  [16 CFR 316](https://www.ecfr.gov/current/title-16/part-316)

## Wiretap, stored communications and computer access laws

- **Status:** **In force**.
- **Interception** (18 U.S.C. 2511): intercepting communications is an offence; a private party may
  do so where it is a party or has one party's consent, unless for a criminal or tortious purpose
  (2511(2)(d)). Civil damages include statutory damages of the greater of $100 per day or $10,000
  (2520(c)(2)). State laws may require all parties to consent; not covered here.
- **Stored communications** (2701-2702): unauthorised access is an offence; providers to the public
  may not disclose contents except as listed.
- **Extraterritorial reach** (2713): providers must preserve and produce data in their possession,
  custody or control **wherever it is located**. This matters for any foreign-data-residency claim.
- **Computer access** (18 U.S.C. 1030): unauthorised access offences and a civil action.
- **For a software product:** disclose session replay and chat recording and collect consent;
  have a documented process for government data requests, including data held outside the US.
- **Source:** [2511](https://www.govinfo.gov/link/uscode/18/2511),
  [2520](https://www.govinfo.gov/link/uscode/18/2520),
  [2701](https://www.govinfo.gov/link/uscode/18/2701),
  [2702](https://www.govinfo.gov/link/uscode/18/2702),
  [2713](https://www.govinfo.gov/link/uscode/18/2713),
  [1030](https://www.govinfo.gov/link/uscode/18/1030)

## TAKE IT DOWN Act, platform removal duty (Public Law 119-12)

- **Status:** **In force**; platform process required since **19 May 2026** (one year after
  approval on 19 May 2025).
- **Scope:** public websites and apps that primarily host user-generated content, or regularly
  publish non-consensual intimate content; email and broadband are excluded.
- **Duties:** a plain-language notice and removal process; remove a validly reported intimate
  depiction as soon as possible and within **48 hours**, and make reasonable efforts to remove
  identical copies.
- **Penalties:** FTC enforcement as a trade rule violation, including against non-profits.
- **For a software product:** a report form (signature, location of the content, good-faith
  statement, contact), a 48-hour timer, and hash matching for copies.
- The offences covering AI-generated depictions are AI law; see
  [EU-AI-Act](https://github.com/bioztar/EU-AI-Act).
- **Source:** [Public Law 119-12](https://www.govinfo.gov/content/pkg/PLAW-119publ12/html/PLAW-119publ12.htm)
