# Phase 3 Part 7 Findings

## Scope

This task examined descriptive relationships between dissolved
oxygen and the five frozen primary predictors.

The analysis used all
8,324
aligned station-day observations. No target or predictor values
were missing.

Pearson correlations, Spearman correlations, density views and
quantile-bin summaries were used for environmental understanding.
They were not treated as predictor-importance measures or causal
effects.

## Overall relationship structure

None of the five predictors has a strong unadjusted correlation
with dissolved oxygen. Substantial dissolved-oxygen variation
remains visible across nearly every observed predictor range.

The relationships therefore cannot be represented adequately by
one predictor acting alone. Station identity, season, year,
drainage region, monitoring design and other unmeasured
environmental processes may contribute to the observed structure.

Correlation magnitude is not used to rank, select or remove
predictors.

## Water temperature

Water temperature has a Pearson correlation of
-0.218
and a Spearman correlation of
-0.278
with dissolved oxygen.

The negative direction is consistent across the correlation
measures, density plot and quantile-bin summaries. The dissolved-
oxygen median decreases from
7.695
mg/L in the lowest temperature bin to
6.300
mg/L in the highest, a difference of
-1.395
mg/L.

The stronger negative Spearman value suggests a broadly ordered
decreasing relationship that is not perfectly linear. This pattern
is environmentally compatible with lower oxygen solubility in
warmer water and with seasonal changes in biological activity.

Those mechanisms remain hypotheses. Temperature is also associated
with season, location and sampling conditions, so the marginal
relationship does not establish a direct causal temperature effect.

## pH

pH has a Pearson correlation of
0.173
and a Spearman correlation of
0.153.

Quantile-bin target medians generally rise across the lower and
middle pH range, then level off or decline slightly at the upper
end. The first-to-last bin difference is
0.510
mg/L.

The pattern is therefore modestly positive but not strictly linear.
The lowest pH bin spans a comparatively broad range and contains
the isolated low-pH endpoint, so it cannot identify a specific
environmental threshold.

## Nitrate-N

Nitrate-N has a Pearson correlation of
-0.095
and a Spearman correlation of
-0.041.

Most quantile-bin target medians remain close together and do not
form a consistently decreasing sequence. The highest predictor bin
has a lower target median than the lowest bin, with an endpoint
difference of
-0.260
mg/L.

The more negative Pearson value is compatible with influence from
the long nitrate upper tail. The highest bin spans a very wide
concentration range, including the isolated maximum, and does not
define an environmental threshold.

The evidence supports at most a weak, heterogeneous marginal
nitrate relationship in this population.

## Nitrite-N

Nitrite-N has a Pearson correlation of
-0.081
but a Spearman correlation of
0.021.

The sign difference and irregular quantile-bin medians indicate
that one linear or monotonic coefficient is an inadequate summary.
The first-to-last bin difference is
0.240
mg/L, but intermediate bins do not follow a consistent increasing
pattern.

The density plot also shows repeated concentration values and
substantial dissolved-oxygen overlap. Tail observations, reporting
precision, station composition or genuinely different
environmental regimes could contribute to this structure.

No stable positive or negative nitrite relationship is established.

## Total phosphorus

Total phosphorus has a Pearson correlation of
-0.156
and a Spearman correlation of
-0.125.

Quantile-bin medians show possible curvature. Dissolved oxygen is
relatively stable or slightly higher through intermediate
phosphorus bins, then declines in the upper bins. The lowest-to-
highest predictor-bin target-median difference is
-1.250
mg/L.

The highest phosphorus bin has a target median of
5.650
mg/L and a visibly broader lower side. However, that bin spans a
wide concentration range and contains the isolated maximum.

The pattern is compatible with poorer oxygen conditions under some
high-phosphorus settings, but it does not establish phosphorus as
the direct cause. Nutrient sources, organic loading, station,
season, flow and other environmental conditions may be involved.

## Predictor-predictor correlation structure

Nitrite-N and total phosphorus have a Pearson correlation of
0.158
and a substantially larger Spearman correlation of
0.536.

This suggests shared monotonic ordering that is obscured on the raw
scale by skewness, repeated values and distant observations. It may
be compatible with shared pollution or hydrological processes, but
this analysis does not establish a common source or causal link.

The presence of predictor-predictor association also means that
marginal predictor-target relationships should not be interpreted
as isolated effects.

## Distribution and preprocessing implications

The nutrient predictors show strong right skew, repeated
measurement values and highly unequal support across their ranges.
Total phosphorus produced
9
distinct quantile bins rather than ten because tied values were
kept together.

Logarithmic nutrient axes were used only for visualization. The
persisted feature values were not transformed.

These characteristics justify comparing scientifically defensible
preprocessing strategies during later modelling. They do not
justify automatic logarithmic transformation, deletion, capping,
winsorization or imputation during Phase 3.

Any later transformation or scaling must be learned inside the
training portion of each frozen station-grouped fold.

## Environmental and modelling hypotheses

1. Temperature may have a broadly decreasing, potentially
   nonlinear relationship with dissolved oxygen.
2. The pH relationship may rise through the central range and
   plateau toward the upper range.
3. Nitrate-N may have only a weak marginal relationship or one that
   differs among environmental contexts.
4. Nitrite-N may require nonlinear or context-dependent
   representation rather than a single linear effect.
5. High total-phosphorus conditions may be associated with lower
   and more variable dissolved oxygen in part of the population.
6. Nutrient predictors may share environmental sources or processes
   and should not be interpreted independently from one another.
7. Later modelling should allow nonlinear structure to be evaluated
   under the frozen station-grouped validation design.

These are hypotheses for later testing, not conclusions about
predictor importance or causal mechanisms.

## Boundaries

No predictor was ranked, selected, removed or converted into a new
feature. No environmental threshold was created from the quantile
bins.

No regression line, smoother, predictive model, feature selection,
interaction search, algorithm comparison, hyperparameter tuning,
random cross-validation or SHAP analysis was performed. No
observation was removed or altered.
