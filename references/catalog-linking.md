# Connect a research question to an open Anthropic conjecture

This file grades the overlap between the user's question and catalog entries. The grade decides how much of an entry's evidence bears on the user's question. It does not decide whether an idea can be borrowed: that is always allowed for clearly benign entries, under the labels in [idea borrowing](idea-borrowing.md).

## Retrieve candidates

1. Write a six-field research fingerprint: biological process or specific hypothesis; organism; tissue/cell type; measurement/assay; contrast/time; target claim. Use only public, non-sensitive search terms (no private sample IDs, sequences, unpublished claims, or restricted inputs).
2. Check the current [official Genome Gazing index](https://conjectures.claude.com/genome-gazing) using built-in web tools. Split into a small number of focused searches: one exact entity query and one mechanism/assay/alias query scoped to the official domain. Look at the index rather than treating search engine silence as exhaustive. Consider only clearly benign entries in this workflow; do not collect or operationalize pathogen or engineering leads. From the safe matches, open the original entry pages, not just search snippets.
3. For each candidate, capture its exact link, claim, observed evidence with a figure or table if present, reported status, and date checked. Check directly cited independent evidence when the decision hinges on it. Look for follow-up referencing the exact claim. Use distinct statuses: not independently confirmed in sources checked; reported as being tested; experiment reported (name the narrow part the evidence supports); contradicted; or status unknown. Absence of an Outcome banner is not proof nobody is pursuing it. If live access fails, label cached examples and status as not rechecked; don't infer current status from the old paper.

## Decide whether the match is worth pursuing

| Grade | Use only if |
|---|---|
| Direct | Same substantive hypothesis and compatible organism, tissue, readout and contrast; the user's data can test at least one specific prediction. Say whether it tests the same claim or only one part. |
| Transferable | The actual mechanism or evidence check transfers, but the original claim and the user's question differ by organism, tissue, contrast or endpoint. Name what changes and what cannot be inferred. This is not validation of Anthropic's claim. |
| Idea borrowed | The entry's claim and evidence do not bear on the user's question, but its idea pattern (the expectation that broke, or the check that decided it) can be re-posed on the user's data. Report it under "Borrowed ideas (speculative)", never as a match. |
| No direct match | Only nouns overlap, the modality cannot answer it, or nothing suitable was found in the stated search. Say so, then run the idea pass in [idea borrowing](idea-borrowing.md) and keep working on the user's original question. |
| Not checked | Catalog access or resolution was insufficient for a meaningful search. Never call this a negative result. |

Show at most three useful matches. For each, give: **official conjecture • match grade • status/date • the concrete overlap and key mismatch • one feasible next check and a stop condition**. Thematic similarity is not a match and not evidence: do not grade it as direct or transferable, and do not recommend an entry's result because the nouns overlap. A borrowed idea is a different thing and is welcome when it is labeled, re-posed on the user's data, and tied to a first check. Do not start analysis, contact a lab, apply for funding, send data, or set a recurring check on the basis of a match. Continue the original work within its own permissions.

## Decision examples

- **Direct:** "Do public datasets labeled MC38 all represent the same mouse tumor, or are different lineages being grouped?" → [MC38 conjecture](https://conjectures.claude.com/genome-gazing/290). It reports several genetic groups and comparison of germline variants between two groups; this is direct for a sample-identity audit, not proof of the original tumor for every stock. Audit provenance and review comparable data before pooling.
- **Transferable:** "Could two public mouse brain-omics reports map to the same animals?" The MC38 case transfers as a provenance principle only. The useful step is a sample/assay/mouse/cohort crosswalk, not applying tumor-genotype evidence to determine vascular function.
- **No direct match:** "Does spaceflight change the cerebral endothelial state in OSD-352?" A December 18, 2026 screen of the 270 index titles plus targeted searches did not turn up a direct match. Do not recommend MC38's result just because both involve mice and genomic data. Audit per-mouse vascular coverage as in [coverage.md](coverage.md). Do not treat the dated screen as perpetual or as a comprehensive search of all case-page content.
- **Idea borrowed:** the same OSD-352 question, after the no-direct-match grade. Two patterns re-pose cleanly: "a label hides structure" (from MC38) becomes "does the cluster labeled neurovasculature split into vascular and nonvascular groups in each mouse?", and "the expected family is not the dominant one" (from the shark olfactory entry) becomes "does the flight contrast hold when the vascular program is defined by a second, defensible marker set?" Neither says anything about what OSD-352 will show, and neither is support from the catalog. See the idea pass in [coverage.md](coverage.md).
