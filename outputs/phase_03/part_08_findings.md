# Phase 3 Part 8 Findings

## Scope and definition boundary

This task examined environmental and monitoring conditions
associated with observations below the previously documented
Part 1 lower statistical fence of
3.60 mg/L dissolved oxygen.

The fence is the conventional lower boxplot boundary for the
frozen target distribution. It is not an ecological threshold,
regulatory standard, water-quality class or new target
definition.

All 8,324 station-days were retained. No
observation was relabelled in a persisted Phase 2 artifact,
removed, capped or transformed.

## Size and station distribution of the lower tail

The lower statistical tail contains
359 station-days, representing
4.31% of the frozen primary
population.

These observations occur across
81
of the 276 monitoring
stations. The condition is therefore geographically distributed
but not evenly distributed.

The largest station contributor is
PINGALWADA (`IND02472`), with
98 lower-tail observations.
This is
27.30%
of the complete lower statistical tail.

The three largest station contributors account for
158 observations
(44.01%)
of the tail.

Predictor comparisons at the station-day level may therefore
partly reflect the environmental conditions and monitoring
frequency of repeatedly sampled low-oxygen stations.

## Water-temperature context

Lower-tail observations have a median water temperature of
25.00
degrees Celsius, compared with
26.00
degrees Celsius among the remaining observations.

Lower-tail prevalence is
6.58% in the
coolest quantile bin, declines to approximately
2.50% in the
warmer-middle range, and rises to
5.85% in the
hottest bin.

This U-shaped prevalence pattern shows that the lowest dissolved-
oxygen observations are not explained simply by high water
temperature. Cooler low-oxygen conditions may represent different
stations, seasons, pollution regimes or hydrological settings from
hotter low-oxygen conditions.

The overall negative temperature-target relationship from Part 7
remains environmentally plausible, but it is not sufficient to
explain the lower statistical tail.

## pH context

Lower-tail observations have a median pH of
7.63, compared
with 7.94 among
remaining observations.

Lower-tail prevalence decreases from
10.79% in the lowest pH bin
to 1.59% in the highest.

This is a clearer ordered relationship than the modest overall
pH correlation alone suggested. Nevertheless, the two pH
distributions overlap substantially, and the lowest bin covers a
broad range that includes the isolated low-pH endpoint.

Lower pH is therefore a common co-occurring condition, not a
demonstrated cause or classification rule.

## Nitrate-N context

The median nitrate-N concentration is
1.300
mg/L in the lower tail and
0.725
mg/L among remaining observations.

Bin-level prevalence is irregular but tends to be higher in the
upper concentration range. It reaches
8.88% in the highest
nitrate bin, compared with
0.48% in the lowest.

The irregular intermediate pattern and wide highest bin indicate
heterogeneity rather than a single nitrate threshold.

## Nitrite-N context

The median nitrite-N concentration is
0.090
mg/L in the lower tail and
0.030
mg/L among remaining observations.

Lower-tail prevalence increases across the upper nitrite bins,
reaching
11.64% in the highest
bin.

This upper-range structure was obscured by the near-zero overall
Spearman target correlation in Part 7. It demonstrates why a
single global correlation is insufficient for a nonlinear or
heterogeneous relationship.

## Total-phosphorus context

Total phosphorus shows the strongest descriptive separation.

Its median is
0.380
mg/L in the lower tail and
0.050
mg/L among remaining observations.

The lower-tail interquartile range is
0.204
to
0.790
mg/L. The remaining-population interquartile range is
0.013
to
0.140
mg/L. These two interquartile ranges do not overlap.

Lower-tail prevalence reaches
21.68% in the highest
phosphorus bin. That bin contains
178
lower-tail observations, or
49.58%
of the entire lower tail.

The highest two phosphorus bins together contain
265 lower-tail observations
(73.82%).

High phosphorus is therefore an important co-occurring condition
in this dataset. The result does not establish a causal phosphorus
effect because station, source, organic loading, season, flow and
other nutrient conditions have not been jointly separated.

## Temporal and seasonal context

The highest annual lower-tail proportion is
14.29% in
2019.

Annual coverage, station composition and sampling intensity change
substantially across the study period. The annual pattern cannot
therefore be interpreted as a national environmental trend.

The highest calendar-month lower-tail proportion is
6.79% in
March.

At the broader seasonal level,
Pre-monsoon has the highest lower-tail proportion,
6.53%.

These results are compatible with seasonal hydrology, pollutant
concentration, temperature, mixing or runoff processes. However,
unequal month-by-year and station coverage prevents a causal
seasonal conclusion.

## Drainage-region and metadata context

The missing drainage-region metadata category has a lower-tail
proportion of
10.64%. This category is not
a geographic region and cannot support a regional environmental
interpretation.

GANGES-BRAHMAPUTRA-MEGHNA, the largest named region, has a
lower-tail proportion of
5.26% across
95 stations.

Other named-region proportions have much smaller or temporally
narrower station support. Regional context may matter, but the
available summaries cannot isolate a drainage-region effect.

## Integrated environmental hypotheses

1. Low dissolved oxygen in this population likely arises through
   multiple environmental regimes rather than one universal
   predictor threshold.
2. Elevated total phosphorus is the clearest measured condition
   associated with the lower statistical tail.
3. Elevated nitrite-N and, less consistently, nitrate-N also
   co-occur more frequently with lower-tail observations.
4. Lower pH commonly accompanies lower-tail dissolved oxygen.
5. Temperature may affect dissolved oxygen differently across
   stations, seasons and pollution contexts; high temperature
   alone does not explain the observed tail.
6. Persistent station-level differences indicate that local
   environmental conditions or station-specific measurement
   contexts are important.
7. Nutrient dependence, temporal imbalance, seasonal variation and
   regional coverage must be considered together in later
   modelling.

These hypotheses organize later modelling questions. They are not
causal findings, feature rankings or intervention recommendations.

## Implications for later preprocessing and modelling

1. Predictor scales differ substantially, so algorithms requiring
   scaling must learn it within each training fold.
2. Nutrient predictors are strongly right-skewed and contain
   repeated low values and distant upper observations.
3. Raw-scale and scientifically defensible transformed variants
   may be compared later, but no transformation is selected here.
4. Possible nonlinear and context-dependent relationships support
   evaluating algorithms capable of representing nonlinearity.
5. Predictor-predictor dependence means marginal relationships
   cannot be treated as isolated effects.
6. Station-grouped validation remains essential because repeated
   observations from the same station are not independent evidence
   of performance at an unseen station.
7. The approved flagged-record, suspicious-extreme, pH-method and
   pre/post-2020 sensitivities remain required.
8. No EDA result justifies deleting, capping or relabelling any
   observation.

## Boundaries

The lower boxplot fence remains a descriptive statistical marker.
No ecological class, regulatory exceedance definition or new
prediction target was created.

No classifier, regression, smoother, feature-selection method,
predictor ranking, interaction search, model comparison,
hyperparameter tuning, random cross-validation or SHAP analysis
was performed. No Phase 2 artifact or frozen validation fold was
changed.
