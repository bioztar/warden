<!-- last checked: 2027-01-02 -->
# Texas

## In short

Texas applies its privacy act to almost every company that is not a small business, with no
volume threshold. It also has a biometric law with large penalties, a 60-day breach deadline
with a 30-day Attorney General report, a data-broker registry and duties for services where
minors socialise. All sections are in the Business & Commerce Code.

| Instrument | Type | Status | Key date | Who it binds | Official text |
|---|---|---|---|---|---|
| Texas Data Privacy and Security Act, ch. 541 | Statute | **In force** | 1 Jul 2024 | Non-small businesses processing or selling personal data | [ch. 541](https://tcss.legis.texas.gov/resources/BC/htm/BC.541.htm) |
| Biometric identifiers, §503.001 | Statute | **In force** | Amended 1 Jan 2026 | Anyone capturing biometrics for a commercial purpose | [ch. 503](https://tcss.legis.texas.gov/resources/BC/htm/BC.503.htm) |
| Breach notice and data security, ch. 521 | Statute | **In force** | — | Businesses holding sensitive personal information | [ch. 521](https://tcss.legis.texas.gov/resources/BC/htm/BC.521.htm) |
| Use of digital services by minors (SCOPE), ch. 509 | Statute | **In force**; §§509.053 and 509.056(1) enjoined, see [children.md](children.md) | 1 Sep 2024 | Social-interaction services | [ch. 509](https://tcss.legis.texas.gov/resources/BC/htm/BC.509.htm) |
| Data brokers, ch. 510 | Statute | **In force** | Amended 1 Sep 2025 | Data brokers over a threshold | [ch. 510](https://tcss.legis.texas.gov/resources/BC/htm/BC.510.htm) |

## Texas Data Privacy and Security Act (ch. 541)

- **Status:** In force since 1 July 2024; the authorised-agent signal part since 1 January
  2025 ([H.B. 4](https://capitol.texas.gov/tlodocs/88R/billtext/html/HB00004F.htm)). H.B. 149
  (2025) §3 amended processor duties in §541.104 from 1 January 2026.
- **Scope:** a person doing business in Texas or producing something Texans consume, that
  processes or sells personal data and is not a small business as the US Small Business
  Administration defines it (§541.002(a)). Exempt: state bodies, GLBA financial
  institutions, HIPAA covered entities and associates, non-profits, higher education and
  certain utilities (§541.002(b)).
- **Duties by role:**
  - Controller: confirm and access, correct, delete, portable copy, opt out of targeted
    advertising, sale and profiling (§541.051(b)).
  - Controller: two or more request methods; no new account required (§541.055(a)-(b)).
  - Controller: minimise, secure, no incompatible purposes, **consent for sensitive data**
    (§541.101); privacy notice, including "NOTICE: We may sell your sensitive personal data."
    where that applies (§541.102).
  - Controller: data protection assessments for targeted advertising, sale, risky profiling
    and other listed processing (§541.105).
  - Small business: still needs prior consent to sell sensitive data (§541.107).
- **Opt-out signal:** a consumer may appoint an agent through a browser setting, extension or
  device setting; honour it if you can verify residence and authority, and you may decline in
  listed cases, including when you do not process similar requests for other states
  (§541.055(e)).
- **Dates:** answer within 45 days, one extension (§541.052).
- **Penalties:** Attorney General only, up to $7,500 per violation after a 30-day cure period
  (§§541.151, .154, .155). No private right of action (§541.156).
- **For a software product:** consent gate for sensitive fields; request intake in two
  channels; agent and signal handling; assessment records; the sale notice string.

## Biometric identifiers (§503.001)

- **Status:** In force; amended effective 1 January 2026.
- **Scope:** retina or iris scan, fingerprint, voiceprint, or hand or face geometry captured
  for a commercial purpose.
- **Duties:** inform and get consent before capture (b); no sale or disclosure outside listed
  cases, reasonable care, destroy within a year after the purpose ends (c). A public image
  online is not consent (b-1). AI training is exempted unless the system is used to identify a
  specific person (e).
- **Penalties:** up to $25,000 per violation, Attorney General only (d).
- **For a software product:** consent record before enrolment; deletion timer keyed to the
  end of purpose; no biometric resale.

## Security and breach notification (ch. 521)

- **Duties:** reasonable procedures and record destruction (§521.052). Notify individuals
  without unreasonable delay and **within 60 days** of determining a breach occurred
  (§521.053(b)). A holder that does not own the data tells the owner immediately (c). Tell the
  Attorney General **within 30 days** if **250 or more** Texas residents are involved (i),
  on the online form.
- **Penalties:** $2,000 to $50,000 per violation (§521.151(a)); for failing to notify, up to
  $100 per person per day, capped at $250,000 per breach (§521.151(a-1)).
- **For a software product:** record the determination date; timers at 30 and 60 days; a
  count of affected Texans.

## Minors: ch. 509 (SCOPE)

- **Scope:** digital services where users interact socially, have a public or semi-public
  profile and post content others see (§509.002(a)), with exclusions including small
  businesses (§509.002(b)).
- **Duties for a known minor:** minimise data; no purchases, no sharing or sale of personal
  identifying information, no precise geolocation, no targeted ads, unless a verified parent
  changes this (§509.052); prevent exposure to listed harms (§509.053); parental tools
  (§509.054); explain ranking algorithms (§509.056). Age verification where more than a third
  of content is harmful material (§509.057).
- **Penalties:** deceptive act enforced by the Attorney General (§509.151); parents may sue
  for declaration or injunction, not damages or class actions (§509.152).

## Data brokers (ch. 510)

- **Scope:** brokers that in 12 months get more than 50% of revenue from data not collected
  directly from the individuals, or revenue from such data on more than 50,000 individuals
  (§510.003(a)), with exclusions (§510.003(b)).
- **Duties:** website notice (§510.004); register with the Secretary of State, fee $300
  (§510.005); comprehensive security programme (§510.007).
- **Penalties:** at least $100 a day plus unpaid fees, capped at $10,000 in 12 months
  (§510.008(b)); security-programme violations are deceptive trade practices (§510.009).

## Proposed or pending

- The 90th Legislature meets in 2027. Nothing filed creates a duty.

## Could not verify

- The App Store Accountability Act (S.B. 2420) and its court status are in
  [children.md](children.md).
- §§509.053 and 509.056(1) are preliminarily enjoined ([children.md](children.md)).
  `VERIFY:` the second suit against ch. 509 and both appeals.
- Law on AI (H.B. 149, "TRAIGA") is covered in [EU-AI-Act](https://github.com/bioztar/EU-AI-Act).

## Check next

- 2027 regular session amendments to chs. 509, 510 and 541.
