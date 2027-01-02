<!-- last checked: 2027-01-02 -->
# Illinois

## In short

The Biometric Information Privacy Act (BIPA) carries the most litigation risk for software
teams among the biometric rules in this folder: written notice and a signed release before collection, a public retention policy, no
profit from the data, and a private right of action with fixed damages. A 2024 amendment limits
repeat collections to one recovery, and a federal appeals court has applied it to pending cases.
The legislature's website did not answer, so the statute wording below is taken from court
opinions that quote it.

| Instrument | Type | Status | Key date | Who it binds | Official text |
|---|---|---|---|---|---|
| BIPA, 740 ILCS 14 | Statute | **In force** | Amended 2 Aug 2024 | Private entities | [ILCS 14](https://www.ilga.gov/legislation/ILCS/ilcs3.asp?ActID=3004&ChapterID=57) (`VERIFY:` not opened) |

## Biometric Information Privacy Act (740 ILCS 14)

- **Status:** In force.
- **Scope:** "biometric identifier" is a retina or iris scan, fingerprint, voiceprint, or scan
  of hand or face geometry; "biometric information" is information based on an identifier and
  used to identify a person (§10, quoted in
  [Rosenbach](https://www.illinoiscourts.gov/Resources/f71510f1-fb2a-43d8-ba14-292c8009dfd9/123186.pdf),
  2019 IL 123186, ¶ 19). A contractor, subcontractor or agent of a state agency or local
  government working for it is outside the act (§25(e)).
- **Duties:**
  - Public written retention schedule and destruction guidelines; destroy when the purpose is
    met or within 3 years of the person's last interaction, whichever is first; follow the
    policy unless a warrant or subpoena says otherwise (§15(a),
    [quoted](https://www.govinfo.gov/content/pkg/USCOURTS-ilnd-1_20-cv-04241/pdf/USCOURTS-ilnd-1_20-cv-04241-2.pdf)).
  - Before collecting: inform in writing of the collection, its purpose and length, and
    receive a written release (§15(b), quoted in Rosenbach ¶ 20).
  - No sale, lease, trade or other profit from the data (§15(c),
    [quoted](https://www.govinfo.gov/content/pkg/USCOURTS-cand-5_20-cv-04696/pdf/USCOURTS-cand-5_20-cv-04696-4.pdf)).
  - No disclosure or redisclosure without consent or another listed ground (§15(d)); store,
    transmit and protect with the industry's reasonable standard of care, at least as
    protectively as other confidential information (§15(e), both
    [quoted](https://www.govinfo.gov/content/pkg/USCOURTS-ilnd-1_19-cv-01306/pdf/USCOURTS-ilnd-1_19-cv-01306-0.pdf)).
- **Penalties and private action:** any aggrieved person may sue. Per violation: the greater
  of actual damages or **$1,000** (negligent) or **$5,000** (intentional or reckless), plus
  fees and costs and an injunction (§20, quoted in Rosenbach ¶ 21). No harm beyond the
  violation itself is needed (Rosenbach).
- **How violations are counted:** the Illinois Supreme Court held that a claim accrues with
  every scan or transmission (*Cothron v. White Castle*, 2023, as
  [described by the Seventh Circuit](https://www.govinfo.gov/content/pkg/USCOURTS-ca7-25-02185/pdf/USCOURTS-ca7-25-02185-0.pdf)).
  Public Act 103-0769, effective 2 August 2024, makes repeated collection or disclosure of the
  same data by the same method (and, for disclosure, to the same recipient) one violation with
  at most one recovery (§20(b)-(c), same opinion).
- **Retroactivity:** on 1 April 2026 the Seventh Circuit held that the amendment applies to
  pending cases (No. 25-2185). That is a federal court's reading of state law; no Illinois
  Supreme Court ruling on it was found.
- **For a software product:** written notice and release before any face, voice, finger or
  hand template is made, including on-device unlock features you control; published retention
  page; timer for the 3-year and purpose-met limits; no resale or data sharing for value;
  encryption at least as strong as for other secrets; keep the signed release as evidence.

## Blocked, repealed or lapsed

- Nothing found.

## Could not verify

- `VERIFY:` the compiled statute and
  [Public Act 103-0769](https://www.ilga.gov/Legislation/publicacts/view/103-0769), including
  its electronic-signature definition: ilga.gov did not answer.
- `VERIFY:` the limitations period (*Tims v. Black Horse Carriers*, 2023): opinion not opened.
- `VERIFY:` the remaining exemptions in §§10 and 25.
- `VERIFY:` Illinois breach notification (815 ILCS 530): not opened.

## Check next

- Any Illinois Supreme Court decision on retroactivity.
