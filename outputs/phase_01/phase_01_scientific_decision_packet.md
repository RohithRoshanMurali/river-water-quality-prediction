# Phase 1 Scientific Decision Packet

Project: River Water Quality Prediction

Phase: Phase 1 — Dataset Understanding & Audit

Status: AWAITING SCIENTIFIC APPROVAL

This document summarizes decisions requiring explicit scientific approval before the final Phase 2 input dataset is created.

The recommended options are provisional. They are not recorded as approved decisions by this document.

## P1-D01 — Detection-limit treatment

**Decision question:** How should the absence of usable detection-limit flags be handled?

**Evidence:** Detection-limit flags are blank throughout the selected GEMSTAT-India subset. Blank flags do not prove that censoring or reporting-limit effects are absent.

**Option A:** Retain available numeric values without substitution and document detection-limit information as unavailable.

**Option B:** Apply an assumed substitution rule despite the absence of usable detection-limit metadata.

**Option C:** Exclude affected parameters or records because the detection-limit semantics are unavailable.

**Provisional recommendation:** Option A

**Reason:** It preserves reported observations without inventing unsupported censoring rules.

**Approved option:** ____________________

**Approval notes:**

____________________________________________________________

## P1-D02 — GRQA outlier-flag treatment

**Decision question:** Should records marked by the GRQA outlier flag be removed from the primary dataset?

**Evidence:** Outlier-flag prevalence differs substantially across parameters, including high rates for NH4N, NO2N, and TSS. The flag meaning has not been established as an automatic scientific exclusion rule.

**Option A:** Retain flagged records in the initial dataset, preserve the flag, and evaluate flagged-record sensitivity later.

**Option B:** Exclude all records carrying an outlier flag.

**Option C:** Develop parameter-specific exclusion rules before dataset construction.

**Provisional recommendation:** Option A

**Reason:** Automatic removal could discard legitimate environmental extremes and materially alter some parameters.

**Approved option:** ____________________

**Approval notes:**

____________________________________________________________

## P1-D03 — Extreme-value handling

**Decision question:** How should scientifically unusual measurements be handled?

**Evidence:** The audit found substantially more threshold-defined extremes than the preliminary Phase 0 counts. Flagged and unflagged extreme records both occur, and their real-versus-error status has not been resolved.

**Option A:** Retain extremes in the initial dataset, create explicit extreme indicators, and define later sensitivity variants.

**Option B:** Remove every record beyond the Phase 0 review thresholds.

**Option C:** Remove selected cases individually before constructing the initial dataset.

**Provisional recommendation:** Option A

**Reason:** The thresholds were investigation triggers rather than validated error boundaries.

**Approved option:** ____________________

**Approval notes:**

____________________________________________________________

## P1-D04 — Repeated pH measurements and method codes

**Decision question:** How should repeated same-day pH measurements from two source method codes be represented?

**Evidence:** pH contains 42,016 repeated station-dates across all dates. Two method codes occur, and many repeated dates contain different numeric values.

**Option A:** Use the frozen parameter-wise daily median for the primary table, preserve method metadata, and prepare a later method-sensitivity comparison.

**Option B:** Restrict the primary dataset to one pH method code.

**Option C:** Treat the method codes as separate predictor variables.

**Provisional recommendation:** Option A

**Reason:** It follows the frozen daily aggregation rule while retaining the evidence required to examine method effects.

**Approved option:** ____________________

**Approval notes:**

____________________________________________________________

## P1-D05 — Final temporal scope

**Decision question:** Should 2000–2021 remain the main study period despite the monitoring increase during 2020–2021?

**Evidence:** All candidate feature sets span 2000–2021, but 2020–2021 account for 28.74% of core station-days and 50.97% of the core-plus-NH4N-plus-COD station-days.

**Option A:** Retain 2000–2021 as the main scope and require temporal coverage diagnostics and sensitivity analysis.

**Option B:** Exclude 2020–2021 from the main study period.

**Option C:** Choose a narrower period after defining a formal temporal stability criterion.

**Provisional recommendation:** Option A

**Reason:** The increased monitoring is material but does not itself establish that the observations are invalid.

**Approved option:** ____________________

**Approval notes:**

____________________________________________________________

## P1-D06 — Final target

**Decision question:** Should dissolved oxygen be confirmed as the Phase 2 target?

**Evidence:** For 2000–2021, DO has 84,965 raw records, 84,823 station-dates, and 2,145 stations. Its median is 6.9 mg/L. Extreme and flagged observations require transparent handling but coverage is substantial.

**Option A:** Confirm dissolved oxygen in mg/L as the target, subject to the approved QC and sensitivity rules.

**Option B:** Reject dissolved oxygen as the target and return to project redesign.

**Option C:** Delay target confirmation pending additional external data.

**Provisional recommendation:** Option A

**Reason:** The target has broad station and temporal coverage and remains aligned with the frozen research question.

**Approved option:** ____________________

**Approval notes:**

____________________________________________________________

## P1-D07 — Primary and secondary feature sets

**Decision question:** Which candidate feature configuration should enter Phase 2?

**Evidence:** The core six-variable table contains 8,324 station-days from 276 stations. Adding both NH4N and COD leaves 3,455 station-days from 173 stations, retaining 41.51% of core station-days.

**Option A:** Use TEMP, pH, NO3N, NO2N, and TP as the primary predictor set; retain NH4N and COD as secondary feature-set variants.

**Option B:** Require NH4N and COD in the primary table.

**Option C:** Remove one or more core predictors before any modelling based only on current availability or pooled correlations.

**Provisional recommendation:** Option A

**Reason:** It preserves the frozen candidate hierarchy and avoids discarding most complete core station-days.

**Approved option:** ____________________

**Approval notes:**

____________________________________________________________

## P1-D08 — Drainage-region metadata

**Decision question:** Should drainage-region metadata be required for modelling or validation grouping?

**Evidence:** Drainage labels are absent for 286 of 2,336 audited stations. Upstream basin-area information is unavailable. All audited stations have usable station IDs and coordinates.

**Option A:** Use station ID for primary grouped validation and retain available drainage labels as supplementary metadata.

**Option B:** Require nonmissing drainage labels and remove stations without them.

**Option C:** Use drainage labels as the primary validation groups despite their incomplete coverage.

**Provisional recommendation:** Option A

**Reason:** It matches the intended unseen-station generalization and avoids excluding stations solely because basin metadata are incomplete.

**Approved option:** ____________________

**Approval notes:**

____________________________________________________________

## Required completion state

Before Phase 1 is closed:

1. Every decision above must have an approved option.
2. The approval and rationale must be recorded in the proper Phase 1 documentation.
3. The Phase 2 input requirements must be updated from draft to approved.
4. A Phase 1 handoff must be completed.
5. No final processed dataset should be created before these decisions are approved.
