# Privacy, security and data law by jurisdiction

Privacy, cybersecurity, resilience, product-security and data law outside the EU, one folder
per jurisdiction. The EU instruments and the international standards stay in `frameworks/`.

## What belongs here

Personal-data protection, breach notification, cross-border transfers and data localisation,
cybersecurity and critical infrastructure, sector rules (health, finance, children,
biometrics), connected-product security.

Law **about AI** belongs in [`EU-AI-Act`](https://github.com/bioztar/EU-AI-Act), under
`jurisdictions/`. Link to it; do not repeat it.

## Status labels (use exactly these)

| Label | Meaning |
|---|---|
| **In force** | Adopted and the obligations apply today |
| **Adopted, not yet applying** | Final text exists; give the date on which duties start |
| **Proposed** | Bill, draft, consultation. Creates no duty |
| **Blocked, repealed or lapsed** | Enjoined, repealed, superseded, vetoed or expired; say which, and when |

Voluntary frameworks and guidance carry their status plus the word *voluntary*.

## Rules for every entry

- **Official source only.** Each claim links to the legislature, gazette, regulator, court or
  standards body page that was opened for it. News and law-firm pages can help find an
  instrument; they never prove it.
- **The original-language text is authoritative.** Mark translations as official or unofficial.
- **Cite the section or article** for every duty, date, threshold and penalty.
- **Summaries, not copies.** Laws outside the EU are summarised in our own words with links.
- **Unopened pages are named.** A source that refuses access goes under "Could not verify"
  and the claim is marked `VERIFY:`. Inferences are marked `ASSUMED:`. Dates and amounts are
  never invented.
- **Each file starts with** `<!-- last checked: YYYY-MM-DD -->`.

## Folder layout

```
jurisdictions/<slug>/
  index.md       overview table, then one section per instrument (from _TEMPLATE.md)
  sources.md     every official page opened: URL, what it proves, date opened, language
  <topic>.md     only when index.md would pass about 400 lines
```
