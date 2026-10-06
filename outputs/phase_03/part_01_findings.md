# Phase 3 Part 1 Findings

## Scope

This task examined the structure of the frozen primary Phase 2
population and the distribution of the dissolved-oxygen target.
No observations were removed, no Phase 2 definition was changed,
and no modelling was performed.

## Dataset overview

The primary population contains 8,324 station-days
from 276 monitoring stations.
It covers 968 distinct
calendar dates between 2000-01-01
and 2021-12-07.

There are no duplicate station-date rows. The dissolved-oxygen target,
all five primary predictors, latitude, and longitude are complete in
the frozen primary population.

Drainage-region labels are missing for
1,297
rows (15.58%). Drainage-region comparisons
must therefore be treated as supplementary and must report the
population represented.

## Temporal coverage

Every calendar year from 2000 through 2021 is represented, but
sampling coverage is strongly uneven. Annual station-day counts range
from 162 in
2018 to
1,326 in
2021.

Coverage rises sharply to 1,066 station-days in 2020 and
1,326 in 2021. The number of represented stations also changes
substantially across years.

This imbalance means that changes in annual target distributions could
reflect changes in the monitored station population, changes in
sampling intensity, genuine environmental variation, or a combination
of these factors. The annual counts alone do not support an
environmental trend conclusion. Later temporal analysis must report
year-specific station coverage and retain the approved pre/post-2020
sensitivity analysis.

## Dissolved-oxygen distribution

Dissolved oxygen is complete for all 8,324 rows.
The mean is 6.68 mg/L and the median is
6.80 mg/L. The central 50% of observations
lies between 6.00 and 7.60 mg/L, with an
interquartile range of 1.60 mg/L.

The observed range is 0.01 to
20.00 mg/L. The skewness is
-0.707. The mean being below the median, the
negative skewness, and the histogram together indicate an asymmetric
distribution with a more substantial lower tail. A sparse upper tail
is also present, including an isolated maximum near 20 mg/L.

The target contains 702 distinct values.
Several one-decimal values occur frequently; the most frequent exact
value is 6.8 mg/L,
observed 210 times.
This repeated-value structure is consistent with measurement or
reporting precision, but the available evidence does not identify its
exact cause.

## Statistical tail observations

Using the conventional boxplot rule, the lower fence is
3.60 mg/L and the upper fence is
10.00 mg/L.

There are 359
observations (4.31%)
below the lower fence and
138 observations
(1.66%)
above the upper fence.

These fences describe statistical distance from the central
distribution. They are not ecological thresholds, error labels, or
exclusion rules.

## Context of the most distant observations

Among the ten lowest displayed observations,
9 belong to station
IND02365. They occur on multiple dates across several
years rather than as one isolated station-date record. This
concentration suggests that later station-level analysis should
investigate whether the lower tail reflects persistent local
conditions, station-specific measurement practices, or both.

Drainage-region metadata are missing for most of this displayed
low-value cluster, limiting regional interpretation.

The ten highest displayed observations are distributed across
8 stations, although some stations and
drainage regions recur. The maximum of
20.00 mg/L is isolated relative to most of the
upper tail.

The contextual patterns justify further investigation but do not
establish that any observation is erroneous. All unusual values remain
in the authoritative population.

## Implications for later Phase 3 work

1. Station-level analysis should determine how much of the target
   distribution and its tails are associated with particular stations.
2. Temporal and seasonal analyses must separate changes in monitoring
   coverage from possible environmental variation.
3. Drainage-region analysis must report missing metadata and the
   reduced population represented.
4. Later sensitivity work should evaluate the predeclared suspicious
   extremes and GRQA flags without changing the authoritative primary
   population.
5. Repeated target values should be remembered when interpreting
   fine-scale distribution plots and apparent histogram peaks.
6. The asymmetric target distribution may later affect preprocessing
   and model-error interpretation, but no transformation decision is
   made during this EDA task.

## Boundaries

No target classification or new low-dissolved-oxygen threshold was
created. Boxplot markers were not treated as invalid data. No
predictive feature selection, model training, algorithm comparison,
hyperparameter tuning, or SHAP analysis was performed.
