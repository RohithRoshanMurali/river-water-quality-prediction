# Phase 3 Part 5 Findings

## Scope

This task examined calendar-month and broad seasonal
dissolved-oxygen structure in the frozen primary population.

All 8,324 station-days, all
276 stations, all
22 years, and all 12 calendar months
were retained. No station, month, year, or observation was removed.

## Seasonal definition

The descriptive seasonal mapping follows the India Meteorological
Department convention:

- Winter: January-February
- Pre-monsoon: March-May
- Southwest monsoon: June-September
- Post-monsoon: October-December

Source:
India Meteorological Department Annual Report 2022
https://mausam.imd.gov.in/imd_latest/contents/ar2022.pdf

This all-India mapping provides a transparent common definition, but
it simplifies substantial regional differences in monsoon timing,
temperature, river flow, and climate.

## Calendar-month coverage

Every calendar month is represented in every year from 2000 through
2021. All 264 possible year-month combinations contain at least one
observation.

Monthly station-day totals are nevertheless highly unequal. They range
from 469 in
April to
1,786 in
January.

The number of represented stations also varies by month, from
153 to
214.

January contains substantially more observations than any other month.
This limits direct comparison of raw monthly counts and gives January
greater influence in any unstratified annual summary.

## Year-month coverage inequality

Coverage within the same calendar month varies sharply among years.

The smallest observed year-month combination is
April 2000,
with 3 station-days from
1 station.

The largest is
January 2021,
with 287 station-days from
101 stations.

Many of the largest year-month combinations occur in 2020–2021.
Therefore, complete month-domain coverage does not imply balanced
temporal or station coverage.

## Monthly dissolved-oxygen structure

Station-day monthly medians range from
6.32 mg/L in
June to
7.20 mg/L in
February.

The monthly pattern is broadly U-shaped:

1. Dissolved oxygen is higher in December-February.
2. Medians decline through March-May.
3. The lowest values occur around June-September.
4. Medians rise again during October-December.

The monthly interquartile band also extends further downward during
parts of the pre-monsoon and southwest-monsoon periods, indicating
greater representation of low dissolved-oxygen conditions.

## Effect of station-year-month weighting

Station-day and equal station-year-month medians follow the same broad
monthly pattern.

The largest absolute difference between the two monthly medians is
0.200 mg/L in
January.

This agreement suggests that the recurring monthly pattern is not
produced solely by a small number of repeatedly sampled
station-year-month groups.

However, equal-unit weighting does not control for all differences.
Station identities, years, regions, and sampling dates still vary
among months.

## Monthly statistical tails

The largest lower-tail proportion occurs in
March, where
6.79% of station-days
fall below the Part 1 lower boxplot fence.

The largest upper-tail proportion occurs in
February, at
3.44%.

Lower-tail prevalence is generally higher during March-May and remains
elevated in parts of the southwest-monsoon period. Upper-tail
proportions are smaller and show a different monthly pattern.

These are descriptive boxplot-tail proportions, not ecological
threshold exceedances.

## Broad seasonal summaries

Winter has the highest station-day median dissolved oxygen at
7.12 mg/L.

Pre-monsoon has a median of
6.70 mg/L.

Southwest monsoon has the lowest seasonal median at
6.40 mg/L.

Post-monsoon rises to
6.90 mg/L.

Equal station-year-month medians preserve this ordering and differ
from station-day medians by only
0.00 to
0.13
mg/L.

Pre-monsoon has the largest seasonal lower-tail proportion at
6.53%.
Winter has the largest seasonal upper-tail proportion at
2.41%.

## Environmental hypotheses

The higher winter and lower warm-season dissolved-oxygen distributions
are consistent with several plausible environmental mechanisms.

Cooler water can retain more dissolved oxygen, while warmer conditions
can reduce oxygen solubility and increase biological oxygen demand.
Pre-monsoon low-flow conditions may also concentrate pollutants in
some rivers. Monsoon runoff, organic loading, turbidity, flow changes,
and mixing could affect dissolved oxygen in different and
region-specific directions.

These mechanisms are hypotheses, not findings established by this
dataset. Water temperature, station composition, drainage region,
river flow, rainfall, pollutant inputs, and measurement context have
not yet been jointly evaluated.

The all-India seasonal pattern may combine different regional
processes and should not be assumed to apply identically to every
station or drainage region.

## Implications for later Phase 3 work

1. Predictor-target analysis should examine the relationship between
   water temperature and dissolved oxygen without treating seasonal
   co-variation as proof of causality.
2. Drainage-region analysis should assess whether seasonal patterns
   differ among represented regions.
3. Station-specific temporal analysis should revisit repeatedly low
   stations across seasons.
4. Pre/post-2020 sensitivity should retain month coverage because the
   final two years contribute many high-coverage year-month groups.
5. Later modelling may consider calendar-derived information only
   through an explicitly approved preprocessing design; no such
   decision is made here.
6. Regional climate diversity limits the interpretation of one
   all-India seasonal mapping.

## Boundaries

No causal seasonal effect, hydrological mechanism, or regional
generalization was established. No observation was removed and no
target class was created. No smoothing model, formal seasonal test,
feature selection, model training, algorithm comparison, tuning,
random cross-validation, or SHAP analysis was performed.
