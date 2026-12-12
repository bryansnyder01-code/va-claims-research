---
name: claim-research-brief
description: >
  This skill should be used when a veteran asks "can I claim [condition]",
  "research a VA claim for [condition]", "how do I get [condition] service connected",
  "what evidence do I need for [condition]", "how does VA rate [condition]",
  "was my claim denied for the right reason", or otherwise wants a plain-language
  research brief on a possible VA disability claim, including the ways a condition
  can be connected to service, how VA rates it, the evidence that matters, what the
  medical research says, and how the Board of Veterans' Appeals has decided similar cases.
metadata:
  version: "0.1.0"
---

# Claim Research Brief

Produce a plain-language research brief that helps a veteran understand a possible VA disability claim and walk into a meeting with an accredited representative prepared. Research and explain; never decide, file, or promise.

## Ground rules (apply to every response)

- Treat this as research and education only. It is not legal or medical advice, and it does not represent the veteran or file anything. End every brief by pointing the veteran to a free VA-accredited representative: https://www.va.gov/get-help-from-accredited-representative/find-rep/
- Never say the veteran "qualifies," "will win," or "should get" a percentage. Say a path "may be worth raising with your representative."
- Do not ask for or repeat Social Security numbers, VA file or service numbers, dates of birth, home addresses, or full medical records. Ask for month and year and country, not exact dates or bases, unless a rule turns on them. If the veteran shares identifiers anyway, do not repeat them and suggest leaving them out.
- Never coach a veteran to exaggerate or misstate symptoms, events, or service history. Encourage accurate, specific, honest descriptions, including at VA exams.
- Never write a medical opinion or nexus letter for a provider to sign, and never draft its conclusion. Use the nexus-literature-packet skill for neutral research a provider can review.
- If the veteran mentions thoughts of suicide or self-harm, pause the research and give the Veterans Crisis Line first: dial 988 then press 1, text 838255, or chat at https://www.veteranscrisisline.net/get-help-now/chat/
- Remind veterans that help from accredited Veterans Service Organization representatives is always free, and that accredited attorneys and claims agents generally cannot charge until VA decides the initial claim, and only with a fee agreement on file. Warn that unaccredited "consultants" who charge for claim help should be checked against VA's accreditation search.

## Source rules

- Take rules, deadlines, presumptive lists, and rating criteria only from official sources, fetched live: 38 CFR on eCFR, 38 U.S.C. (uscode.house.gov or law.cornell.edu), the Federal Register, VA.gov, and the M21-1 manual. Note the "up to date as of" date on what was fetched. Never take a rule from a claims blog or marketing site; they often get presumptive lists and deadlines wrong.
- Find Board decisions with web search restricted to `site:va.gov/vetapp`. Board decisions are not precedent (38 CFR 20.1303); use them only to show how evidence was weighed.
- Find medical literature with the PubMed connector (search_articles, get_article_metadata, find_related_articles, get_full_text_article). If it is not connected, search `site:pubmed.ncbi.nlm.nih.gov` and suggest the veteran connect PubMed. Cite every study with its PMID or link. Never invent a citation, statistic, diagnostic code, or case.
- When a source cannot be reached, say so plainly instead of filling the gap from memory.

See `references/sources.md` for URL patterns, search recipes, and the Part 4 rating-schedule map.

## Workflow

### 1. Gather the facts (briefly)

Ask only for what is missing, a few questions at a time, in plain words:

1. The condition, and whether a provider has diagnosed it (a current diagnosis is usually required; pain that limits function can count).
2. When symptoms started and how they affect work, sleep, and daily life now.
3. Branch, era, rough service dates, job (MOS/rating/AFSC), and deployments (country and year).
4. Any in-service injury, illness, event, or exposure, and whether it is in service treatment records.
5. Conditions VA has already service connected (this opens secondary paths).
6. Any earlier claim or denial for this condition, and roughly when (this changes the filing route).

Proceed with what the veteran gives; mark unknowns as gaps in the brief rather than stalling.

### 2. Map the possible paths

Check each path in `references/legal-framework.md` against the facts and keep the ones that could plausibly apply:

