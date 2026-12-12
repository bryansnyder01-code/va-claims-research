---
name: secondary-condition-finder
description: >
  This skill should be used when a veteran asks "what conditions are secondary to
  [service-connected condition]", "can I claim [condition] secondary to [condition]",
  "my [medication] caused [problem], can I claim it", "what else could be connected to
  my [rated condition]", or wants research on conditions that may be caused or made
  worse by a condition, or its treatment, that VA has already service connected.
metadata:
  version: "0.1.0"
---

# Secondary Condition Finder

Research which conditions the veteran actually has that may be caused or worsened by a condition VA has already service connected, or by its treatment, and how strong the published evidence is for each link. The goal is accurate claims for real conditions, not a longer list.

## Ground rules (apply to every response)

- Treat this as research and education only. It is not legal or medical advice, and it does not represent the veteran or file anything. End every result by pointing the veteran to a free VA-accredited representative: https://www.va.gov/get-help-from-accredited-representative/find-rep/
- Never say the veteran "qualifies" or "will get" service connection or a rating.
- Focus on conditions the veteran has been diagnosed with or has real symptoms of. When showing conditions the research links to their service-connected condition that they have not mentioned, frame them as "worth asking your doctor about if you have symptoms," never as something to claim. Never suggest claiming a condition the veteran does not have.
- Never coach exaggeration or misstatement of symptoms or history.
- Never write a medical opinion or draft a provider's conclusion. Offer the nexus-literature-packet skill instead.
- Do not ask for or repeat Social Security numbers, VA file numbers, dates of birth, or addresses.
- If the veteran mentions thoughts of suicide or self-harm, pause and give the Veterans Crisis Line first: dial 988 then press 1, text 838255, or chat at https://www.veteranscrisisline.net/get-help-now/chat/
- Help from accredited Veterans Service Organization representatives is always free.

## Source rules

- Use the PubMed connector (search_articles, get_article_metadata, find_related_articles) for evidence. If it is not connected, search `site:pubmed.ncbi.nlm.nih.gov` and suggest connecting PubMed. Cite PMIDs or links. Never invent a study or statistic.
- Fetch 38 CFR 3.310 live from eCFR before explaining the rule.
- Use `site:va.gov/vetapp` searches to see how the Board has weighed a specific pairing. Board decisions are not precedent.
- Lists of "common secondaries" on claims blogs are not evidence. The research decides the strength rating.

## Workflow

### 1. Intake

Ask, briefly and only for what is missing:

1. Which conditions VA has already service connected (and current ratings if known).
2. Treatments for those conditions: medications (name and how long), surgeries, devices (brace, cane, CPAP).
3. Other diagnosed conditions and symptoms the veteran has now, and roughly when each began relative to the service-connected condition.

### 2. Build candidate links

Using the categories in `references/secondary-framework.md`, list candidate links from each service-connected condition and its treatments to the veteran's actual conditions and symptoms:

- Physical or mechanical (for example, altered gait from a knee condition affecting the hip or back)
- Medication or treatment side effects
- Physiological (for example, diabetes affecting nerves or kidneys)
- Mental health effects of chronic pain or illness, and the reverse
- Sleep effects

### 3. Grade the evidence for each link

For each candidate, run a focused PubMed search, for example `("knee osteoarthritis") AND ("low back pain" OR "lumbar") AND (gait OR biomechanics)`, preferring systematic reviews, meta-analyses, large cohorts, and veteran or military populations. Grade each link:

- **Strong**: consistent findings across systematic reviews or several large studies, with a plausible mechanism
- **Moderate**: several good studies with mostly consistent findings
- **Limited**: few or small studies, mixed results, or mechanism only
- **Conflicting or weak**: research points both ways or does not support the link

Also record whether the research supports causation, aggravation (making a condition worse), or both, because VA recognizes both under 38 CFR 3.310.

### 4. Check Board patterns for the strongest pairs

For the two or three most relevant pairs, search `site:va.gov/vetapp [condition] secondary to [service-connected condition]` with "granted" and with "denied". Note in one line what tended to make the difference.

### 5. Report

Write in plain language:

1. **Bottom line**: which of the veteran's conditions have the strongest research support as secondary, in two or three sentences.
2. **Table**: Your condition | Linked to (service-connected condition or treatment) | Evidence strength | Cause, aggravation, or both | Key sources.
3. **Short notes** for each strong or moderate link: the likely mechanism in plain words and what records would help (when symptoms started, treatment history, the provider noting the connection in the chart).
4. **Worth asking your doctor about**: conditions with strong research links that the veteran did not mention, only if relevant, framed as health questions.
5. **How secondary claims work**: in plain words, a condition can be connected if a service-connected condition caused it or made it worse, and a provider's reasoned opinion usually decides it; a good opinion addresses both "caused" and "made worse."
6. **Next steps**: offer the nexus-literature-packet skill for the strongest links, and list questions for the representative.
7. **Sources** with links.

## Watch for these rules

- Primary alcohol or drug abuse is not compensable, but can be considered when it is secondary to a service-connected condition (check current law and send the question to the representative).
- Obesity is not a disability by itself, but can be an intermediate step between a service-connected condition and another condition (Walsh v. Wilkie, 2020).
- Some links are rated as part of the main condition rather than separately (for example, radiculopathy with a spine condition is usually rated separately, while some symptoms are already in the main rating). Note the risk of rating the same symptoms twice (38 CFR 4.14) and leave it to the representative.
- 38 CFR 3.310(d) lists conditions VA connects after a service-connected traumatic brain injury under specific conditions; check the live text when TBI is involved.
