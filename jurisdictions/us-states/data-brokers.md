<!-- last checked: 2027-01-02 -->
# Data-broker laws

## In short

Five state regimes were checked: California, Connecticut, Oregon, Texas and Vermont. All make
brokers register. California already makes them delete on request through one state platform,
and Connecticut will from late 2028. Connecticut's registration duty and Vermont's much heavier
registration (bond, detailed disclosures) start on **1 January 2027**. Other states may have
broker laws that were not checked.

| State | Status | Registration | Fee | Deletion platform | Penalty for not registering | Source |
|---|---|---|---|---|---|---|
| California, Delete Act, Civ. Code §1798.99.80 ff. | **In force** | By 31 Jan (§1798.99.82(a)) | $9,500 | DROP, since 1 Aug 2026 | $200 a day | [california.md](california.md) |
| Connecticut, P.A. 26-64 §§1-10 | **In force** from 1 Oct 2026; no unregistered sale from 1 Jan 2027 (§2(a)) | Expires each 31 Dec (§2(b)) | $2,500 (§2(b)) | State to build by 1 Jul 2028; brokers use it from 1 Oct 2028, every 45 days (§5) | Up to $200 a day per violation (§6) | [P.A. 26-64](https://www.cga.ct.gov/2026/ACT/PA/PDF/2026PA-00064-R00SB-00004-PA.PDF) |
| Oregon | **In force** since 1 Jan 2024 | Before collecting, selling or licensing; renewed yearly | $600 | None found | `VERIFY:` | [DFR registry page](https://dfr.oregon.gov/business/licensing/data-broker-registry/pages/index.aspx) |
| Texas, Bus. & Com. Code ch. 510 | **In force** | Secretary of State (§510.005) | $300 | None | $100 a day plus unpaid fees, capped $10,000 in 12 months (§510.008) | [ch. 510](https://tcss.legis.texas.gov/resources/BC/htm/BC.510.htm) |
| Vermont, 9 V.S.A. §§2430, 2446, 2447 | **In force**; new registration rules from 1 Jan 2027 | Within 30 days of becoming a broker, then by 1 Jul each year | $900 plus a $20,000 bond | None in §§2430, 2436, 2446, 2447; registration asks whether the broker offers deletion (§2446(a)(4)) | $200 a day plus fees and costs; $25,000 for materially incorrect information | [§2446](https://legislature.vermont.gov/statutes/section/09/062/02446) |

## Who is a data broker

- **California:** knowingly collects and sells to third parties personal information of a
  consumer it has no direct relationship with; FCRA, GLBA, insurance and certain HIPAA
  processing excluded (§1798.99.80(c)).
- **Connecticut:** a business, or part of one, that sells or licenses "brokered personal data"
  (listed identifiers, organised for sale or licence) (§1(3), (7)); FCRA and GLBA activity and
  other listed cases excluded (§7).
- **Texas:** over 50% of revenue from, or revenue from data on more than 50,000 individuals
  of, data not collected directly from them (§510.003(a)).
- **Vermont:** knowingly collects and sells or licenses brokered personal information of a
  consumer with whom there is no direct relationship (§2430(4)).

## Other duties

- **California:** deletion cycle, suppression and audits: see [california.md](california.md).
  State officials and judges are told they may use the platform (§1798.99.86.5).
- **Connecticut:** delete and stop retaining data on consumers who ask through the mechanism
  (§5); independent audits in later years (§5).
- **Vermont:** comprehensive written information security programme with listed technical
  controls (§2447); registration must state whether the broker collects listed sensitive
  categories, whether it sold or shared data with foreign actors, government, law enforcement
  or developers of generative AI, and give an opt-out web page (§2446(a)(4)).
- **Vermont breach notice, from 1 January 2027**
  ([§2436](https://legislature.vermont.gov/statutes/section/09/062/02436)): a data broker
  notifies consumers of a breach of brokered data within 45 days, and gives the Attorney
  General a preliminary description within 14 business days.
- **Texas:** website notice and a security programme (§§510.004, 510.007).

## For a software product

- Decide whether any dataset you sell or license is about people who are not your users. If
  yes, check each state above before the next filing date.
- Keep provenance (direct or indirect collection) per record; it drives the definitions.
- Build one suppression list that blocks re-ingestion after a deletion request.

## Could not verify

- `VERIFY:` Oregon's statute text and penalties (ORS 646A.593): legislature sites did not
  answer.
- Laws in other states, including any 2025-2026 enactments, were not checked.

## Check next

- 31 January 2027 California registration; 1 July 2027 Vermont renewal.
