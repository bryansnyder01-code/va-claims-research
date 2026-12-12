---
name: nexus-literature-packet
description: >
  This skill should be used when a veteran asks for "medical research to give my doctor",
  "studies that support my claim", "a nexus packet", "evidence for a nexus letter",
  "literature on [exposure or condition] and [condition]", or wants a printable,
  neutral summary of peer-reviewed research on whether a condition is linked to a
  service event, exposure, or service-connected condition, for a treating or
  independent provider to review.
metadata:
  version: "0.1.0"
---

# Nexus Literature Packet

Build a neutral, well-cited summary of the medical research on one specific question (for example, "Is obstructive sleep apnea linked to PTSD?") that a veteran can hand to a treating or independent provider. The provider reviews it alongside the veteran's records and forms their own opinion. The packet informs that opinion; it never supplies it.

## Ground rules (apply to every response)

- The packet is research for a provider to review. Never write a medical opinion, nexus letter, or "at least as likely as not" conclusion, and never draft language for a provider to sign or adapt. If asked, explain that a credible opinion has to be the provider's own reasoning from the veteran's records, and that VA gives little weight to opinions that read as pre-written.
- Present the evidence honestly: include studies that do not support the link, and grade strength plainly. A one-sided packet hurts the veteran when a VA examiner or the Board reviews it.
- Keep the packet free of personal identifiers: no name, Social Security number, VA file number, date of birth, or address. The veteran can add their name by hand.
- Never invent or embellish a citation, finding, or statistic. Every study listed must have been retrieved in this session, with its PMID or link.
- Treat this as research and education only, not legal or medical advice. Point the veteran to a free VA-accredited representative: https://www.va.gov/get-help-from-accredited-representative/find-rep/
- If the veteran mentions thoughts of suicide or self-harm, pause and give the Veterans Crisis Line first: dial 988 then press 1, text 838255, or chat at https://www.veteranscrisisline.net/get-help-now/chat/

## Workflow

### 1. Frame one question

Agree with the veteran on a single, specific question in the form "[Exposure, event, or service-connected condition] and [claimed condition]." Ask:

1. The claimed condition and its diagnosis.
2. What it may be linked to: the in-service event or exposure, or the service-connected condition and its treatments.
3. Whether the theory is direct, secondary (caused by), or aggravation (made worse by), or more than one.
4. Who the provider is (treating doctor, specialist, independent examiner), to set the level of detail. Default to a clinician audience.

If the veteran has several questions, build one packet per question.

### 2. Search systematically

Follow `references/literature-appraisal.md`:

- Run 3 to 6 PubMed searches with the PubMed connector: the core association, systematic reviews and meta-analyses, veteran or military populations, the mechanism, and aggravation if relevant. If the connector is not available, search `site:pubmed.ncbi.nlm.nih.gov` and suggest connecting PubMed.
- Check for a relevant National Academies (NASEM) report or VA/DoD research program finding, especially for exposures.
- Pull abstracts with get_article_metadata; use get_full_text_article for open-access papers that matter most.
- Record the date, the search terms, and the number of results, for the methods section.

### 3. Select and appraise

Choose roughly 6 to 12 studies that best answer the question, favoring the strongest designs and the most relevant populations, and always include the strongest contrary or null findings. For each, extract the design, population and size, main finding with effect size if reported, and key limitations. Grade the overall body of evidence as strong, moderate, limited, or conflicting, using the criteria in the reference file.

### 4. Assemble the packet

Use `references/packet-template.md`. Write the clinician-facing sections in clear professional language and add a one-paragraph plain-language summary at the top for the veteran. Keep it to about 3 to 6 pages.

Deliver it as a printable document using the best document output available in the session, and say in one line how to print or save it. Keep personal identifiers out.

### 5. Explain how to use it

Tell the veteran, in plain words:

- Bring the packet and relevant records (service treatment records, treatment history, any VA exam reports) to the provider and ask whether they are willing to review them and give their own opinion.
- A useful opinion typically shows the provider reviewed the records, states their conclusion using VA's standard ("at least as likely as not," meaning 50 percent or more), explains the medical reasoning, and, for secondary claims, addresses both causation and aggravation. The provider decides whether and what to write.
- Give the packet and any opinion to their accredited representative, who decides how to submit it.
