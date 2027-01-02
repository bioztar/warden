<!-- last checked: 2027-01-02 -->
# US federal: data transfers, foreign access and surveillance

CFR text read in the eCFR as of 30 December 2026. Sources: [sources.md](sources.md).
Overview: [index.md](index.md). The CLOUD Act provision on data stored abroad is in
[consumer-children-comms.md](consumer-children-comms.md).

There is no general US restriction on sending personal data abroad among the instruments
below (`ASSUMED:` none was found). They restrict access by particular foreign countries, and
they bear on whether others may send data **into** the United States.

## DOJ sensitive data rule (28 CFR part 202, Executive Order 14117)

- **Status:** **In force** since 8 April 2025 (90 FR 1636; corrected 18 April 2025). Due
  diligence, audit and certain reporting duties apply from 6 October 2025. No further Federal
  Register amendment to the part was found.
- **Scope:** US persons (which includes anyone while physically in the United States) whose
  transactions give a **country of concern** or a **covered person** access to government-related
  data or **bulk** US sensitive personal data.
  - Countries of concern: China (including Hong Kong and Macau), Cuba, Iran, North Korea, Russia,
    Venezuela (§§ 202.208, 202.601).
  - Covered persons: entities 50% or more owned by, organised in or mainly based in a country of
    concern; entities 50% or more owned by covered persons; employees and contractors of those
    entities or governments; individuals primarily resident there; and persons the Attorney General
    designates (§ 202.211).
  - Data that counts even if anonymised, pseudonymised, de-identified or encrypted (§ 202.206).
  - Bulk thresholds, counted over the preceding 12 months and aggregated (§ 202.205):

    | Category | More than |
    |---|---|
    | Human genomic data | 100 US persons |
    | Other human 'omic data | 1,000 US persons |
    | Biometric identifiers | 1,000 US persons |
    | Precise geolocation | 1,000 US devices |
    | Personal health data | 10,000 US persons |
    | Personal financial data | 10,000 US persons |
    | Covered personal identifiers (linked identifiers such as device, advertising or account IDs) | 100,000 US persons |
    | **Combined data:** more than one category above, or a listed identifier linked to any of the first five categories (genomic and 'omic through financial) | met when any single data type reaches the **lowest** threshold among those categories (§ 202.205(g)) |

  - Government-related data has **no volume threshold**: geolocation inside listed government
    areas, and sensitive data marketed as linked to government or military personnel (§ 202.222).
- **Duties:**
  - **Prohibited:** data brokerage with a country of concern or covered person (§ 202.301);
    access to bulk human 'omic data or biospecimens (§ 202.303); evasion and knowingly directing
    such deals (§§ 202.304-202.305).
  - **Onward transfer:** brokerage with any other foreign person needs a contract clause barring
    resale to countries of concern or covered persons, and a report of known or suspected breaches
    within **14 days** (§ 202.302).
  - **Restricted:** vendor agreements (including cloud services), employment agreements and
    investment agreements are allowed only with the CISA Security Requirements (January 2025)
    and the other conditions of the part (§§ 202.248, 202.258, 202.401).
  - **Restricted transactions also need:** a data compliance program with logged data-flow
    verification and annual certification (§ 202.1001); an independent audit for each calendar
    year, report within 60 days of completing it (§ 202.1002); records kept at least **10 years**
    (§ 202.1101).
  - **Reports:** rejected offers of prohibited brokerage within 14 days (§ 202.1104). Annual report
    by **1 March** if a restricted transaction involves cloud computing and a country of concern or
    covered person owns 25% or more of the US person (§ 202.1103).
  - **Exemptions** include personal communications, informational materials, travel, US government
    business, financial services, corporate group administration, transfers required by federal law
    or international agreement, CFIUS-covered investments, telecommunications, and certain drug,
    device and clinical data (subpart E).
- **Penalties:** IEEPA. The rule states a civil maximum of the greater of $368,136 or twice the
  transaction value; wilful violations up to $1,000,000 and 20 years (§ 202.1301). The
  inflation-adjusted IEEPA figure in the Treasury guidelines is the greater of **$377,700** or
  twice the value (31 CFR part 501, appendix A). `ASSUMED:` the same adjusted figure applies to
  penalties under this rule.
- **Authority:** Department of Justice, National Security Division.
- **For a software product:**
  - Count US persons and devices over a rolling 12 months, per category **and** for combined
    datasets, where the lowest threshold in the mix can govern.
  - Screen vendors, investors, employees and data buyers for ownership and residence.
  - Audit SDKs, tracking pixels and ad exchange feeds: the rule's own examples treat sending
    advertising IDs and IP addresses to covered persons as prohibited brokerage.
  - Put the onward-transfer clause in foreign data licences; keep an auditable log of data types,
    volumes, parties, end use and transfer method.
  - Do not rely on encryption or pseudonymisation to take data out of scope.

## Protecting Americans' Data from Foreign Adversaries Act (15 U.S.C. 9901)

- **Status:** **In force** since 23 June 2024 (60 days after enactment on 24 April 2024;
  Pub. L. 118-50, division I).
- **Scope:** "data brokers": entities that for value make available data of US residents that they
  did **not** collect directly from them, to a recipient that is not a service provider. Service
  providers and products where the sensitive data is not the product are excluded (9901(c)(3)).
- **Duties:** do not sell, license, rent, trade, disclose or give access to **personally
  identifiable sensitive data** to a foreign adversary country or an entity it controls (including
  20% or more ownership). The countries are those in 10 U.S.C. 4872: China, Iran, North Korea and
  Russia. Sensitive data includes health, financial, biometric, genetic, precise location (within
  1,850 feet), private communications, log-in credentials, data about people under 17, video
  choices and online activity across sites (9901(c)(7)).
- **Penalties:** enforced by the FTC as a breach of a trade regulation rule (9901(b)); see
  [consumer-children-comms.md](consumer-children-comms.md).
- **Authority:** FTC.
- **For a software product:** if you pass on data you did not collect yourself, screen recipients
  for 20% adversary ownership. The list of countries and the ownership test differ from the DOJ
  rule, so run both.

The same 2024 law (division H) makes it unlawful to distribute, maintain, update or host
"foreign adversary controlled applications" (ByteDance and TikTok apps, and apps the President
determines), with civil penalties of up to $5,000 per user. **In force** for app stores and
hosting providers. `VERIFY:` the current status of TikTok after any divestiture.

## EU-US Data Privacy Framework (Commission Implementing Decision (EU) 2023/1795)

- **Status:** **In force** (adopted 10 July 2023). It is EU law, listed here because it governs
  transfers to US organisations. It is **under challenge**.
- **Scope:** personal data sent from the EU to US organisations on the Data Privacy Framework
  List kept by the Department of Commerce (Article 1). Only organisations under FTC or Department
  of Transportation jurisdiction can join; banks, insurance and telecom common carriage are largely
  outside FTC jurisdiction (footnote 17).
- **Duties (US organisation):** self-certify and **re-certify every year**, commit to the
  Principles, publish the privacy policy, and offer an independent recourse mechanism.
- **Open risks, as of 2 January 2027:**
  - **Court appeal.** The General Court dismissed the annulment action (T-553/23, Latombe,
    3 September 2025). The appeal **C-703/25 P** was brought on 31 October 2025. No judgment was
    found (`ASSUMED:` pending).
  - **FTC independence.** On 29 June 2026 the Supreme Court held in *Trump v. Slaughter*
    (No. 25-332) that the FTC Act's for-cause removal protection for Commissioners is
    unconstitutional. The decision relies on that protection (recitals 58-60).
  - **EDPB letter.** On 31 July 2026 the EDPB asked the Commission to assess the effect of the
    ruling on the decision. No published reply or amending decision was found. `VERIFY:`
  - The Commission can suspend, amend, repeal or limit the decision (Article 3(5)).
  - `VERIFY:` membership and working state of the Privacy and Civil Liberties Oversight Board,
    which the redress and oversight arrangements rely on (its site refused automated access).
- **For a software product:** EU customers can still rely on the Framework today. Record which
  transfers depend on it, keep standard contractual clauses with a transfer impact assessment
  ready as a fallback, and check each US recipient's listing and its annual renewal.

## FISA Title VII, including Section 702

- **Status:** extension **Adopted, not yet applying** (conditional). The repeal date was
  12 June 2026. S. 1353, listed by the White House as signed (notice of 30 December 2026), moves
  it to **17 June 2027**, as if enacted on 11 June 2026, but only once all conditions are met.
- **Conditions (S. 1353 § 2(c)):** within 45 days of enactment the Director of National
  Intelligence releases the Foreign Intelligence Surveillance Court opinion of 17 March 2026 and
  the Treasury sends Congress a Judgment Fund accounting; the Director then certifies this and
  notifies the Law Revision Counsel. The opinion was released on 21 December 2026. No
  certification was found. `VERIFY:` whether the extension has taken effect, the public law number,
  and what authority covers collection in the meantime. The Director's office stated on
  21 December 2026 that the program "has remained active".
- **Scope:** US government intelligence collection from non-US persons abroad, with help from
  US electronic communication service providers.
- **For a software product:** transfer impact assessments should treat Section 702 as live.
  Check the certification before writing that it has lapsed or been renewed.
