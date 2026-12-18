# Worked example: a brain-vascular cluster is an entry point, not an endpoint

Question: Is a flight-associated vascular expression comparison feasible in the processed mouse brain data from [NASA OSD-352](https://osdr.nasa.gov/osdr/data/osd/files/352)?

Observed in the public single-nucleus metadata: cluster 12 (Neurovasculature) counts by mouse are flight 184, 10, 34 and ground 41, 30 (299 total; one mouse is 61.5%). The broad predicted vascular subset counts are 118, 7, 23 and 27, 15. Cluster 12 includes nonvascular assignments. Do not substitute the similarly numbered spatial cluster.

- Claim actually supported: every mouse contributes to the broad cluster, but coverage is imbalanced.
- Held claim: flight consistently changes a specific endothelial or pericyte program. The cluster label, pooled nuclei and a visually separated UMAP do not establish it.
- Next check: audit the fine annotation and per-animal coverage with prespecified criteria for each cell class. Report exclusion counts and their balance. If the target subtype is too sparse or result is dominated by one mouse, report descriptive findings and stop instead of fitting a pooled per-cell treatment test. If coverage is adequate, summarize at the mouse level, show each animal, and report leave-one-mouse-out sensitivity as exploratory.
- Falsifier for a consistent shift: direction does not hold after removal of the dominant animal or after restriction to confidently annotated cells. This does not prove no biological effect.
- Do not infer human cerebral blood flow, BBB permeability, or clinical outcomes from these molecular records.

Second stop case: [NASA OSD-613](https://osdr.nasa.gov/osdr/data/osd/files/613) has a larger flight/ground mouse cohort but a larger mouse count does not establish usable endothelial data. If the required processed matrix, barcode labels, or per-mouse join cannot be verified, report the missing object and do not turn an indexing gap into a negative biological result.