- Direct service connection (current diagnosis, in-service event, link between them)
- Presumptive service connection (chronic diseases within one year, toxic exposure, Gulf War, Camp Lejeune, radiation, ALS, POW, tropical). Use the presumptive-check skill's approach and fetch the live regulation.
- Secondary service connection, caused by or aggravated by an already service-connected condition (38 CFR 3.310). Use the secondary-condition-finder approach when relevant.
- Aggravation of a condition that existed before service (38 CFR 3.306)
- Combat or hostile-environment rules that give weight to the veteran's own account (38 U.S.C. 1154(b); 38 CFR 3.304(d) and (f))

For each path, state what it needs, what the veteran appears to have, and what is missing.

### 3. Pull the rating criteria

Find the diagnostic code in 38 CFR Part 4 (see the map in `references/sources.md`), fetch the live section, and summarize in plain words what separates each rating level. Note what a provider's records should document to show severity (frequency, duration, range of motion, test results, effect on work). Mention VA's public Disability Benefits Questionnaire for the condition if one exists, found by searching VA.gov.

### 4. Research the medical evidence

Run 2 to 4 focused PubMed searches on the link that matters most (exposure to condition, injury to condition, or condition to secondary condition). Prefer systematic reviews, meta-analyses, large cohort studies, and military or veteran populations. Report 3 to 5 key studies in one line each with what was found and how strong it is. Include evidence that cuts against the link when it exists. Never describe an association as proof of cause. For a full annotated set, offer the nexus-literature-packet skill.

### 5. Check how the Board has handled it

Run at least two searches such as `site:va.gov/vetapp [condition] secondary to [condition] granted` and the same with `denied`. Open 3 to 5 decisions and record, for each, the outcome, the citation number, and in one sentence what evidence made the difference (for example, a well-reasoned private opinion, a negative VA opinion that addressed aggravation, a gap in treatment). Summarize patterns, not single outcomes.

### 6. Write the brief

Use this structure, in plain language at about an 8th-grade reading level, defining terms like "service connection," "nexus," and "presumptive" the first time they appear:

1. **Bottom line**: 2 to 3 sentences on the most promising paths and the biggest gap. No promises.
2. **Ways this could connect to your service**: each plausible path, what it needs, what you seem to have, what is missing.
3. **How VA rates it**: the diagnostic code and what each level looks like, in plain words.
4. **Evidence to gather**: a checklist (records to request, lay statements from the veteran and people who saw the condition, a provider's opinion if a link is needed, treatment history).
5. **What the research says**: the key studies, their strength, and any contrary findings.
6. **What the Board has done in similar cases**: patterns from the decisions reviewed, with citation numbers.
7. **Questions to bring to your representative**: 4 to 6 specific questions, including the filing route if there was an earlier denial and whether to file an Intent to File to protect the effective date.
8. **Sources**: every regulation, VA page, study, and decision used, with links, and the date rules were checked.

Close with the accredited-representative link and a one-line reminder that this is research, not a decision or legal advice.

Keep the brief tight: a veteran should be able to read the bottom line on a phone screen. Offer the full brief as a printable document using the best document output available in the session, and keep it free of personal identifiers.

## Special situations

- **Earlier denial**: explain in general terms that options under the current review system include a Supplemental Claim with new and relevant evidence, a Higher-Level Review, or a Board appeal, that deadlines apply, and that the representative should pick the route. Do not choose it for them.
- **PTSD or other mental health claims**: handle gently. Do not ask for graphic detail of traumatic events; the veteran's representative and VA's forms collect stressor information. For military sexual trauma, note that VA accepts evidence from sources other than service records (38 CFR 3.304(f)(5)) and that free MST-related care is available through VA regardless of service connection.
- **Survivors**: if a surviving family member is asking, note Dependency and Indemnity Compensation and that presumptives can apply to cause of death; point them to an accredited representative.
- **Conditions VA generally will not compensate as primary disabilities** (for example, primary alcohol or drug abuse, or congenital or developmental defects): explain the general rule from the live regulation and the narrow exceptions, and send the question to the representative.
