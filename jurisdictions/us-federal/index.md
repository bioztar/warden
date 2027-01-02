<!-- last checked: 2027-01-02 -->
# United States (federal)

A summary for software teams, not legal advice. State law is outside this folder. Status labels
are defined in [../README.md](../README.md). Sources: [sources.md](sources.md).

## In short

There is no comprehensive federal privacy law (`ASSUMED:` none was found among the instruments
and bills checked). What binds a software company today depends on its data and customers:
health (HIPAA), financial (GLBA and FCRA), children (COPPA), education (FERPA), video viewing
(VPPA), calls and email (TCPA, CAN-SPAM), and for everyone the FTC Act's ban on unfair or
deceptive practices. Foreign access to bulk sensitive data is restricted (DOJ rule, PADFA).
From 1 January 2027 the FedRAMP 2026 rules are mandatory and the Connected Vehicle Security Act
starts to apply: vehicles from covered countries are barred (with transition periods), and China
or Russia linked vehicle software is barred from model year 2027. HIPAA Privacy amendments start on
19 January 2027. CIRCIA incident reporting is still not applying, and the privacy bills in
Congress are only proposals that lapse with the 119th Congress on 3 January 2027.

## Topic files

- [health.md](health.md): HIPAA, substance use disorder records, health breach notice,
  information blocking
- [finance.md](finance.md): GLBA, Safeguards Rule, Regulation S-P, bank notices, FCRA, data
  rights rule
- [consumer-children-comms.md](consumer-children-comms.md): FTC Act, COPPA, FERPA, VPPA, TCPA,
  CAN-SPAM, wiretap and computer access laws, TAKE IT DOWN Act
- [cyber-incident.md](cyber-incident.md): SEC disclosure, CIRCIA, threat information sharing
- [data-transfers.md](data-transfers.md): DOJ sensitive data rule, PADFA, EU-US Data Privacy
  Framework, FISA 702
- [federal-procurement.md](federal-procurement.md): FISMA, FedRAMP, DFARS, CMMC, NIST, software
  attestation
- [connected-devices.md](connected-devices.md): vehicles, Cyber Trust Mark, Covered List,
  federal IoT, medical devices

## Overview

