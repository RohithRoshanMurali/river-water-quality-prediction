# Phase 3 Part 3 Findings

## Scope

This task examined station sampling coverage and station-level
dissolved-oxygen variation in the frozen primary population. Station
ID was used only as descriptive grouping metadata and was not used as
a predictor.

All 8,324 station-day observations and all
276 stations were retained. No sparse station, tail
observation, or unusual station summary was removed.

## Station sampling coverage

Sampling coverage is strongly unequal across stations. Station-level
record counts range from
1 to
167, with a median of
19 station-days.

The 25th percentile is
10 observations
and the 75th percentile is
39.25. Therefore,
the central half of stations has approximately
10 to
39
station-day records.

There are 18 stations with one observation,
70 stations (25.36%)
with 10 or fewer observations, and
147 stations (53.26%)
with 20 or fewer observations. Only
13 stations
have at least 100 observations.

The median station is represented in
3 observed years, while
the maximum is
20 years. Record count
and observed-year coverage therefore vary substantially and describe
different aspects of station support.

## Reliability implication

Station means, medians, standard deviations, and tail percentages do
not have equal reliability. For 18 single-observation
stations, the station mean and median equal one measurement and the
within-station standard deviation is undefined.

Extreme station summaries based on one or two observations should be
treated as descriptive records rather than stable station
characteristics. Sparse stations remain scientifically relevant, but
their apparent differences require additional observations or context
before strong interpretation.

No station-count cutoff is adopted as an exclusion rule.

## Distribution of station medians

Across the 276 stations, dissolved-oxygen medians range
from
1.70 to
9.20 mg/L.

The median of the station medians is
6.785 mg/L. The
station-median interquartile range is
6.104 to
7.300 mg/L.
The 10th and 90th percentiles are
5.375 and
7.800 mg/L.

Most station medians cluster around the overall station-day median of
6.80 mg/L, but meaningful between-station
dispersion is visible.

The most extreme high station medians are frequently associated with
one or two observations. This indicates weak support for treating
those values as persistent station characteristics.

The low-median group contains both sparse and repeatedly sampled
stations. Pingalwada, for example, has
163 observations
across
15 years and a
median dissolved oxygen of
2.94 mg/L.
Its low median cannot be explained solely by sparse sampling.

## Lower-tail station structure

The Part 1 lower statistical tail contains
359
station-days distributed across
81
stations.

The largest contributor is
PINGALWADA
(`IND02472`), with
98 lower-tail
observations out of
163
station-days. This is
60.12% of that
station's observations and
27.30% of the
entire lower tail.

The three largest displayed contributors account for
158 observations
(44.01%)
of the full lower tail. The lower tail is therefore widespread but
partly concentrated at several stations.

Repeated low values at well-sampled stations support later
station-specific, temporal, seasonal, spatial, method, and QC
investigation. They do not by themselves identify the environmental
or methodological cause.

## Upper-tail station structure

The Part 1 upper statistical tail contains
138
station-days distributed across
63
stations.

The largest contributor is
Khanpur
(`IND02121`), with
15 upper-tail
observations across
157
station-days.

The three largest displayed contributors account for
36 observations
(26.09%)
of the upper tail. Compared with the lower tail, upper-tail
contributions are less concentrated in one leading station.

## Scientific interpretation

The station-level differences are compatible with genuine spatial or
local environmental variation, but this task cannot isolate that
explanation. Stations differ in monitoring duration, observed years,
sampling intensity, dates, and likely seasonal representation.

Within-station ranges also show that some stations experience
substantial variation over time. A single station median can therefore
hide temporal or seasonal structure.

The figure suggests that station-median dispersion is greater among
sparsely sampled stations. More densely sampled stations tend to
occupy a narrower central band, although important exceptions remain.
This is a descriptive visual observation, not a formal uncertainty
model or statistical test.

## Implications for later Phase 3 work

1. Temporal and seasonal analyses must account for changing station
   composition and unequal station histories.
2. Low-tail concentration at several repeatedly sampled stations
   warrants station-specific temporal and contextual inspection.
3. Drainage-region and spatial analyses should distinguish true
   regional coverage from missing metadata.
4. Later sensitivity analyses should retain the frozen population and
   compare predeclared flagged-record and suspicious-extreme variants.
5. Modelling must preserve station-grouped validation because repeated
   observations from the same station are not independent evidence of
   performance at an unseen station.
6. Station ID remains a grouping and audit variable, never a predictor.

## Boundaries

The Part 1 boxplot fences remain descriptive statistical markers, not
ecological thresholds. No new low-dissolved-oxygen class was created.
No station was ranked as environmentally good or bad. No station or
observation was removed. No predictive feature selection, model
training, algorithm comparison, tuning, random cross-validation, or
SHAP analysis was performed.
