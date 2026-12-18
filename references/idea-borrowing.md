# Borrow an idea from the catalog and the paper

Sources: the [Genome Gazing index](https://conjectures.claude.com/genome-gazing) and the [Anthropic technical paper](https://www.anthropic.com/document/scaling-agentic-discovery-reveals-anomalous-biological-phenomena) (Results and Methods: lead ranking and conjecture selection, rubric rating, rederivation test).

What transfers and what does not: the paper's main campaigns read raw sequence, protein clusters and predicted structures. That exploration is outside this skill. What transfers is the shape of an idea (an expectation that public data broke) and the process around it (generate widely, refute, narrow, re-derive blind), applied here to processed public expression tables, annotations and sample metadata. Use only clearly benign entries as pattern sources.

## 1. Read the entry as an idea card

Open the entry page; a title is not enough. Record the link and the date checked, then fill:

| Field | What to write |
|---|---|
| Data | Which public data, at what level of processing |
| Expectation | The default that everyone assumes |
| Break | The observation that violates it, with its denominator |
| Claim as narrowed | What the entry ends up asserting, and where it stops short |
| Deciding check | The control or alternative explanation that kept or cut the claim |
| Still open | What the entry itself says is untested |

## 2. Re-pose it on the user's data

Keep the Expectation → Break shape and replace the organism, tissue, assay and contrast with the user's. Write a question the user's table could answer: "In <dataset>, does <expected pattern> hold for <unit>, and where does it break?" Then state:

- what changed from the entry (organism, tissue, readout, contrast);
- that nothing about the entry's result is assumed to carry over;
- whether the user's modality can observe the break: yes, partly, or no. If the idea needs allele-level reads and only a count matrix exists, say so in one line and drop it rather than stretching.

## 3. Lenses for expression tables

These are this skill's translation of the catalog's idea patterns for processed omics tables. They are not a list taken from the paper. Each lens is a question, not a finding.

| Lens | Ask of the table and sample sheet | Entry that shows the pattern |
|---|---|---|
| A label hides structure | Do samples that share a label (cell line, strain, tissue, cluster name) split into groups on an independent readout? | [MC38](https://conjectures.claude.com/genome-gazing/290) |
| The expected family is not the dominant one | When the reference gene set is widened, is the function credited to the canonical family carried by another family in this tissue? | [Shark olfactory receptors](https://conjectures.claude.com/genome-gazing/22) |
| The effect follows something other than the named factor | Does the difference track parent, genotype, batch or animal rather than the condition in the title? | [Peanut leaf imprinting](https://conjectures.claude.com/genome-gazing/232) |
| A feature contradicts its reference model | Do transcripts or isoforms disagree with the annotation they are counted against, and is the reference the right species and build? | [Arthropod transcript assembly](https://conjectures.claude.com/genome-gazing/297) |
| One unit carries the pattern | Does the expected pattern hold in every animal, donor or time point, or does one of them supply most of the signal? | [Coverage example](coverage.md) |
| Present where absence is expected, or the reverse | Is a gene or program detected in a tissue or lineage where it should be missing, and is "missing" a true zero or unmeasured? | Find and open a benign entry in the index before citing one |

Add a lens only after reading the entry that motivates it.

## 4. Generate wide, then narrow

The paper's campaigns asked agents to report "anything that seems novel, unusual, interesting or previously undescribed", then had separate agents check, merge, grade and narrow the reports before people curated them. Use the same order at small scale:

1. **Generate.** Read the expected pattern first. Then list what looks unusual or contrary to it, using the lenses. Aim for five to ten candidates and record the count.
2. **Refute.** Check each against the dataset's own metadata and the nearest original papers. Drop what is refuted or already described, and keep the reason.
3. **Merge.** Combine candidates only when the observation and the unit are the same. Wording alone is an unreliable basis: the paper's own audit judged a sizeable share of merges by wording to be wrong.
4. **Grade.** Score evidence and impact separately. Grade blind to where the idea came from (a borrowed pattern or the user's hunch).
5. **Narrow.** Rewrite each claim as the broadest statement the evidence supports.
6. **Carry forward at most three** to claim cards. Report generated, refuted, merged and carried counts.

## 5. Controls borrowed from the paper

- **Blind restatement** (from the rederivation test, which removed organism names, accessions and most annotations): take a small extract with sample, condition and cluster labels hidden and state what it shows. A claim that only appears with the labels visible may be label-driven or recalled. A reread by a second agent is still not replication.
- **No-data control:** ask whether the claim would have been stated from the question alone. If so it is prior knowledge, not a finding from this table.
- **Look-alike control:** run the same procedure on a well-characterized gene set or contrast where the answer is known. The procedure should not call it new.
- **Split:** where the number of animals or donors allows, choose thresholds on one part and test on the other. With few biological units, say that no hold-out was possible instead of splitting cells.
- **Baseline:** compare against the simplest rule, such as random gene sets matched for size and expression level.
- **Independent regrade:** a second grade measures how steady the rating is, not whether the claim is true.

## 6. Report borrowed ideas

One row per idea, three at most: **entry and date checked • pattern borrowed • re-posed question • observable in the user's data (yes / partly / no) • first check and stop condition**. Label the section "Borrowed ideas (speculative)".

- Do not present a borrowed idea as a match, and do not say the entry supports the user's hypothesis or the reverse.
- Do not start analysis, contact a lab, apply for funding, send data, or set a recurring check on the basis of a borrowed idea. Propose the first check and continue the original work within its own permissions.
- An idea that reaches the user's data goes through "Make the claim earn its place" in SKILL.md like any other hypothesis.
