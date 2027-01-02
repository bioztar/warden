<!-- last checked: 2027-01-02 -->
# United States: state privacy and security law

## In short

There is no single US state standard. A company selling nationwide meets a patchwork of
comprehensive privacy acts (many share Virginia's controller-and-processor structure;
California differs), breach laws in
the states where affected people live, and targeted laws on biometrics, health data, children
and data brokers. Start with California, the [comparison table](comparison.md) and the breach
clocks. Several laws began on 1 January 2027; others are blocked in court. This is a summary
for software teams, not legal advice. Federal law is outside this folder.

| Instrument | Type | Status | Key date | Who it binds | Official text |
|---|---|---|---|---|---|
| [Comprehensive privacy acts, all states found](comparison.md) | Statutes | **In force** in most; Alabama and Vermont **Adopted, not yet applying** | 1 May 2027 (AL), 1 Jan 2028 (VT) | Businesses over each state's threshold | [sources](sources.md) |
| [California CCPA/CPRA, regulations, Delete Act](california.md) | Statute and regulation | **In force** | New thresholds 1 Jan 2027 | Businesses over a threshold; data brokers | [CCPA](https://cppa.ca.gov/regulations/pdf/20270101_ccpa_statute.pdf) |
| [Texas TDPSA, biometrics, breach, minors, brokers](texas.md) | Statutes | **In force** | 1 Jul 2024 | Most non-small businesses | [ch. 541](https://tcss.legis.texas.gov/resources/BC/htm/BC.541.htm) |
| [Virginia CDPA and breach law](virginia.md) | Statutes | **In force** (social-media hour limit blocked) | 1 Jan 2023 | Controllers over a threshold | [ch. 53](https://law.lis.virginia.gov/vacodefull/title59.1/chapter53/) |
| [Colorado Privacy Act and amendments](colorado.md) | Statute and rules | **In force** | 1 Jul 2023 | Controllers over a threshold; minors rules at any size | [rules](https://www.sos.state.co.us/CCR/GenerateRulePdf.do?ruleVersionId=12259) |
| [New York SHIELD, DFS Part 500, minors](new-york.md) | Statutes and regulation | **In force**; SAFE for Kids **Adopted, not yet applying** | 25 Jan 2027 | Holders of residents' data; DFS firms | [§899-bb](https://www.nysenate.gov/legislation/laws/GBS/899-BB) |
| [Washington My Health My Data and breach law](washington.md) | Statutes | **In force** | 31 Mar 2024 | Anyone handling health data | [RCW 19.373](https://app.leg.wa.gov/RCW/default.aspx?cite=19.373&full=true) |
| [Illinois BIPA](illinois.md) | Statute | **In force** | Amended 2 Aug 2024 | Private entities with biometrics | [opinion quoting it](https://www.illinoiscourts.gov/Resources/f71510f1-fb2a-43d8-ba14-292c8009dfd9/123186.pdf) |
| [Children, age assurance and design laws](children.md) | Statutes | Mixed; see court status per law | 1 Jan 2027 (CA, VT) | Services used by minors | [sources](sources.md) |
| [Data-broker laws](data-brokers.md) | Statutes | **In force** | 1 Jan 2027 (CT, VT changes) | Data brokers | [sources](sources.md) |
| [Breach notification overview](breach-notification.md) | Statutes | **In force** | Clocks of 30 to 60 days | Data holders | [sources](sources.md) |

## What changed on 1 January 2027

- **Oklahoma** (SB 546) and **Louisiana** (Act 502) comprehensive privacy acts started
  ([comparison](comparison.md)).
- **Delaware's** amended privacy act applies: lower thresholds and stricter sensitive-data
  rules (6 Del. C. ch. 12D).
- **California:** SB 923 update to the CCPA (deletion and request methods); AB 1043 age
  signals; higher revenue threshold and fines; ADMT duties due; browser opt-out
  signal (§1798.136); first cybersecurity-audit period for businesses with revenue above
  $100M ([california.md](california.md)); AB 1709 and AB 56 for minors
  ([children.md](children.md)).
- **Utah:** motor-vehicle privacy part ([comparison](comparison.md)).
- **Connecticut:** data brokers may not sell or license unregistered
  ([data-brokers.md](data-brokers.md)).
- **Vermont:** design code in force; new data-broker registration rules
  ([children.md](children.md), [data-brokers.md](data-brokers.md)).

## Dates ahead

| Date | What |
|---|---|
| 25 Jan 2027 | New York SAFE for Kids starts |
| 31 Jan 2027 | California data-broker registration |
| 15 Apr 2027 | New York DFS annual certification |
| 1 May 2027 | Alabama privacy act |
| 1 Jul 2027 | Kentucky smart-TV changes; Minnesota addictive social media rules |
| 31 Dec 2027 | California risk assessments for older processing |
| 1 Jan 2028 | Vermont privacy act |
| 1 Apr 2028 | California first risk-assessment filings and first audit reports |

## Proposed or pending

- California rulemakings on opt-out signals and broker audits ([california.md](california.md)).
- 2027 state legislative sessions. No bill was tracked. A bill creates no duty.

## Blocked, repealed or lapsed

- Parts of the California Age-Appropriate Design Code; the Virginia one-hour social-media
  limit ([children.md](children.md)).
- New York health information privacy bill S929, vetoed 19 December 2025.

## Could not verify

- `VERIFY:` New Hampshire, New Jersey, Tennessee, Indiana and Rhode Island comprehensive acts:
  official text refused access, did not answer or rendered only with scripts.
- `VERIFY:` a third-party tracker reports a New Hampshire children's-data restriction
  starting 1 January 2027; not confirmed on an official page.
- `VERIFY:` Colorado's codified statute; California code sections outside the agency PDFs;
  the Illinois compiled statute; Oregon's statute (agency pages used).
- See the "Could not verify" section of each file and [sources.md](sources.md).

## Check next

- The five unverified states; court dockets in [children.md](children.md); breach laws of the
  remaining states; other states' health, biometric and broker laws.
- Law about AI is covered in [EU-AI-Act](https://github.com/bioztar/EU-AI-Act).
