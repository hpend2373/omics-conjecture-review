# omics-conjecture-review

**English** · [한국어](README.ko.md)

An agent skill that checks whether a new omics research question overlaps with an open biological conjecture. It finds relevant entries in [Anthropic’s Claude Conjectures catalog](https://conjectures.claude.com/genome-gazing), reads their evidence, and works out what your data can actually test.

![A white bear in a navy tie compares an omics heatmap with a hypothesis card through a magnifying glass.](assets/omics-conjecture-review-banner.png)

A shared keyword does not make two research questions comparable. The skill checks the organism, tissue, assay and comparison before calling something a match.

```text
Research question → official catalog entry → original evidence → next check
                                         ↘ no direct match → continue the research
```

## Try it on a research question

```text
Do datasets labeled MC38 come from the same lineage?
Check Claude Conjectures and separate what the public data show
from what is still inferred.
```

This is a **direct match** to [the MC38 conjecture](https://conjectures.claude.com/genome-gazing/290). Genetic groups are observed in the public records; the historical origin of every stock is not established. A useful next step is to audit stock provenance before pooling studies.

Compare that with a question about **brain vascular cells after spaceflight** in [NASA OSD-352](https://osdr.nasa.gov/osdr/data/osd/files/352). The catalog search documented in the skill found **no direct match**. The useful check is per-mouse cell-type coverage, not borrowing an unrelated mouse result. See the [worked example](references/coverage.md).

## What comes back

- **Direct match**, **transferable method**, **no direct match**, or **not checked** if the catalog cannot be verified.
- For useful matches: the original entry, reported validation status, the observation versus the interpretation, and one feasible next check with a stop condition.

The skill works with public, non-sensitive expression, annotation and sample metadata. It does not mine raw sequences or design biological interventions. This project is independent of Anthropic.

## Use the skill

In ChatGPT, select **omics-conjecture-review** from your installed Skills. In Codex, you can also install the repository as a user-level skill:

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
git clone https://github.com/hpend2373/omics-conjecture-review.git \
  "${CODEX_HOME:-$HOME/.codex}/skills/omics-conjecture-review"
```

Cloning requires access to this private repository. Use an unused destination. No package installation is needed; live matching needs web access.

Start with [SKILL.md](SKILL.md). The [matching guide](references/catalog-linking.md) defines the decision rules; the [casebook](references/casebook.md) shows how to check a claim against its evidence.
