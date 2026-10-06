# Phase 3 Part 6 Findings

## Scope

This task examined drainage-region coverage and regional
dissolved-oxygen variation in the frozen primary population.
Drainage region was treated as supplementary descriptive metadata,
not as a new predictor or a causal explanation.

All 8,324 station-day observations and
276 stations were retained. Missing drainage-region
labels were preserved as an explicit metadata category.

## Drainage-region metadata availability

The dataset contains 11 named drainage regions.

Drainage-region metadata are missing for
1,297 station-days
(15.58%) from
43 stations.

The missing-metadata category is not an environmental region.
Its summaries describe records that cannot be assigned using the
frozen metadata and must not be interpreted geographically.

No station was observed with multiple drainage-region states,
supporting internal consistency of the available station-level
labels.

## Unequal regional coverage

Regional coverage is strongly unequal.

GANGES-BRAHMAPUTRA-MEGHNA is the largest named category, containing
2,911 station-days from
95 stations across
21 represented years.

KRISHNA contains
1,121 station-days from
30 stations and is the
only named region represented in all 22 years.

At the opposite extreme, INDUS contains only
4 station-days from
2 stations in
1 year.

Region summaries therefore have very different levels of support.
A high or low summary from a small region cannot be compared as if
it had the same reliability as one based on many stations and years.

## Regional dissolved-oxygen summaries

Station-day dissolved-oxygen medians differ across the displayed
region categories.

NARMADA has a station-day median of
6.30 mg/L,
while MAHI has a median of
7.655 mg/L.

INDUS has the highest displayed median,
9.01 mg/L, but its
four observations and one represented year are insufficient for
interpreting that value as a stable regional characteristic.

MAHI is represented by
4 stations despite its
larger station-day count. Its summary may therefore be strongly
influenced by a small set of repeatedly sampled locations.

These differences are compatible with spatial environmental
heterogeneity, but they do not isolate a drainage-region effect.

## Effect of unequal station weighting

Station-day medians and equal-station medians are generally similar,
but important differences remain.

For GANGES-BRAHMAPUTRA-MEGHNA, the station-day median is
7.00 mg/L and the
equal-station median is
6.90 mg/L.

For the missing-metadata category, the station-day median is
6.60 mg/L compared
with an equal-station median of
7.06 mg/L,
a difference of
0.46 mg/L.

This indicates that repeatedly sampled stations within the
missing-metadata group tend to pull its station-day median downward
relative to the typical station median. It does not identify why
those stations have lower dissolved oxygen.

Weighting differences are also visible for some smaller named
regions. Such differences reinforce that regional station-day
summaries combine environmental variation with unequal monitoring
intensity.

## Statistical-tail structure

The missing-metadata category has
10.64% of its station-days below
the Part 1 lower boxplot fence. Because this category is not a
region, the result cannot be given a regional environmental
interpretation.

GANGES-BRAHMAPUTRA-MEGHNA has a lower-tail proportion of
5.26%, based on the largest and
most geographically inclusive named-region sample.

SUBARNEREKHA has a lower-tail proportion of
5.50%, but it is represented
by only 4 stations.

MAHI has the largest upper-tail proportion among the named regions,
8.80%, but this is based on only
4 stations.

These tail proportions describe statistical distance from the
overall target distribution. They are not ecological thresholds,
regulatory exceedance rates, or labels of regional water quality.

## Scientific interpretation

The summaries provide evidence that dissolved-oxygen distributions
are not identical across the represented drainage-region groups.

However, drainage region is entangled with station identity,
sampling frequency, monitoring years, seasonal coverage, and the
number of stations represented. Region-level differences therefore
cannot be attributed solely to drainage-basin environmental
conditions.

A drainage-region label also represents a broad spatial unit.
Considerable variation can exist among rivers and stations within
the same region, while nearby environmental conditions may cross
administrative or drainage-region boundaries.

The results support regional heterogeneity as a modelling
hypothesis, not as an established causal mechanism.

## Implications for later Phase 3 work

1. Predictor-target relationships should be checked for possible
   station and regional heterogeneity.
2. Regional comparisons must always report station, year, and
   station-day coverage.
3. The missing-metadata population must remain explicit and must
   never be treated as a drainage region.
4. Small-region summaries, particularly INDUS, MAHI, and
   SUBARNEREKHA, require strong qualification.
5. Seasonal and temporal composition may explain part of the
   displayed regional differences.
6. Drainage-region metadata may support later contextual or
   sensitivity analysis, but no modelling decision is made here.

## Boundaries

No causal regional effect was estimated. No region was ranked as
environmentally good or bad. No missing region was inferred, and no
observation or station was removed.

No target class, predictor selection, model training, algorithm
comparison, hyperparameter tuning, random cross-validation, or SHAP
analysis was performed.
