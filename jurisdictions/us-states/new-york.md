<!-- last checked: 2027-01-02 -->
# New York

## In short

`ASSUMED:` New York has no comprehensive privacy act (none was found). It binds software companies through the SHIELD Act
(security and breach notice), the Child Data Protection Act, and, for DFS-licensed financial
firms and their vendors, the Part 500 cybersecurity regulation. The SAFE for Kids Act on
addictive feeds starts on **25 January 2027**. A health-information privacy bill was vetoed in
December 2025.

| Instrument | Type | Status | Key date | Who it binds | Official text |
|---|---|---|---|---|---|
| SHIELD: breach notice, Gen. Bus. Law §899-aa | Statute | **In force** | 30-day deadline | Holders of New Yorkers' private information | [§899-aa](https://www.nysenate.gov/legislation/laws/GBS/899-AA) |
| SHIELD: data security, §899-bb | Statute | **In force** | — | Same | [§899-bb](https://www.nysenate.gov/legislation/laws/GBS/899-BB) |
| DFS cybersecurity, 23 NYCRR Part 500 | Regulation | **In force** | Last phase-in 1 Nov 2025 | DFS-authorised "covered entities" | [Part 500](https://www.dfs.ny.gov/cybersecurity/23-NYCRR-Part-500) |
| Child Data Protection Act, §899-ee ff. | Statute | **In force** | 20 Jun 2025 | Operators of services used by minors | [§899-ff](https://www.nysenate.gov/legislation/laws/GBS/899-FF) |
| SAFE for Kids Act, §1500 ff. | Statute | **Adopted, not yet applying** | 25 Jan 2027 | Addictive social media platforms | [§1501](https://www.nysenate.gov/legislation/laws/GBS/1501) |

## Breach notification (§899-aa)

- **Trigger:** access to or acquisition without authorisation of computerised "private
  information": identifiers with social security, licence, financial, biometric, medical or
  health-insurance data, or an online login (subd. 1).
- **Duties:** notify residents without unreasonable delay and **within 30 days** of discovery,
  subject to law-enforcement delay (subd. 2, 4). A non-owner notifies the owner immediately and
  within 30 days (subd. 3). Also notify the Attorney General, Department of State, State Police
  and DFS (subd. 8(a)); consumer reporting agencies if more than 5,000 residents (subd. 8(b)).
  An inadvertent internal exposure unlikely to cause harm need not be notified (subd. 2(a)).
- **Penalties:** Attorney General actions; actual losses where notice was not given; for
  knowing or reckless violations, the greater of $5,000 or $20 per failed notice, capped at
  $250,000 (subd. 6(a)).
- **For a software product:** a 30-day timer from discovery; one notice package for four
  authorities; a resident count.

## Data security (§899-bb)

- **Duty:** reasonable safeguards, including disposal (subd. 2(a)). Meet it by complying with
  GLBA, HIPAA or Part 500 rules, or by running a programme with listed administrative,
  technical and physical safeguards (subd. 2(b)). Small businesses (fewer than 50 employees,
  or under $3M revenue, or under $5M assets) scale the programme (subd. 1(c), 2(c)).
- **Penalties:** deceptive act; civil penalty up to $5,000 per violation
  ([§350-d](https://www.nysenate.gov/legislation/laws/GBS/350-D)); no private right of action
  (subd. 2(d)-(e)).

## DFS cybersecurity regulation (23 NYCRR Part 500)

- **Status:** In force; second amendment effective 1 November 2023 (§500.21(b)), with the last
  items, multi-factor authentication (§500.12) and asset inventory (§500.13(a)), due two years
  later (§500.22(d)(4)).
- **Scope:** anyone operating under a licence, registration or similar authorisation under the
  Banking, Insurance or Financial Services Law (§500.1(e)). "Class A" companies have extra
  duties (§500.1(d)). Small firms get a limited exemption: fewer than 20 workers, or under
  $7.5M revenue, or under $15M assets (§500.19(a)).
- **Duties:** programme and policy (§§500.2-500.3), CISO and board oversight (§500.4),
  vulnerability management (§500.5), audit trail (§500.6), access privileges (§500.7), risk
  assessment (§500.9), third-party service provider policy (§500.11), MFA for any individual
  accessing any information system (§500.12), asset inventory and disposal (§500.13),
  encryption in transit and at rest (§500.15), incident response and continuity (§500.16).
- **Dates:** incident notice **within 72 hours** (§500.17(a)); annual certification or
  acknowledgment of non-compliance **by 15 April**, records kept five years (§500.17(b));
  extortion payment notice within 24 hours and explanation within 30 days (§500.17(c)).
- **Penalties:** DFS enforcement; a single prohibited act or failure is a violation (§500.20).
- **For a software product:** vendors to DFS firms should offer MFA, audit logs, encryption
  at rest, an asset export and fast incident notice, because customers must require them.

## Child Data Protection Act (§899-ee to §899-nn)

- **Status:** In force since 20 June 2025 (signed 20 June 2024, effective one year later,
  [S7695B](https://www.nysenate.gov/legislation/bills/2023/S7695/amendment/B)).
- **Scope:** users known to be under 18, or using a service primarily directed to minors
  (§899-ee).
- **Duties:** under 13, process only as COPPA allows; 13 to 17, only if strictly necessary or
  with informed consent (§899-ff(1)-(3)). No purchase or sale of their data (§899-ff(5)).
  Delete, and tell third-party operators, within 30 days of learning a user is covered
  (§899-ff(6)). Treat a device signal that the user is a minor as binding (§899-ii).
- **Penalties:** Attorney General; injunction, restitution, disgorgement and up to $5,000 per
  violation (§899-mm).
- **For a software product:** an age flag that switches off non-essential processing; honour
  device signals; a 30-day deletion job.

## SAFE for Kids Act (§1500 ff.) — starts 25 January 2027

- **Duties:** no addictive feed to a user unless age determination shows they are not a minor
  or a parent consents (§1501(1)); no feed notifications to a known minor between midnight and
  6 a.m. Eastern without parental consent (§1502); age data used only for that purpose and
  deleted at once (§1501(3)).
- **Penalties:** Attorney General; up to $5,000 per violation, and no action earlier than 180
  days after 25 January 2027, which is late July 2027 (§1508(1)).
- **For a software product:** non-personalised default feed; quiet hours; age assurance that
  follows the Attorney General's regulations.

## Blocked, repealed or lapsed

- **Health information privacy bill, S929 (2025):** vetoed on 19 December 2025
  ([bill page](https://www.nysenate.gov/legislation/bills/2025/S929)). Creates no duty.

## Could not verify

- `VERIFY:` the SAFE for Kids regulations (the Attorney General page tried returned 404) and
  any pending challenge to either minors' act.
- AI law (for example the RAISE Act) is covered in
  [EU-AI-Act](https://github.com/bioztar/EU-AI-Act).

## Check next

- 25 January 2027 SAFE for Kids start; 15 April 2027 Part 500 certification.
