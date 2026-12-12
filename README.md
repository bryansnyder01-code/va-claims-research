# VA Claims Research

A Claude plugin that helps veterans research possible VA disability claims in plain language, using official VA and federal sources and peer-reviewed medical literature. It explains and organizes; it does not decide claims, file anything, or replace an accredited representative.

Built by Bryan A. Snyder. This is an independent project. It is not affiliated with, endorsed by, or an official product of the U.S. Department of Veterans Affairs.

## What it does

| Skill | Ask something like | You get |
| --- | --- | --- |
| Claim research brief | "Can I claim sleep apnea? I was in Iraq in 2007." | The ways the condition could connect to service, how VA rates it, evidence to gather, what the research says, how the Board has decided similar cases, and questions for your representative |
| Presumptive check | "Does the PACT Act cover me? I was in Kuwait and Qatar 2003 to 2004." | Your service dates and locations compared against VA's presumptive lists, with your conditions matched to them |
| Secondary condition finder | "I'm service connected for my knee and take ibuprofen daily. What could be secondary?" | Your conditions that research links to a service-connected condition or its treatment, graded by strength of evidence |
| Nexus literature packet | "Make a research packet on PTSD and hypertension for my doctor." | A neutral, printable summary of the medical studies for your doctor to review (not a doctor's opinion) |

## What it needs

- **PubMed connector** (free, in Claude's connector directory). Used for medical literature. Without it, the plugin falls back to web search of PubMed.
- **Web search** turned on. Used to read current regulations (eCFR), laws, VA.gov, the Federal Register, and Board of Veterans' Appeals decisions.

No server, hosting, accounts, or API keys are needed.

## How it stays accurate

- Rules, deadlines, and presumptive lists are fetched live from official sources every time, with the "up to date as of" date shown. The plugin never relies on claims blogs for rules.
- Every study and decision is cited with a link. Nothing is cited that was not retrieved.
- A December 2026 snapshot of presumptive categories is included only as a checklist of what to look up.

## Built-in safeguards

- Research and education only, never legal or medical advice; every result points to a free VA-accredited representative: https://www.va.gov/get-help-from-accredited-representative/find-rep/
- Never says a veteran "qualifies" or will win.
- Never writes a nexus letter or medical opinion for a provider to sign.
- Never coaches exaggeration of symptoms or service history.
- Does not ask for Social Security numbers, VA file numbers, dates of birth, or addresses.
- If a veteran mentions suicide or self-harm, it gives the Veterans Crisis Line first: dial 988 then press 1, text 838255, or chat at veteranscrisisline.net.
- Reminds veterans that VSO help is free and to check the accreditation of anyone charging for claim help.

## Known issue it flags

As of December 2026, 38 CFR 3.317 (Gulf War undiagnosed illness) still says a qualifying disability must appear by December 31, 2026, while the statute it implements (38 U.S.C. 1117, as amended by the PACT Act) says "manifest to any degree at any time." The plugin reports both and sends veterans to an accredited representative.

## Updating

Presumptive lists change by law and rule. When VA adds conditions or locations, update `skills/presumptive-check/references/presumptives.md` and bump the version in `.claude-plugin/plugin.json`. The skills still check live sources, so an out-of-date snapshot is caught at use time.

## License

MIT
