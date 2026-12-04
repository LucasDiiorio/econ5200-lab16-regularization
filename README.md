# econ5200-lab16-regularization
Regularization: Selection, Shrinkage and Valid Intervals

Objective

I examined how LASSO variable selection and coefficient shrinkage affect causal estimates, confidence interval coverage, and predictive performance.

Methodology

Simulated a treatment effect of 1.0 with 100 candidate controls and five true confounders.

Evaluated naive post-LASSO OLS confidence interval coverage across 200 simulated samples.

Implemented double selection (Belloni, Chernozhukov and Hansen, 2014) by combining controls that predict the treatment or outcome.

Compared LASSO and post-LASSO OLS coefficients against known true coefficients to examine shrinkage.

Wrote a five-fold cross-validation function to select the LASSO penalty, fitting the scaler inside each fold to prevent data leakage.

Built a reusable sparse_tools.py module for variable selection, treatment effect estimation, and coverage studies.

Key Findings

Naive post-LASSO OLS achieved only 82.5% coverage against a nominal 95%, with an upward-biased mean estimate of 1.0400.

Double selection improved coverage to 88.5%, retaining 26.5 controls on average. OLS using only the true confounders achieved 95.0% coverage.

LASSO selected all eight true predictors but also included 11 false positives.

LASSO shrank the true coefficients by an average of 4.6%. Refitting with OLS removed the explicit shrinkage penalty but did not eliminate selection bias.

My cross-validation function matched GridSearchCV, selecting a penalty of 0.0501 with a CV MSE of 1.0173.

I found that selecting variables for prediction does not guarantee unbiased causal estimates or valid confidence intervals.
