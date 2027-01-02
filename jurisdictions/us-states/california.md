<!-- last checked: 2027-01-02 -->
# California

## In short

The CCPA (as amended by Proposition 24, the CPRA) binds for-profit businesses that cross one of
three thresholds. The dollar thresholds and fines went up on 1 January 2027. Regulations on
automated decision-making (ADMT), risk assessments and cybersecurity audits are in force, and
the ADMT duties now bite. Browsers must offer an opt-out signal from 1 January 2027. Data
brokers must already process deletions through the state's DROP platform.

Section numbers are Civil Code unless marked "Regs" (Cal. Code Regs. tit. 11).

| Instrument | Type | Status | Key date | Who it binds | Official text |
|---|---|---|---|---|---|
| CCPA/CPRA, §1798.100-1798.199.100 | Statute | **In force** | New thresholds 1 Jan 2027 | Businesses over a threshold; their service providers and contractors | [CPPA statute PDF](https://cppa.ca.gov/regulations/pdf/20270101_ccpa_statute.pdf) |
| CCPA Regulations, Regs §7000 ff. | Regulation | **In force** (text effective 29 Oct 2026) | ADMT compliance by 1 Jan 2027 | Same | [Current regulations](https://cppa.ca.gov/regulations/pdf/ccpa_regs_coic.pdf) |
| Browser opt-out signal, §1798.136 | Statute | **In force** | 1 Jan 2027 | Anyone who develops or maintains a browser | [CPPA statute PDF](https://cppa.ca.gov/regulations/pdf/20270101_ccpa_statute.pdf) |
| Delete Act, §1798.99.80 ff. | Statute and regulation | **In force** | Deletion cycle since 1 Aug 2026 | Data brokers | [Statute](https://cppa.ca.gov/regulations/pdf/data_broker_reg_delete_act_statute_eff_20270101.pdf), [DROP rules](https://cppa.ca.gov/regulations/pdf/data_broker_drop_reg_eff_20270101.pdf) |

## CCPA / CPRA

- **Status:** In force.
- **Scope:** a for-profit entity doing business in California that meets one of these
  (§1798.140(d)(1)): annual gross revenue above **$28,488,750** (2027-2028 figure; base
  $25,000,000, [CPI notice](https://cppa.ca.gov/regulations/cpi_adjustment.html)); buys, sells
  or shares the personal information of 100,000 or more consumers or households a year; or
  gets 50% or more of annual revenue from selling or sharing it. Affiliates with common
  branding can be pulled in (§1798.140(d)(2)).
- **Duties by role:**
  - Business: notice at collection, and purpose limitation and proportionality (§1798.100).
  - Business: honour rights to delete (§1798.105), correct (§1798.106), know (§§1798.110,
    1798.115), opt out of sale or sharing (§1798.120), limit use of sensitive information
    (§1798.121), and not retaliate (§1798.125).
  - Business: "Do Not Sell or Share My Personal Information" and "Limit the Use of My
    Sensitive Personal Information" links, or the permitted alternatives (§1798.135).
  - Business that sells or shares: treat a qualifying opt-out preference signal as a valid
    opt-out for the browser, the device, any linked profile and, if known, the person
    (Regs §7025(b)-(c)), and show on the site whether it was processed (Regs §7025(c)(6)).
  - Business: reasonable security (§1798.100; private action in §1798.150).
- **Dates:** confirm a request within 10 business days, answer within 45 calendar days
  (Regs §7021(a)-(b)), extendable once by 45 days with notice (§1798.130). Opt-outs of
  sale or sharing: as soon as feasible and within 15 business days (Regs §7026(f)).
- **Penalties:** administrative fines up to **$2,849** per violation, or **$8,547** per
  intentional violation or violation involving a consumer known to be under 16 (§1798.155,
  CPI-adjusted); the same figures as civil penalties in an Attorney General action
  (§1798.199.90). **Private right of action only for data breaches** caused by a failure of
  reasonable security: **$114 to $855** per consumer per incident or actual damages
  (§1798.150), after 30 days' written notice for statutory damages (§1798.150(b)).
- **Authority:** California Privacy Protection Agency
  ([rulemaking page](https://cppa.ca.gov/regulations/)) and the Attorney General.
- **For a software product:** a rights-request queue with confirmation and deadline timers;
  two footer links or a combined choices page; server-side handling of `Sec-GPC` style
  signals that also updates the stored profile; an on-screen "Opt-Out Request Honored"
  state; sensitive-data flags that can restrict use; service-provider contracts that forward
  deletions.

## SB 923 (2026 amendment)

- The agency's statute text effective 1 January 2027 is labelled the SB 923 update. The
  agency described the bill as widening deletion to all personal information whatever its
  source and requiring online businesses to offer more request methods, such as a web form
  ([CPPA update](https://cppa.ca.gov/meetings/materials/20260806_07_12_1791b7.pdf), written
  before passage).
- The text now reads: deletion covers information "collected from or about the consumer"
  (§1798.105(a)); an online-only business with a direct relationship must provide an email
  address **and** an online method such as a web form or portal (§1798.130(a)(1)).
- `ASSUMED:` those two points are the SB 923 changes; the chaptered bill was not opened.
- **For a software product:** delete data obtained from third parties too; add a web form.

## Automated decisions, risk assessments, cybersecurity audits (Regs)

- **ADMT for significant decisions** (Regs Art. 11, §7200 ff.): compliance by **1 January
  2027** for ADMT already in use, and from first use after that (§7200(b)). Give a pre-use
  notice (§7220), an opt-out unless an exception such as a human appeal applies (§7221), and
  access on request (§7222).
- **Risk assessments** (Regs §7150 ff.): required before selling or sharing, processing
  sensitive information, using ADMT for a significant decision, certain automated inferences,
  or training such ADMT or identity and biometric technology (§7150(b)). Processing that
  started before 1 January 2026 and continues must be assessed by **31 December 2027**
  (§7155(b)). Summaries of 2026 and 2027 assessments are due to the Agency by **1 April
  2028**, then each 1 April (§7157(a)). Keep them for as long as processing continues or five
  years, whichever is longer (§7155(c)).
- **Cybersecurity audits** (Regs §7120 ff.): apply if selling or sharing gives 50% or more of
  revenue, or the business is over the revenue threshold **and** processed information of
  250,000 or more consumers or households, or sensitive information of 50,000 or more
  (§7120(b)). First report due **1 April 2028** (revenue above $100M), **1 April 2029**
  ($50M to $100M), **1 April 2030** (below $50M) (§7121(a)).
- **For a software product:** an ADMT inventory; a notice and opt-out or human-appeal path
  before each significant decision; a risk-assessment record per processing activity; logging
  good enough for an outside auditor. Law on AI systems as such is covered in
  [EU-AI-Act](https://github.com/bioztar/EU-AI-Act).

## Browser opt-out signal (§1798.136)

- **Status:** In force, operative 1 January 2027 (§1798.136(f)).
- **Duty:** a browser must let the consumer turn on an opt-out preference signal, easy to
  find, and say publicly how it works (§1798.136(a)-(b)).
- **Safe harbour:** the browser maker is not liable for a recipient's violation
  (§1798.136(d)).
- **For a software product:** if you ship a browser, including an embedded one that fits the
  definition in §1798.136(e)(1), add the setting and the disclosure. Websites should expect
  more signal traffic.

## Delete Act and DROP

- **Status:** In force.
- **Scope:** "data broker" is a business that knowingly collects and sells to third parties
  personal information of a consumer it has no direct relationship with, subject to
  exclusions (§1798.99.80(c)).
- **Duties:** register by 31 January after each year you meet the definition
  (§1798.99.82(a)); annual fee **$9,500** plus a payment fee (DROP regulations). Since **1
  August 2026**, access the deletion mechanism at least every 30 days, process requests
  within 30 days, opt out unverifiable requests instead, and pass both on to service providers
  (§1798.99.86(c)). Keep deleting every 30 days and stop selling or sharing new data on those
  people (§1798.99.86(d)). Independent audit from **1 January 2028**, every three years
  (§1798.99.86(e)).
- **Penalties:** $200 a day for failing to register; $200 per deletion request per day for
  failing to delete, plus costs (§1798.99.82(c)-(d)).
- **For a software product:** a scheduled job that pulls DROP lists, matches and deletes,
  keeps a suppression list that blocks re-ingestion, and records each run for audit.

## Proposed or pending

- **Opt-out preference signal regulations:** comment period 4 December 2026 to 20 January
  2027 ([CPPA rulemaking](https://cppa.ca.gov/regulations/)). Creates no duty.
- **Data broker and DROP audit regulations:** comment period 13 November 2026 to 6 January
  2027 (same page). Creates no duty.

## Blocked, repealed or lapsed

- Age-Appropriate Design Code litigation: see [children.md](children.md).

## Could not verify

- `VERIFY:` Civil Code §1798.82 (breach notification), including any fixed deadline added by
  SB 446 (2025): [leginfo.legislature.ca.gov](https://leginfo.legislature.ca.gov/) returned
  403. The [Attorney General page](https://oag.ca.gov/privacy/databreach/reporting) confirms
  only the sample-copy filing when more than 500 residents are notified.
- `VERIFY:` code sections outside the agency's PDFs, which are published only on leginfo.

## Check next

- 31 January 2027 data-broker registration.
- Final text of the signal and audit rulemakings.
- 31 December 2027 risk-assessment backlog date and 1 April 2028 first filings.
