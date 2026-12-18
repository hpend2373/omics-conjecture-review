# Worked example: a brain-vascular cluster is an entry point, not an endpoint

Question: Is a flight-associated vascular expression comparison feasible in the processed mouse brain data from [NASA OSD-352](https://osdr.nasa.gov/osdr/data/osd/files/352)?

Observed in the public single-nucleus metadata: cluster 12 (Neurovasculature) counts by mouse are flight 184, 10, 34 and ground 41, 30 (299 total; one mouse is 61.5%). The broad predicted vascular subset counts are 118, 7, 23 and 27, 15. Cluster 12 includes nonvascular assignments. Do not substitute the similarly numbered spatial cluster.

- Claim actually supported: every mouse contributes to the broad cluster, but coverage is imbalanced.
- Held claim: flight consistently changes a specific endothelial or pericyte program. The cluster label, pooled nuclei and a visually separated UMAP do not establish it.
- Next check: audit the fine annotation and per-animal coverage with prespecified criteria for each cell class. Report exclusion counts and their balance. If the target subtype is too sparse or result is dominated by one mouse, report descriptive findings and stop instead of fitting a pooled per-cell treatment test. If coverage is adequate, summarize at the mouse level, show each animal, and report leave-one-mouse-out sensitivity as exploratory.
- Falsifier for a consistent shift: direction does not hold after removal of the dominant animal or after restriction to confidently annotated cells. This does not prove no biological effect.
- Do not infer human cerebral blood flow, BBB permeability, or clinical outcomes from these molecular records.

Second stop case: [NASA OSD-613](https://osdr.nasa.gov/osdr/data/osd/files/613) has a larger flight/ground mouse cohort but a larger mouse count does not establish usable endothelial data. If the required processed matrix, barcode labels, or per-mouse join cannot be verified, report the missing object and do not turn an indexing gap into a negative biological result.

## Idea pass on the same question

The catalog screen found no direct match for this question, so nothing in the catalog is evidence here. Three patterns still re-pose on the data, as questions only:

| Pattern borrowed | Re-posed question | Observable here | First check and stop condition |
|---|---|---|---|
| A label hides structure ([MC38](https://conjectures.claude.com/genome-gazing/290)) | Does cluster 12, labeled Neurovasculature, split into vascular and nonvascular groups within each mouse? | Yes, from the fine annotation | Tabulate fine labels per mouse. Stop if the vascular subset in any group is too sparse to summarize. |
| The expected family is not the dominant one ([shark olfactory receptors](https://conjectures.claude.com/genome-gazing/22)) | Does the flight contrast keep its direction when the vascular program is defined by a second, defensible marker set? | Partly: depends on marker detection in nuclei | Fix both marker sets before looking at the contrast. Stop if the two sets disagree on which nuclei are vascular. |
| One unit carries the pattern (this example) | Is the flight difference still present without the mouse that supplies 61.5% of the cluster? | Yes | Leave-one-mouse-out at the mouse level. Stop and report descriptively if the direction flips. |

Each surviving question goes through the claim steps in SKILL.md before it is called a hypothesis.