| Instrument | Type | Status | Key date | Who it binds | Official text |
|---|---|---|---|---|---|
| [HIPAA rules](health.md) | Regulation | In force | Privacy amendments: compliance 19 Jul 2027 | Covered entities, business associates | [eCFR](https://www.ecfr.gov/current/title-45/part-164) |
| [42 CFR part 2](health.md) | Regulation | In force | 2024 amendments apply 16 Feb 2026 | Substance use disorder programs and recipients | [eCFR](https://www.ecfr.gov/current/title-42/part-2) |
| [Health Breach Notification Rule](health.md) | Regulation | In force | As amended 2024 | Health apps outside HIPAA | [eCFR](https://www.ecfr.gov/current/title-16/part-318) |
| [Information blocking](health.md) | Regulation | In force | | Health IT developers, networks, providers | [eCFR](https://www.ecfr.gov/current/title-45/part-171) |
| [GLBA and Safeguards Rule](finance.md) | Statute, regulation | In force | FTC breach notice 13 May 2024 | Financial institutions | [eCFR](https://www.ecfr.gov/current/title-16/part-314) |
| [Regulation S-P](finance.md) | Regulation | In force | Smaller entities 3 Jun 2026 | Broker-dealers, funds, advisers and others | [eCFR](https://www.ecfr.gov/current/title-17/part-248) |
| [Bank incident notices](finance.md) | Regulation | In force | 36 hours (banks) | Banks, credit unions, bank service providers | [eCFR](https://www.ecfr.gov/current/title-12/part-53) |
| [FCRA](finance.md) | Statute | In force | Disclosure fee cap from 1 Jan 2027 | Consumer reporting agencies, users, furnishers | [US Code](https://www.govinfo.gov/link/uscode/15/1681b) |
| [Section 1033 data rights](finance.md) | Regulation | Blocked | Enjoined 29 Oct 2025 | Data providers | [eCFR](https://www.ecfr.gov/current/title-12/part-1033) |
| [FTC Act section 5](consumer-children-comms.md) | Statute | In force | | Most businesses | [US Code](https://www.govinfo.gov/link/uscode/15/45) |
| [COPPA Rule](consumer-children-comms.md) | Regulation | In force | Amendments: compliance 22 Apr 2026 | Online services for or knowingly collecting from under-13s | [eCFR](https://www.ecfr.gov/current/title-16/part-312) |
| [FERPA](consumer-children-comms.md) | Statute | In force | | Funded schools; vendors by contract | [US Code](https://www.govinfo.gov/link/uscode/20/1232g) |
| [VPPA](consumer-children-comms.md) | Statute | In force | Supreme Court, 9 Dec 2026 | Video tape service providers, incl. online video | [US Code](https://www.govinfo.gov/link/uscode/18/2710) |
| [TCPA](consumer-children-comms.md) | Statute, regulation | In force | Revocation rules 25 Nov 2026 | Callers and texters | [eCFR](https://www.ecfr.gov/current/title-47/part-64) |
| [CAN-SPAM](consumer-children-comms.md) | Statute, regulation | In force | | Commercial email senders | [eCFR](https://www.ecfr.gov/current/title-16/part-316) |
| [Wiretap, stored communications, CFAA](consumer-children-comms.md) | Statute | In force | | Everyone; providers | [US Code](https://www.govinfo.gov/link/uscode/18/2511) |
| [TAKE IT DOWN Act](consumer-children-comms.md) | Statute | In force | Platform process 19 May 2026 | Covered platforms | [Public law](https://www.govinfo.gov/content/pkg/PLAW-119publ12/html/PLAW-119publ12.htm) |
| [SEC cyber disclosure](cyber-incident.md) | Regulation | In force | 4 business days | SEC reporting companies | [eCFR](https://www.ecfr.gov/current/title-17/part-229) |
| [CIRCIA](cyber-incident.md) | Statute | Adopted, not yet applying | No date (no final rule) | Critical infrastructure entities | [US Code](https://www.govinfo.gov/link/uscode/6/681b) |
| [CISA 2015 sharing](cyber-incident.md) | Statute | In force, voluntary | Expires 19 Mar 2027 | Those who share threat data | [US Code](https://www.govinfo.gov/link/uscode/6/1503) |
| [DOJ sensitive data rule](data-transfers.md) | Regulation | In force | 8 Apr 2025; programs 6 Oct 2025 | US persons dealing in bulk or government data | [eCFR](https://www.ecfr.gov/current/title-28/part-202) |
| [PADFA](data-transfers.md) | Statute | In force | 23 Jun 2024 | Data brokers | [US Code](https://www.govinfo.gov/link/uscode/15/9901) |
| [EU-US Data Privacy Framework](data-transfers.md) | EU decision | In force, under challenge | Appeal C-703/25 P | US organisations that self-certify | [EU Publications](https://publications.europa.eu/resource/celex/32023D1795) |
| [FISA Section 702 extension](data-transfers.md) | Statute | Adopted, not yet applying | 17 Jun 2027 if conditions met | Electronic communication service providers | [Enrolled bill](https://www.govinfo.gov/content/pkg/BILLS-119s1353enr/html/BILLS-119s1353enr.htm) |
| [FISMA](federal-procurement.md) | Statute | In force | | Agencies and contractors running systems for them | [US Code](https://www.govinfo.gov/link/uscode/44/3554) |
| [FedRAMP](federal-procurement.md) | Statute, rules | In force | Mandatory 2026 rules 1 Jan 2027; statute repeals 23 Dec 2027 | Cloud providers to agencies | [fedramp.gov](https://www.fedramp.gov/2026/timeline/) |
| [DFARS 252.204-7012](federal-procurement.md) | Contract clause | In force | 72-hour report | Defense contractors | [eCFR](https://www.ecfr.gov/current/title-48/part-252) |
| [CMMC](federal-procurement.md) | Regulation | In force; Phase 2 suspended | Phase 1 10 Nov 2025 | Defense contractors | [eCFR](https://www.ecfr.gov/current/title-32/part-170) |
| [NIST CSF 2.0, SP 800-53, 800-171](federal-procurement.md) | Framework, standard | In force, voluntary | CSF 2.0: 26 Feb 2024 | Nobody unless called up | [NIST](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf) |
| [Connected Vehicle Security Act](connected-devices.md) | Statute | In force | Vehicles 1 Jan 2027; software model year 2027; hardware 2030; transition delays | Vehicle makers, importers, sellers, suppliers | [Enrolled bill](https://www.govinfo.gov/content/pkg/BILLS-119hr8730enr/html/BILLS-119hr8730enr.htm) |
| [BIS connected vehicle rule](connected-devices.md) | Regulation | In force | Software from model year 2027 | Vehicle makers, hardware importers | [eCFR](https://www.ecfr.gov/current/title-15/part-791) |
| [Cyber Trust Mark](connected-devices.md) | Programme | In force, voluntary | | Consumer IoT makers who opt in | [eCFR](https://www.ecfr.gov/current/title-47/part-8) |
| [FCC Covered List](connected-devices.md) | Regulation | In force | 13 Oct 2026 rule | Equipment makers and importers | [Federal Register](https://www.federalregister.gov/documents/2026/09/11/2026-18535) |
| [IoT Cybersecurity Improvement Act](connected-devices.md) | Statute | In force | 4 Dec 2022 | Agencies and their suppliers | [US Code](https://www.govinfo.gov/link/uscode/15/278g-3e) |
| [FD&C Act § 524B](connected-devices.md) | Statute | In force | March 2023 | Medical device sponsors | [US Code](https://www.govinfo.gov/link/uscode/21/360n-2) |

## Proposed or pending

The 119th Congress ends on 3 January 2027 (terms end at noon that day under the Twentieth
Amendment), so the bills below are **Proposed** today and lapse
tomorrow unless enacted first. None was found among signed laws.

| Bill | Last recorded step |
|---|---|
| SECURE Data Act (H.R. 8413), comprehensive privacy with state preemption | Introduced and referred, 21 April 2026 |
| Online Privacy Act of 2026 (H.R. 8014) | Referred to committees, 19 March 2026 |
| Children and Teens' Online Privacy Protection Act (S. 836) | Passed Senate 5 March 2026; held at the House desk |
| Kids Online Safety Act (S. 1748) | Placed on the Senate calendar, 3 December 2026 |
| KIDS Act (H.R. 7757) | Passed House 29 June 2026; referred to a Senate committee |

Rulemaking in progress, detailed in the topic files: HIPAA Security Rule overhaul, CIRCIA
reporting rule, FAR rule for controlled unclassified information, Cyber Trust Mark program
details, and the amendments to the connected vehicle rule that the new Act requires.

## Blocked, repealed or lapsed

Details are in the topic files.

- HIPAA reproductive health privacy amendments: mostly vacated, 18 June 2025 (*Purl v. HHS*).
- CFPB medical debt rule under FCRA: vacated, 11 July 2025. CFPB data broker proposal under FCRA:
  withdrawn, 15 May 2025.
- CFPB section 1033 rule: **Blocked**, enforcement enjoined 29 October 2025.
- TCPA one-to-one consent requirement: vacated.
- Government-wide software attestation memos (OMB M-22-18, M-23-16): rescinded, 23 January 2026.
- CMMC Phase 2: suspended, announced 13 July 2026.

## Could not verify

Official sites that refused automated access or challenged it; nothing was worked around:
hhs.gov, ftc.gov, fcc.gov, nist.gov and csrc.nist.gov, gao.gov, war.gov and other defense.gov
pages, some sba.gov and .mil pages, pclob.gov, cisa.gov (page not found), and EUR-Lex (bot
challenge; the EU Publications Office copy was used). One acq.osd.mil document could not be
fetched because its certificate did not verify.

Open points, each marked `VERIFY:` where it arises:

- Penalty amounts: Safeguards Rule route, SEC.
- CISA 2015 coverage of 1 October to 12 November 2025.
- FISA: whether the conditional extension has taken effect, and its public law number.
- Data Privacy Framework: any Commission reply to the EDPB; state of the oversight board.
- CMMC: effect of the suspension on later phases; the DFARS class deviation on Revision 2.
- Latest SP 800-53 patch release.
- Connected Vehicle Security Act public law number; current FCC Covered List; whether any product
  carries the Cyber Trust Mark; TikTok status under the 2024 app law.

## Check next

- **3 January 2027:** the 119th Congress ends; check for late enactments (including a defense
  authorisation act) and reintroduced privacy bills.
- **19 January 2027:** HIPAA Privacy amendments take effect (compliance 19 July 2027).
- **1 March 2027:** DOJ annual report for covered cloud transactions.
- **19 March 2027:** Cybersecurity Information Sharing Act expiry.
- **Around March and December 2027:** connected vehicle rulemaking deadlines (90 days and one
  year after enactment).
- **11 June 2027:** FedRAMP stops taking new Rev5 applications. **17 June 2027:** FISA Title VII
  date, if the extension took effect.
- **July 2027:** agenda target for the HIPAA Security Rule final action.
- **23 December 2027:** FedRAMP statute repeal unless reauthorised.
- Court of Justice judgment in C-703/25 P; CMMC reform recommendations.
- Not covered here and worth a later pass: pipeline and transport security directives, grid
  (NERC CIP) rules, FCC customer proprietary network information breach rules, the Protection of
  Pupil Rights Amendment, sanctions guidance on ransomware payments, and the cybersecurity
  executive orders.
