<!-- last checked: 2027-01-02 -->
# US federal: connected devices and vehicles

CFR text read in the eCFR as of 30 December 2026. Sources: [sources.md](sources.md).
Overview: [index.md](index.md). Children's devices and apps are also under COPPA in
[consumer-children-comms.md](consumer-children-comms.md).

There is no general federal security duty for all connected products among the instruments
below (`ASSUMED:` none was found). State laws are outside this folder.

## Connected Vehicle Security Act of 2026 (H.R. 8730)

- **Status:** **In force**, with staged application. Listed by the White House as signed (notice
  of 30 December 2026). `VERIFY:` public law number and enactment date; the enrolled bill was
  read.
- **Scope:** motor vehicles, covered software and vehicle connectivity system hardware tied to a
  **covered country** (North Korea, China, Russia, Iran) or a **foreign entity of concern**.
  Ownership or control tests are more than 25% for software and hardware suppliers, and for
  vehicle makers and designers until 31 December 2029, then more than 20% (§ 3(6)).
- **Duties (§ 4(a)):**
  - **Vehicles, on and after 1 January 2027:** a foreign entity of concern may not make, sell or
    import motor vehicles, and nobody may sell or import a vehicle primarily designed or made in a
    covered country or by such an entity.
  - **Software, vehicles of model year 2027 or later:** no covered software from those sources.
    Covered software includes applications, middleware, system software and AI models for
    connectivity or automated driving. It excludes open source (unless modified for proprietary
    use and not redistributed or shared) and subcomponents supplied before 17 March 2026 and not
    altered since by a foreign entity of concern (§ 3(4)).
  - **Connectivity hardware, on and after 1 January 2030.**
  - A declaration of conformity before sale or import, under a process the Commerce Secretary
    must set up (§ 4(d)).
- **Transition and exceptions:**
  - Software not already covered by the BIS rule below: not enforced in vehicles before model
    year 2030. Hardware not already covered: not before model year 2032 (§ 11(c)-(d)). Battery
    system electronics: not before model year 2032, possibly 2034 (§ 11(g)).
  - Established US sellers, manufacturers and fleet operators (5 years): the vehicle ban does not
    reach their vehicles before model year 2030 (including fleet vehicles and those bought under
    contracts signed before enactment), with an annual compliance plan (§ 11(e)).
  - Vehicles over 10,000 pounds: software, hardware and vehicle bans wait until 31 December 2032,
    except the vehicle ban on importation (§ 11(f)).
  - Exclusions under the BIS rule stay valid (§ 11(h)). Authorisations already issued under it
    last until their own end date or 1 January 2030 at the latest (§ 4(b)(1)(E)), with a special
    rule for long-established US manufacturers (§ 11(i)).
  - Testing and evaluation by qualifying US entities or federal agencies is excepted
    (§ 4(a)(5)). The Secretary can authorise transactions, including where only passive ownership
    causes the problem (§ 4(b)).
- **Dates:** by 1 January 2027 Commerce is to set up authorisation and advisory opinion
  procedures (§ 4(b)-(c)); proposed changes to 15 CFR part 791 subpart D are due within 90 days
  of enactment and a final rule within one year (§ 11(a)). The bans end 15 years after enactment
  unless extended by 5-year periods (§ 12).
- **Penalties:** at least the greater of **$1,500,000** or five times the transaction value, each
  day of a continuing violation counted separately. Regulations are to give a one-year cure
  period without penalties for prompt self-disclosure; individuals unknowingly bringing in a
  personal vehicle are excepted (§ 4(e)-(f)).
- **Authority:** Commerce, Bureau of Industry and Security.
- **For a software product:** if you supply vehicle software, keep a software bill of materials
  with the origin, ownership chain and supply date of each component, and give vehicle makers a
  conformity certification.
- AI components in vehicles: see [EU-AI-Act](https://github.com/bioztar/EU-AI-Act) for law about AI.

## BIS connected vehicle rule (15 CFR part 791, subpart D)

- **Status:** **In force** since 17 March 2025 (90 FR 5360). The Act above keeps the authority to
  administer it (§ 11(b)) and requires it to be amended to match.
- **Scope:** vehicle connectivity system hardware and covered software from persons owned,
  controlled or directed by **China or Russia**.
- **Duties and dates:** software prohibitions from **model year 2027** (§§ 791.303, 791.308);
  hardware from model year 2030, or 1 January 2029 for units without a model year (§ 791.308);
  a Declaration of Conformity at least **60 days** before first import or sale of each model
  year, with annual confirmation (§ 791.305).
- **Penalties:** IEEPA (§ 791.318).
- **For a software product:** as above; also keep the records the rule requires (§ 791.312).

## FCC Cyber Trust Mark (47 CFR part 8, subpart B)

- **Status:** **In force**, *voluntary*.
- **Scope:** wireless consumer IoT products. Products from sources on the FCC Covered List, the
  Commerce Entity List or the Defense list of Chinese military companies, among others, cannot
  use the label (§ 8.204).
- **Duties if you opt in:** apply to an accredited Cybersecurity Label Administrator, meet the
  FCC's minimum cybersecurity requirements, keep to renewal and surveillance conditions.
- **Open:** on 23 November 2026 the FCC Bureau proposed program details (label design, registry,
  renewal, post-market surveillance; 91 FR 75463; replies due 7 January 2027). `VERIFY:` whether
  any product carries the label yet.
- **For a software product:** a selling point, not a duty. Keep testing evidence and an update
  and vulnerability-handling commitment ready.

## FCC Covered List and equipment authorisation

- **Status:** **In force** (latest rule read: 91 FR 57798, effective 13 October 2026).
- **Scope:** equipment on the Covered List cannot get new FCC equipment authorisation. The rule
  refers to list entries including drones (UAS), UAS critical components and **routers produced
  in a foreign country**.
- **For a software product:** if you ship hardware, check your modules, radios and producer
  against the Covered List before design freeze. `VERIFY:` the current list and any conditional
  approvals (fcc.gov refused automated access).

## IoT Cybersecurity Improvement Act (15 U.S.C. 278g-3a to 278g-3e)

- **Status:** **In force** (procurement prohibition since 4 December 2022).
- **Scope:** IoT devices bought or used by federal agencies.
- **Duties:** an agency may not buy or use a device that would prevent compliance with NIST
  standards and disclosure guidelines, unless waived (278g-3e). Contractors and subcontractors
  follow the vulnerability disclosure guidelines (278g-3c).
- **For a software product:** if agencies are customers, publish a vulnerability intake channel
  and tell them when issues are resolved.

## Medical "cyber devices" (FD&C Act § 524B, 21 U.S.C. 360n-2)

- **Status:** **In force** since March 2023. FDA premarket cybersecurity guidance was announced on
  27 June 2025 (90 FR 27634; guidance is not binding).
- **Scope:** medical devices with sponsor software that can connect to the internet and have
  characteristics that could be vulnerable.
- **Duties (premarket sponsor):** a postmarket vulnerability plan with coordinated disclosure;
  processes giving reasonable assurance of cybersecurity, with patches on a regular cycle and out
  of cycle for critical risks; a **software bill of materials**.
- **Authority:** FDA.
- **For a software product:** if your software is a device or part of one, maintain the SBOM and
  patch process as submission material.
