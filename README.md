# omics-conjecture-review

**English** · [한국어](README.ko.md)

An agent skill that draws research ideas for omics work from [Anthropic’s Claude Conjectures catalog](https://conjectures.claude.com/genome-gazing) and the technical paper behind it. Each catalog entry records an expectation that public data broke and the checks that kept or narrowed the claim. The skill borrows that pattern, re-poses it on your organism, tissue and dataset, and turns it into a hypothesis you can try to falsify.

![A white bear in a blue tie reads an open biology textbook showing a cell and a DNA double helix.](assets/omics-conjecture-review-banner.png)

Borrowing an idea is not the same as finding a match. A shared keyword does not make two research questions comparable, so the skill grades the overlap separately and labels every borrowed idea as speculative.

```text
Research question or dataset
  → read catalog entries as idea cards (expectation → break → deciding check)
  → re-pose on your organism, tissue, assay and contrast
  → generate wide → refute → merge → grade → narrow
  → claim card: hypothesis, falsifier, first check, stop condition

Alongside: grade the overlap (direct / transferable / idea borrowed / no direct match / not checked)
```

## Try it on a research question

```text
Do datasets labeled MC38 come from the same lineage?
Check Claude Conjectures and separate what the public data show
from what is still inferred.
```

This is a **direct match** to [the MC38 conjecture](https://conjectures.claude.com/genome-gazing/290). Genetic groups are observed in the public records; the historical origin of every stock is not established. A useful next step is to audit stock provenance before pooling studies.

Compare that with a question about **brain vascular cells after spaceflight** in [NASA OSD-352](https://osdr.nasa.gov/osdr/data/osd/files/352). The catalog search documented in the skill found **no direct match**, so no catalog result counts as evidence there. The idea pass still runs: the MC38 pattern (a label can hide structure) becomes a question about whether the neurovascular cluster is really vascular in each mouse. See the [worked example](references/coverage.md).

## What comes back

- **Borrowed ideas (speculative):** up to three, each with the source entry, the pattern borrowed, the question re-posed on your data, whether your data can observe it, and a first check with a stop condition.
- **Overlap grade:** direct match, transferable method, idea borrowed, no direct match, or not checked if the catalog cannot be verified.
- **Candidate funnel:** how many candidates were generated, refuted, merged and carried forward.
- **Claim cards** for what survives: hypothesis, idea source, observation versus interpretation, falsifier, and next step.

The skill works with public, non-sensitive expression, annotation and sample metadata. It does not mine raw sequences or design biological interventions. This project is independent of Anthropic.

## Use the skill

In ChatGPT, select **omics-conjecture-review** from your installed Skills. In Codex, you can also install the repository as a user-level skill:

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
git clone https://github.com/hpend2373/omics-conjecture-review.git \
  "${CODEX_HOME:-$HOME/.codex}/skills/omics-conjecture-review"
```

Use an unused destination so you don’t overwrite an existing installation. No package installation is needed; live matching needs web access.

Start with [SKILL.md](SKILL.md). [Idea borrowing](references/idea-borrowing.md) is the core procedure. The [matching guide](references/catalog-linking.md) defines the overlap grades; the [casebook](references/casebook.md) lists idea patterns and checks from four entries.
