---
name: omics-conjecture-review
description: Automatically connect benign biology research questions, study plans, dataset triage, and unexpected findings to relevant open Anthropic Claude Conjectures entries, then verify whether the link is actionable. Also audit evidence and propose falsifiable hypotheses from non-sensitive public omics tables.
---

# Omics Conjecture Review

Turn an unexpected observation into a testable claim without confusing an annotation, an association, or a predicted mechanism with a discovery. Use public, non-sensitive expression matrices, annotated features, sample metadata, figures, and papers. Do not use this workflow for pathogen or viral capability discovery, raw-sequence mining, genome editing design, molecular optimization, or experimental engineering. If a mixed request includes those, continue with the non-sensitive evidence review only.

## Research-time catalog check (default)

On a new in-scope research question, study plan, dataset triage, or unexpected finding, check the [Claude Conjectures catalog](https://conjectures.claude.com/genome-gazing) without waiting for the user to name it. Use [catalog linking](references/catalog-linking.md) for discovery, matching, status verification, and reporting. Make this a short part of the existing research result, not a new project. Skip when the task is only formatting, routine execution of a settled protocol, or restating a question already checked in the same session. An unusable catalog or no appropriate match must not block the requested research.

## Choose the mode

- **Connect a question or dataset:** Run the default catalog check first. Then continue the requested work. If the best link is only an analogy, label it as such; never force a match.
- **Review a claim:** Read the full non-sensitive entry, including captions, limitations, citations, and outcome. Separate what the entry reports from what the cited dataset or paper actually verifies. Start with [casebook](references/casebook.md) if the claim resembles one of those cases.
- **Find a candidate:** Write one bounded contrast (organism, tissue, assay, condition, time, unit). Begin with an auditable processed table and sample sheet; don't promise analyses if either is missing. Inspect the expected pattern before searching for exceptions. Report the number of patterns explored when known; do not apply confirmatory language to a post hoc screen.

## Make the claim earn its place

1. **Measure.** Give the exact observation and its denominator, unit, accession or paper, panel/table, and processing status. Record donor/animal/cohort counts apart from cells, reads, or observations. Flag missing status distinctly from zero. Do not infer cell identity from a cluster name alone.
2. **Challenge.** State the strongest mundane alternative and one check that could overturn the claim. Pick the relevant checks: sample identity and repeat cohorts; batch/age/time confounding; mixed cells or ambient RNA; annotation, mapping and denominator artifacts. For ratios and effects, state the reference class or baseline and test a defensible alternative. A second agent's reread is not replication.
3. **Check independence and novelty.** Match dataset accession, cohort, assay, visit, and sample IDs before calling sources independent. Check the nearest original papers and aliases. Classify the result as known, incremental, possibly new, or unverified; record search terms and corpus when claiming a search gap. Do not substitute a bibliography or another summary for the evidence.
4. **Separate confidence from importance.** Classify the bridge from measurement to interpretation as descriptive, supported by an orthogonal assay or an independent dataset, or experimentally tested. Name exactly which part is supported. Rank leads within a scope primarily by evidence and a feasible falsifier, not by how surprising the title sounds. An unavailable count matrix, uncertain denominator, or insufficient biological replication is a reason to hold rather than impute.
5. **Deliver a claim card.** Include: one-sentence hypothesis, observation plus source, inference and competing explanation, independent check and novelty, predicted result that would falsify the hypothesis, disposition (advance to exploratory analysis / hold / drop), and next feasible step with a stop condition. List what was not run. Prefer markdown; for batches use one row per hypothesis with source locators and a separate record for each evidence item.

For a brain-vascular or BBB sanity check, read [the coverage example](references/coverage.md). Report per-animal coverage before testing a vascular expression program; distinguish molecular state from blood flow or barrier function.
