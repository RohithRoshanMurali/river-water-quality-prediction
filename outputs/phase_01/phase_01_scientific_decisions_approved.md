# Phase 1 Approved Scientific Decisions

Project: River Water Quality Prediction

Scientific decision state: APPROVED

All eight Phase 1 decision choices are approved as Option A.

## P1-D01 — Detection-limit treatment

**Approved option:** A

**Final status:** APPROVED

**Scientific rationale:** Numeric measurements are retained because blank detection-limit fields do not demonstrate censoring. Substitution would introduce unsupported assumptions.

**Required condition:** Document that censoring information is unavailable. Do not apply LOD/2, LOD/sqrt(2), zero substitution, or similar rules without supporting evidence.

## P1-D02 — GRQA outlier-flag treatment

**Approved option:** A

**Final status:** APPROVED WITH REQUIRED SENSITIVITY

**Scientific rationale:** The GRQA outlier flag has uneven prevalence and has not been established as a scientifically validated automatic exclusion criterion.

**Required condition:** Preserve the flag. Later compare primary results with a flagged-record exclusion sensitivity analysis.

## P1-D03 — Extreme-value handling

**Approved option:** A

**Final status:** APPROVED WITH REQUIRED SENSITIVITY

**Scientific rationale:** Phase 0 thresholds were screening triggers rather than validated error limits. Magnitude alone is insufficient evidence for deletion.

**Required condition:** Preserve extreme indicators and provenance/QC fields. Later test a predeclared suspicious-extreme sensitivity variant.

## P1-D04 — Repeated pH measurements and method codes

**Approved option:** A

**Final status:** APPROVED, METHOD EFFECT REMAINS UNRESOLVED

**Scientific rationale:** The frozen daily median provides one station-day value without arbitrarily privileging either pH method.

**Required condition:** Preserve method codes before aggregation. Later quantify method disagreement and compare method-specific or restricted-method sensitivity datasets.

## P1-D05 — Final temporal scope

**Approved option:** A

**Final status:** APPROVED WITH REQUIRED SENSITIVITY

**Scientific rationale:** The 2020-2021 monitoring increase changes sampling composition but does not establish that the observations are invalid.

**Required condition:** Keep 2000-2021 as the primary scope. Later test temporal stability, including a sensitivity analysis excluding 2020-2021.

## P1-D06 — Final target

**Approved option:** A

**Final status:** APPROVED, TARGET CONFIRMED

**Scientific rationale:** Dissolved oxygen remains aligned with the frozen research question and has broad temporal and station coverage.

**Required condition:** Use approved units and QC handling. Preserve low-DO and high-DO observations unless specific evidence identifies an error.

## P1-D07 — Primary and secondary feature sets

**Approved option:** A

**Final status:** APPROVED

**Scientific rationale:** The core feature set retains substantially more station-days and stations. Requiring NH4N and COD would change the study population before their added value is established.

**Required condition:** Use TEMP, pH, NO3N, NO2N, and TP as primary predictors. Treat NH4N and COD as prespecified secondary variants and report changes in performance and sample composition.

## P1-D08 — Drainage-region metadata

**Approved option:** A

**Final status:** APPROVED

**Scientific rationale:** Station ID directly represents the intended unseen-station generalization. Drainage metadata are incomplete.

**Required condition:** Use station ID for grouping and never as a predictor. Retain drainage labels for descriptive or secondary analysis without excluding stations when labels are absent.

## Remaining follow-up work

The registered sensitivity analyses remain required in later phases but do not block Phase 1 closure.

The Phase 1 handoff is the only remaining closure item.
