# Phase 3 Part 2 Findings

## Scope

This task examined the marginal distributions and data characteristics
of the five frozen primary predictors. The predictor set, authoritative
population, and persisted values were retained unchanged. No
predictor-target relationships, transformations, feature selection,
or modelling were performed.

## Data integrity

The primary feature matrix contains 8,324 rows and
five predictors. Its `row_id` index exactly matches the frozen station
metadata by both membership and order.

All five predictors are complete and finite. No predictor contains
missing, infinite, zero, or negative values. The target, identifiers,
dates, metadata, and construction diagnostics remain excluded from the
feature matrix.

The Phase 2 definition record confirms that no transformation,
imputation, or scaling has been applied.

## Water temperature

Water temperature has a mean of
25.01 degrees Celsius
and a median of
26.00 degrees Celsius.
The observed range is
2.60 to
39.70 degrees Celsius.

Its skewness is
-0.899, indicating
a longer lower tail. There are
305
observations below the lower boxplot fence and
10
above the upper fence.

The minimum and maximum are each unique observations. Their
environmental or methodological plausibility cannot be determined
from the marginal distribution alone. Later temporal, station-level,
method, and suspicious-extreme analyses should revisit them.

## pH

pH has a mean of 7.902 and a median of
7.925. The central distribution is
comparatively compact, but the full observed range extends from
2.00 to
9.80.

Its skewness is -0.596, reflecting
a longer lower tail. There are
93
observations below the lower boxplot fence and
13
above the upper fence.

The minimum pH of
2.00 and maximum of
9.80 are unique observations.
The low endpoint warrants later context and method-sensitivity review,
but it is not classified as erroneous here.

## Nitrate-N

Nitrate-N is strongly right-skewed. Its median is
0.7475 mg/L, while its
mean is 1.5982 mg/L.
The 99th percentile is
13.6154 mg/L,
whereas the maximum is
132.0770 mg/L.

The skewness is
16.544.
There are
739
observations
(8.88%)
above the upper boxplot fence.

The minimum of
0.0100 mg/L occurs
322
times across
35
stations. This repetition may reflect reporting precision or an
analytical floor, but detection-limit information is unavailable.
The maximum is a unique observation and should be retained for the
predeclared suspicious-extreme sensitivity analysis.

## Nitrite-N

Nitrite-N is also strongly right-skewed. Its median is
0.0300 mg/L and its mean
is 0.0950 mg/L.
The 99th percentile is
0.7590 mg/L,
compared with a maximum of
7.4382 mg/L.

The skewness is
14.754.
There are
1,125
observations
(13.52%)
above the upper boxplot fence.

The minimum occurs only twice, at two stations, while the maximum is
unique. The long upper tail should be revisited in later contextual and
sensitivity analyses without deleting or capping observations.

## Total phosphorus

Total phosphorus has the strongest numerical right skew among the five
primary predictors. Its median is
0.0500 mg/L and
its mean is
0.1612 mg/L.
The 99th percentile is
1.6400 mg/L,
while the maximum reaches
30.9000 mg/L.

The skewness is
35.740.
There are
1,006
observations
(12.09%)
above the upper boxplot fence.

The minimum of
0.0010 mg/L
occurs
998
times across
63
stations. As with nitrate-N, this repeated minimum may reflect reporting
precision or an analytical floor, but the available data do not verify
the cause. The maximum is unique and requires later sensitivity review.

## Cross-predictor implications

1. The predictors operate on substantially different numerical scales.
   Any later algorithm-specific scaling must be learned within training
   folds rather than on the full dataset.
2. Nitrate-N, nitrite-N, and total phosphorus have long upper tails and
   isolated maxima. Later work should compare raw-scale and scientifically
   justified preprocessing choices without changing the frozen data.
3. Temperature and pH have more prominent lower tails, so their distant
   low values require station, date, method, and QC context.
4. Repeated nutrient minima may indicate reporting resolution or
   analytical floors. No detection-limit substitution is supported.
5. Boxplot flags identify statistical distance, not environmental
   invalidity. They do not justify automatic deletion, winsorization,
   or capping.
6. The marginal plots do not establish predictor importance or
   relationships with dissolved oxygen.

## Boundaries

All observations and all five frozen primary predictors were retained.
No transformation, imputation, scaling, target relationship, predictive
feature selection, model training, algorithm comparison, tuning, or
SHAP analysis was performed.
