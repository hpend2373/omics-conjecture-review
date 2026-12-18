---
name: omics-conjecture-review
description: Draw research ideas for benign public omics work from Anthropic's Claude Conjectures catalog and the technical paper behind it. On a research question, study plan, dataset triage, or unexpected finding, borrow the idea pattern behind relevant entries (which expectation broke, in which data, and which check decided it), re-pose it on the user's organism, tissue and dataset, then generate, narrow and audit falsifiable hypotheses. Also grades direct overlaps with catalog entries and reviews the evidence for a claim.
---

# Omics Conjecture Review

Use the Claude Conjectures catalog and the paper behind it as a source of ideas, not only as a list to look a question up in. Each entry records an expectation that public data broke and the checks that kept or narrowed the claim. Borrow that pattern, re-pose it on the user's data, and make the resulting hypothesis earn its place without confusing an annotation, an association, or a predicted mechanism with a discovery. A borrowed idea is a prompt for a question: it is never evidence for the user's claim and never confirmation of the entry.

Use public, non-sensitive expression matrices, annotated features, sample metadata, figures, and papers. Do not use this workflow for pathogen or viral capability discovery, raw-sequence mining, genome editing design, molecular optimization, or experimental engineering, and do not borrow idea patterns from entries on those subjects. If a mixed request includes those, continue with the non-sensitive evidence review only.

## Research-time idea pass (default)

On a new in-scope research question, study plan, dataset triage, or unexpected finding, open the [Claude Conjectures catalog](https://conjectures.claude.com/genome-gazing) without waiting for the user to name it, and do two things:

1. **Grade the overlap** with [catalog linking](references/catalog-linking.md): direct, transferable, idea borrowed, no direct match, or not checked.
2. **Borrow ideas whatever the grade** with [idea borrowing](references/idea-borrowing.md): read the closest clearly benign entries as idea cards, re-pose up to three on the user's data, and label each as a borrowed idea. "No direct match" ends the match, not the idea pass.

Keep it proportionate: a short section of the research result, unless the user asked for ideas, in which case the idea pass is the work. Skip when the task is only formatting, routine execution of a settled protocol, or restating a question already checked in the same session. A catalog that cannot be read must not block the requested research: report "not checked" and use the lenses in idea borrowing, which need no live access.

## Choose the mode

- **Borrow ideas:** The main use. Follow [idea borrowing](references/idea-borrowing.md): idea card, re-posed question, whether the user's modality can observe it, first check and stop condition. Say what was borrowed (a question pattern, a check, or both) and from which entry.
- **Generate candidates:** Start from an auditable processed table and sample sheet; don't promise analyses if either is missing. Inspect the expected pattern first, then run the wide-then-narrow funnel in idea borrowing: generate with the lenses, refute, merge duplicates, grade evidence and impact separately, narrow each claim, carry at most three. Report how many were generated and dropped; do not apply confirmatory language to a post hoc screen.
- **Connect a question or dataset:** Grade the overlap first, then continue the requested work. If the best link is only an analogy, label it as such; never force a match.
- **Review a claim:** Read the full non-sensitive entry, including captions, limitations, citations, and outcome. Separate what the entry reports from what the cited dataset or paper actually verifies. Start with the [casebook](references/casebook.md) if the claim resembles one of those cases.

## Make the claim earn its place

Every hypothesis, borrowed or observation-led, goes through the same steps.

1. **Measure.** Give the exact observation and its denominator, unit, accession or paper, panel/table, and processing status. Record donor/animal/cohort counts apart from cells, reads, or observations. Flag missing status distinctly from zero. Do not infer cell identity from a cluster name alone.
2. **Challenge.** State the strongest mundane alternative and one check that could overturn the claim. Pick the relevant checks: sample identity and repeat cohorts; batch/age/time confounding; mixed cells or ambient RNA; annotation, mapping and denominator artifacts. For ratios and effects, state the reference class or baseline and test a defensible alternative. Use the blind-restatement, no-data and look-alike controls in idea borrowing where they fit. A second agent's reread is not replication.
3. **Check independence and novelty.** Match dataset accession, cohort, assay, visit, and sample IDs before calling sources independent. Check the nearest original papers and aliases. Classify the result as known, incremental, possibly new, or unverified; record search terms and corpus when claiming a search gap. Do not substitute a bibliography or another summary for the evidence.
4. **Separate confidence from importance.** Classify the bridge from measurement to interpretation as descriptive, supported by an orthogonal assay or an independent dataset, or experimentally tested. Name exactly which part is supported, and narrow the claim to the broadest statement that evidence carries. Rank leads within a scope primarily by evidence and a feasible falsifier, not by how surprising the title sounds. An unavailable count matrix, uncertain denominator, or insufficient biological replication is a reason to hold rather than impute.
5. **Deliver a claim card.** Include: one-sentence hypothesis, idea source (catalog entry and what was borrowed, or "observation-led"), observation plus source, inference and competing explanation, independent check and novelty, predicted result that would falsify the hypothesis, disposition (advance to exploratory analysis / hold / drop), and next feasible step with a stop condition. List what was not run. Prefer markdown; for batches use one row per hypothesis with source locators and a separate record for each evidence item.

For a brain-vascular or BBB sanity check, read [the coverage example](references/coverage.md). Report per-animal coverage before testing a vascular expression program; distinguish molecular state from blood flow or barrier function.
