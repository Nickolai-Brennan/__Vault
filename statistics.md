### Statistics & Data Analysis — Terminology Dictionary

A reference guide covering foundational statistics, analytical methods, probability, mathematical modeling, predictive analytics, performance measurement, and data science.

### 1\. Fundamental data terminology

| Term                 | Definition                                                         |
| -------------------- | ------------------------------------------------------------------ |
| Data                 | Collected facts, observations, or measurements.                    |
| Data Point           | An individual recorded observation or value.                       |
| Dataset              | A structured collection of related data.                           |
| Variable             | An attribute that can take different values.                       |
| Observation          | An individual recorded instance of an entity or occurrence.        |
| Population           | The entire group being studied.                                    |
| Sample               | A subset of the population used for analysis.                      |
| Sample Size (n)      | The number of observations in a sample.                            |
| Parameter            | A numerical characteristic of a population.                        |
| Statistic            | A numerical characteristic calculated from a sample.               |
| Metric               | A defined quantitative measurement used to evaluate something.     |
| Dimension            | An attribute used to categorize or group data.                     |
| Attribute            | A characteristic belonging to an entity.                           |
| Feature              | An input variable used in a statistical or machine learning model. |
| Target Variable      | The outcome a model attempts to predict.                           |
| Independent Variable | A variable used to explain or predict an outcome.                  |
| Dependent Variable   | The outcome being measured or explained.                           |
| Cohort               | A group sharing a defined characteristic or experience.            |
| Granularity          | The level of detail at which data is recorded.                     |

### 2\. Types of data

| Term            | Definition                                      | Example               |
| --------------- | ----------------------------------------------- | --------------------- |
| Qualitative     | Non-numerical characteristics                   | Country               |
| Quantitative    | Numerical measurements                          | Distance              |
| Nominal         | Categories without natural order                | Equipment brand       |
| Ordinal         | Categories with meaningful order                | Poor, good, excellent |
| Discrete        | Countable numerical values                      | Total wins            |
| Continuous      | Measurements within a continuous range          | Ball speed            |
| Binary          | Two possible values                             | True/false            |
| Interval        | Equal measurement intervals without a true zero | Fahrenheit            |
| Ratio           | Equal intervals with a meaningful zero          | Weight                |
| Time Series     | Observations recorded over time                 | Daily revenue         |
| Cross-Sectional | Multiple entities measured at a particular time | Player rankings       |
| Longitudinal    | Repeated measurements of the same entities      | Career performance    |

### 3\. Descriptive statistics

Descriptive statistics summarize and explain the characteristics of collected data.

| Term               | Definition                                                         |
| ------------------ | ------------------------------------------------------------------ |
| Mean               | Arithmetic average of all values.                                  |
| Median             | Middle value of an ordered dataset.                                |
| Mode               | Most frequently occurring value.                                   |
| Minimum            | Smallest observed value.                                           |
| Maximum            | Largest observed value.                                            |
| Range              | Difference between maximum and minimum.                            |
| Sum                | Total of all values.                                               |
| Count              | Number of observations.                                            |
| Frequency          | Number of occurrences of a value.                                  |
| Relative Frequency | Frequency divided by total observations.                           |
| Weighted Mean      | Average accounting for different observation weights.              |
| Geometric Mean     | Average based on the product of values, useful for growth factors. |
| Harmonic Mean      | Average useful for certain rates and ratios.                       |
| Trimmed Mean       | Average after removing specified extreme values.                   |
| Moving Average     | Average calculated across a moving observation window.             |
| Cumulative Sum     | Running total of observations.                                     |
| Cumulative Average | Average of all observations up to a given point.                   |

### Interactive statistical calculator

Enter comma-separated numerical values to calculate common descriptive statistics.

Dataset

Mean

### 71.00

Median

### 70.00

Mode

### 70

Sample size

### 7

Minimum

### 65

Maximum

### 78

Range

### 13.00

Sum

### 497.00

Population variance

### 15.14

Population std. deviation

### 3.89

Reset example

### 4\. Variability and dispersion

These measurements explain how consistent or spread out observations are.

| Term                          | Definition                                                                         |
| ----------------------------- | ---------------------------------------------------------------------------------- |
| Variance                      | Average squared deviation from the mean for a population.                          |
| Standard Deviation (SD)       | Square root of variance, expressed in the original measurement units.              |
| Deviation                     | Difference between a value and a reference value.                                  |
| Dispersion                    | Overall spread of observations.                                                    |
| Volatility                    | Degree of fluctuation over time.                                                   |
| Interquartile Range (IQR)     | Difference between the 75th and 25th percentiles.                                  |
| Coefficient of Variation (CV) | Standard deviation divided by mean, generally used with positive ratio-scale data. |
| Mean Absolute Deviation       | Average absolute distance from the mean.                                           |
| Median Absolute Deviation     | Median absolute distance from the median.                                          |
| Outlier                       | Observation unusually distant from other observations.                             |
| Standard Error (SE)           | Estimated variability of a sample statistic across repeated samples.               |
| Residual                      | Difference between an observed and predicted value.                                |
| Heteroscedasticity            | Unequal conditional error variance.                                                |
| Homoscedasticity              | Constant conditional error variance.                                               |

### Low vs. high standard deviation

Low SD — consistent

High SD — variable

### 5\. Percentiles, rankings and distributions

| Term                   | Definition                                                                                               |
| ---------------------- | -------------------------------------------------------------------------------------------------------- |
| Percentile             | Value at or below which a specified percentage of observations falls, subject to calculation convention. |
| Percentile Rank        | Relative position of a value within a distribution, expressed as a percentage.                           |
| Quartile               | One of the three boundaries dividing ordered data into four parts.                                       |
| Quintile               | Division of ordered data into five groups.                                                               |
| Decile                 | Division of ordered data into ten groups.                                                                |
| Quantile               | Boundary corresponding to a specified cumulative proportion.                                             |
| Rank                   | Ordered position within a group.                                                                         |
| Distribution           | Pattern describing how values or probabilities are spread.                                               |
| Normal Distribution    | Symmetrical, bell-shaped probability distribution.                                                       |
| Uniform Distribution   | Distribution with constant density or equally likely discrete outcomes.                                  |
| Binomial Distribution  | Distribution of successes across independent binary trials with constant probability.                    |
| Poisson Distribution   | Distribution commonly used to model event counts.                                                        |
| Skewness               | Measurement of distribution asymmetry.                                                                   |
| Kurtosis               | Standardized fourth moment reflecting tail heaviness.                                                    |
| Bimodal Distribution   | Distribution containing two distinct peaks.                                                              |
| Z-Score                | Number of standard deviations a value is from the mean.                                                  |
| Empirical Distribution | Distribution constructed from observed data.                                                             |

### Normal distribution and percentile positions

Each colored quartile contains 25% of the probability mass.

### 6\. Baselines and performance measurements

| Term                   | Definition                                                      |
| ---------------------- | --------------------------------------------------------------- |
| Baseline               | Reference measurement used for comparison.                      |
| Benchmark              | Standard against which performance is evaluated.                |
| Field Average          | Average performance of a defined competitive group.             |
| Historical Average     | Average calculated from previous periods.                       |
| Expected Value         | Probability-weighted average of possible outcomes.              |
| Actual Value           | Observed real-world outcome.                                    |
| Differential           | Difference between two measurements.                            |
| Delta                  | Change between two values.                                      |
| Performance Index      | Numerical measure of performance relative to a reference.       |
| Composite Score        | Score combining multiple measurements.                          |
| Rating                 | Numerical evaluation of an entity or characteristic.            |
| Ranking                | Relative ordering of entities.                                  |
| Ceiling                | Upper performance limit or projected upper outcome.             |
| Floor                  | Lower performance limit or projected lower outcome.             |
| Potential              | Estimated capacity for future performance.                      |
| Efficiency             | Output relative to resources or opportunities used.             |
| Conversion Rate        | Percentage of opportunities resulting in a defined success.     |
| Success Rate           | Proportion of attempts achieving a desired outcome.             |
| Consistency            | Degree to which performance remains stable.                     |
| Risk Score             | Numerical evaluation of potential adverse outcomes.             |
| Difficulty Score       | Numerical evaluation of task difficulty.                        |
| Reliability Score      | Defined measure of dependability or confidence in an output.    |
| Performance Adjustment | Modification accounting for external conditions or differences. |
| Strength of Field      | Measurement of the competitive quality of participants.         |
| Opportunity Cost       | Value of the best alternative forgone.                          |
| Marginal Gain          | Additional improvement resulting from an incremental change.    |

### 7\. Statistical relationships

| Term                 | Definition                                                        |
| -------------------- | ----------------------------------------------------------------- |
| Correlation          | Measurement of association between variables.                     |
| Causation            | Relationship in which one factor produces a change in another.    |
| Covariance           | Measurement of how two variables vary together.                   |
| Positive Correlation | Variables tend to increase together.                              |
| Negative Correlation | One variable tends to decrease as the other increases.            |
| Pearson Correlation  | Measurement of linear association.                                |
| Spearman Correlation | Rank-based measurement of monotonic association.                  |
| Kendall's Tau        | Rank association based on concordant and discordant pairs.        |
| Multicollinearity    | Strong linear relationships among predictor variables.            |
| Confounding Variable | Factor that distorts an estimated relationship between variables. |
| Interaction Effect   | When the effect of one variable depends on another.               |
| Autocorrelation      | Correlation between observations at different time lags.          |
| Partial Correlation  | Association between variables after controlling for others.       |
| Lagged Relationship  | Relationship between variables separated by a time interval.      |

Positive

r +0.95

None

r ≈ 0

Negative

r −0.95

Important: Correlation alone does not establish causation.

### 8\. Probability and uncertainty

| Term                      | Definition                                                                             |
| ------------------------- | -------------------------------------------------------------------------------------- |
| Probability               | Numerical likelihood of an outcome, ranging from 0 to 1.                               |
| Odds                      | Ratio of the probability of occurrence to non-occurrence.                              |
| Conditional Probability   | Probability of an event given another event has occurred.                              |
| Joint Probability         | Probability that multiple events occur together.                                       |
| Marginal Probability      | Probability of an event regardless of another variable's outcome.                      |
| Independent Events        | Events whose occurrence does not affect each other's probability.                      |
| Mutually Exclusive Events | Events that cannot occur simultaneously.                                               |
| Random Variable           | Numerical representation of a random outcome.                                          |
| Prior Probability         | Probability assigned before incorporating new evidence.                                |
| Posterior Probability     | Updated probability after incorporating evidence.                                      |
| Bayesian Inference        | Updating statistical beliefs using evidence and prior probabilities.                   |
| Confidence Interval       | Interval produced by a method with a specified long-run coverage rate for a parameter. |
| Prediction Interval       | Estimated interval for a future observation.                                           |
| Credible Interval         | Bayesian interval containing a specified posterior probability.                        |
| Margin of Error           | Amount added to and subtracted from an estimate under a specified interval method.     |
| Uncertainty               | Lack of complete knowledge about a value or outcome.                                   |
| Likelihood                | Function describing how well parameter values support observed data.                   |
| Monte Carlo Simulation    | Repeated random sampling to estimate possible outcomes.                                |

### 9\. Inferential statistics and hypothesis testing

Inferential statistics use sample observations to draw conclusions about a broader population.

| Term                        | Definition                                                                                                                     |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Statistical Inference       | Drawing conclusions about a population from sample data.                                                                       |
| Hypothesis                  | Testable statement about a population or relationship.                                                                         |
| Null Hypothesis (H₀)        | Reference hypothesis tested against the data.                                                                                  |
| Alternative Hypothesis (H₁) | Hypothesis competing with the null hypothesis.                                                                                 |
| P-Value                     | Probability, assuming the null hypothesis and test assumptions, of obtaining a test statistic at least as extreme as observed. |
| Significance Level (α)      | Prespecified threshold controlling Type I error.                                                                               |
| Statistical Significance    | Result meeting the defined significance criterion.                                                                             |
| Practical Significance      | Whether an observed effect is meaningfully large in practice.                                                                  |
| Effect Size                 | Measurement of the magnitude of a difference or relationship.                                                                  |
| Type I Error                | Rejecting a true null hypothesis.                                                                                              |
| Type II Error               | Failing to reject a false null hypothesis.                                                                                     |
| Statistical Power           | Probability of rejecting a false null hypothesis under a specified alternative.                                                |
| T-Test                      | Test commonly used to compare means.                                                                                           |
| Z-Test                      | Test based on a standard normal reference distribution.                                                                        |
| ANOVA                       | Analysis of variance used to test differences among group means.                                                               |
| Chi-Square Test             | Test commonly used for categorical associations or goodness of fit.                                                            |
| Bootstrap                   | Resampling observations with replacement to estimate uncertainty.                                                              |
| Permutation Test            | Test using rearrangements of data under appropriate exchangeability assumptions.                                               |
| Central Limit Theorem       | Under suitable conditions, standardized sample sums or means approach a normal distribution.                                   |

### 10\. Types of data analysis

### 01

Descriptive Analytics

What happened?

Summarizes historical results.

### 02

Diagnostic Analytics

Why did it happen?

Investigates relationships and potential causes.

### 03

Predictive Analytics

What is likely to happen?

Estimates future outcomes.

### 04

Prescriptive Analytics

What should we do?

Evaluates actions and optimizes decisions.

### 05

Cognitive Analytics

What can a system learn and reason about?

Uses AI to interpret complex information.

| Analytical Method               | Definition                                               |
| ------------------------------- | -------------------------------------------------------- |
| Exploratory Data Analysis (EDA) | Investigating data to discover patterns and anomalies.   |
| Confirmatory Data Analysis      | Testing predefined hypotheses.                           |
| Univariate Analysis             | Analysis of one variable.                                |
| Bivariate Analysis              | Analysis of two variables.                               |
| Multivariate Analysis           | Simultaneous analysis of multiple variables.             |
| Comparative Analysis            | Evaluating differences between entities or groups.       |
| Trend Analysis                  | Identifying directional changes over time.               |
| Cohort Analysis                 | Comparing defined groups across periods or outcomes.     |
| Segmentation Analysis           | Dividing observations into meaningful groups.            |
| Sensitivity Analysis            | Measuring how input changes affect outputs.              |
| Scenario Analysis               | Evaluating outcomes under different assumptions.         |
| Root Cause Analysis             | Investigating underlying causes of an outcome.           |
| Gap Analysis                    | Comparing current performance with desired performance.  |
| Variance Analysis               | Comparing actual results against expected results.       |
| Spatial Analysis                | Evaluating geographic or coordinate-based relationships. |
| Survival Analysis               | Modeling time until an event occurs.                     |
| Factor Analysis                 | Identifying underlying latent factors among variables.   |
| Cluster Analysis                | Grouping observations based on similarity.               |
| Longitudinal Analysis           | Evaluating changes in the same entities over time.       |
| Causal Analysis                 | Estimating cause-and-effect relationships.               |

### 11\. Regression and statistical modeling

| Term                   | Definition                                                                                           |
| ---------------------- | ---------------------------------------------------------------------------------------------------- |
| Statistical Model      | Mathematical representation of a data-generating process or relationship.                            |
| Regression             | Modeling the relationship between an outcome and predictor variables.                                |
| Linear Regression      | Modeling an outcome as a linear function of parameters.                                              |
| Multiple Regression    | Regression using multiple predictors.                                                                |
| Logistic Regression    | Modeling probabilities of categorical outcomes, commonly binary outcomes.                            |
| Polynomial Regression  | Regression using polynomial predictor terms.                                                         |
| Regression Coefficient | Parameter describing a predictor's relationship with the modeled outcome.                            |
| Intercept              | Predicted outcome when all predictors equal zero.                                                    |
| R-Squared (R²)         | Proportion of observed outcome variation explained by a fitted model, under the standard definition. |
| Adjusted R-Squared     | R² adjusted for predictor count and sample size.                                                     |
| Regularization         | Penalizing model complexity to improve generalization.                                               |
| Ridge Regression       | Regression using an L2 coefficient penalty.                                                          |
| Lasso Regression       | Regression using an L1 coefficient penalty.                                                          |
| Elastic Net            | Regression combining L1 and L2 penalties.                                                            |
| Hierarchical Model     | Model accounting for multiple levels of grouped data.                                                |
| Latent Variable        | Unobserved variable inferred from measured variables.                                                |
| Deterministic Model    | Model producing the same output for identical inputs.                                                |
| Stochastic Model       | Model incorporating randomness.                                                                      |
| Ensemble Model         | Combination of multiple models.                                                                      |

### Linear regression example

\\hat{y}=\\beta_0+\\beta_1xBlue points represent observations. The green line represents predicted values.

### 12\. Predictive analytics and machine learning

| Term                   | Definition                                                                      |
| ---------------------- | ------------------------------------------------------------------------------- |
| Prediction             | Estimated unknown or future outcome.                                            |
| Forecast               | Prediction specifically concerning future conditions.                           |
| Projection             | Estimated future outcome under defined assumptions.                             |
| Classification         | Predicting categorical outcomes.                                                |
| Supervised Learning    | Learning from labeled training observations.                                    |
| Unsupervised Learning  | Discovering patterns without labeled outcomes.                                  |
| Reinforcement Learning | Learning actions through rewards and penalties.                                 |
| Feature Engineering    | Creating or transforming model input variables.                                 |
| Feature Selection      | Choosing relevant input variables.                                              |
| Feature Importance     | Estimated contribution of a feature to model behavior or performance.           |
| Hyperparameter         | Model configuration set outside ordinary parameter fitting.                     |
| Training Dataset       | Data used to fit model parameters.                                              |
| Validation Dataset     | Data used to tune and select models.                                            |
| Test Dataset           | Data reserved for final model evaluation.                                       |
| Holdout Dataset        | Data excluded from specified model development activities.                      |
| Overfitting            | Learning sample-specific patterns that generalize poorly.                       |
| Underfitting           | Failing to capture meaningful underlying patterns.                              |
| Generalization         | Ability to perform on previously unseen data.                                   |
| Cross-Validation       | Evaluating models across multiple data partitions.                              |
| Backtesting            | Evaluating a method against historical outcomes.                                |
| Calibration            | Agreement between predicted probabilities and observed frequencies.             |
| Data Leakage           | Use of information that would not legitimately be available at prediction time. |
| Concept Drift          | Change in the relationship between inputs and outcomes over time.               |
| Data Drift             | Change in the distribution of input data.                                       |
| Model Explainability   | Ability to understand how a model produces its outputs.                         |

### 13\. Model evaluation metrics

| Metric           | Definition                                                                                 |
| ---------------- | ------------------------------------------------------------------------------------------ |
| MAE              | Mean Absolute Error — average absolute prediction error.                                   |
| MSE              | Mean Squared Error — average squared prediction error.                                     |
| RMSE             | Root Mean Squared Error — square root of MSE.                                              |
| MAPE             | Mean Absolute Percentage Error — average absolute percentage error, problematic near zero. |
| Bias             | Systematic tendency toward overestimation or underestimation.                              |
| Accuracy         | Proportion of correct classifications.                                                     |
| Precision        | Proportion of predicted positives that are actually positive.                              |
| Recall           | Proportion of actual positives correctly identified.                                       |
| Specificity      | Proportion of actual negatives correctly identified.                                       |
| F1 Score         | Harmonic mean of precision and recall.                                                     |
| ROC Curve        | True-positive rate plotted against false-positive rate across thresholds.                  |
| AUC              | Area under a specified evaluation curve, commonly ROC.                                     |
| Log Loss         | Evaluation of predicted probabilities that penalizes incorrect confident predictions.      |
| Brier Score      | Mean squared error of predicted binary-event probabilities.                                |
| Coverage Rate    | Proportion of observations contained within specified prediction intervals.                |
| Lift             | Improvement over a defined baseline or reference model.                                    |
| Confusion Matrix | Table comparing predicted and actual classifications.                                      |

### Confusion matrix calculator

True positive

False positive

False negative

True negative

Accuracy

### 92.3%

Precision

### 90.0%

Recall

### 94.7%

Specificity

### 90.0%

F1 Score

### 92.3%

Error Rate

### 7.7%

### 14\. Time series and forecasting

| Term                   | Definition                                                                                         |
| ---------------------- | -------------------------------------------------------------------------------------------------- |
| Trend                  | Long-term directional movement.                                                                    |
| Seasonality            | Repeating patterns at regular intervals.                                                           |
| Cyclicality            | Recurring fluctuations without necessarily fixed periods.                                          |
| Stationarity           | Statistical properties remaining stable over time.                                                 |
| Rolling Window         | Moving subset of sequential observations.                                                          |
| Rolling Average        | Mean calculated within a moving window.                                                            |
| Lag                    | Value from an earlier time period.                                                                 |
| Lead                   | Value from a later time period.                                                                    |
| Momentum               | Defined measure of recent directional performance or change.                                       |
| Rate of Change         | Change relative to a reference value or time interval.                                             |
| Growth Rate            | Relative increase or decrease over a period.                                                       |
| CAGR                   | Compound Annual Growth Rate.                                                                       |
| Exponential Smoothing  | Forecasting method assigning greater weight to recent observations.                                |
| ARIMA                  | Autoregressive Integrated Moving Average forecasting model.                                        |
| Forecast Horizon       | Future period covered by a forecast.                                                               |
| Change Point           | Location where the statistical behavior of a series changes.                                       |
| Regression to the Mean | Tendency for extreme observations to be followed by less extreme ones under imperfect correlation. |

### Trend and rolling average

Illustrative data. Rolling averages smooth short-term fluctuations to reveal underlying trends.

### 15\. Data transformation and preparation

| Term                     | Definition                                                                                   |
| ------------------------ | -------------------------------------------------------------------------------------------- |
| Normalization            | Rescaling data to a defined range or reference scale.                                        |
| Standardization          | Transforming values to a common scale, often zero mean and unit variance.                    |
| Aggregation              | Combining observations into summary measurements.                                            |
| Disaggregation           | Separating summarized data into smaller components where supported.                          |
| Binning                  | Grouping numerical values into intervals.                                                    |
| Encoding                 | Converting information into a machine-readable representation.                               |
| One-Hot Encoding         | Representing categories through binary indicator variables.                                  |
| Imputation               | Estimating missing values.                                                                   |
| Deduplication            | Identifying and removing redundant records.                                                  |
| Winsorization            | Capping extreme values at specified thresholds.                                              |
| Log Transformation       | Applying a logarithm to reduce scale differences or skewness.                                |
| Dimensionality Reduction | Reducing the number of variables while retaining useful information.                         |
| PCA                      | Principal Component Analysis — transforming correlated variables into orthogonal components. |
| Weighting                | Assigning different levels of influence to observations or variables.                        |
| Resampling               | Creating new samples or changing the sampling structure.                                     |
| Interpolation            | Estimating values within the observed range.                                                 |
| Extrapolation            | Estimating values beyond the observed range.                                                 |
| Data Enrichment          | Adding relevant information to existing records.                                             |

### 16\. Data quality and validation

| Term              | Definition                                                                        |
| ----------------- | --------------------------------------------------------------------------------- |
| Accuracy          | Degree to which data represents the true value.                                   |
| Completeness      | Extent to which required data is present.                                         |
| Validity          | Compliance with defined formats, constraints, and rules.                          |
| Integrity         | Correctness and preservation of data relationships and constraints.               |
| Consistency       | Agreement across records, systems, or periods.                                    |
| Uniqueness        | Absence of unintended duplicate records.                                          |
| Timeliness        | Whether data is sufficiently current for its purpose.                             |
| Coverage          | Proportion of the intended population or observations captured.                   |
| Missingness       | Extent and pattern of unavailable values.                                         |
| Sampling Bias     | Systematic distortion caused by the sampling process.                             |
| Selection Bias    | Distortion resulting from how observations are selected.                          |
| Survivorship Bias | Distortion caused by excluding entities that did not survive a selection process. |
| Measurement Error | Difference between a measured and true value.                                     |
| Reproducibility   | Ability to obtain consistent results using the same data and methods.             |
| Data Provenance   | Origin and history of data.                                                       |
| Data Lineage      | Record of how data moves and transforms across systems.                           |
| Reconciliation    | Comparing sources to identify and resolve discrepancies.                          |
| Validation        | Checking whether data or outputs satisfy defined requirements.                    |
| Verification      | Checking correctness against specifications or supporting evidence.               |

### 17\. Business and operational analytics

| Term              | Definition                                                  |
| ----------------- | ----------------------------------------------------------- |
| KPI               | Key Performance Indicator tied to an important objective.   |
| ROI               | Return on Investment.                                       |
| ROAS              | Return on Advertising Spend.                                |
| CAC               | Customer Acquisition Cost.                                  |
| LTV               | Estimated Customer Lifetime Value.                          |
| MRR               | Monthly Recurring Revenue.                                  |
| ARR               | Annual Recurring Revenue.                                   |
| Churn Rate        | Proportion of customers or revenue lost during a period.    |
| Retention Rate    | Proportion of customers retained over a period.             |
| Funnel Analysis   | Measurement of progression through sequential stages.       |
| Attribution       | Assigning credit for outcomes to contributing factors.      |
| A/B Testing       | Controlled comparison of two alternatives.                  |
| Uplift            | Incremental improvement relative to a comparison condition. |
| Unit Economics    | Revenue and cost measurements per defined business unit.    |
| Leading Indicator | Measurement intended to anticipate future outcomes.         |
| Lagging Indicator | Measurement reflecting outcomes that have already occurred. |

### Essential statistical formula reference

| Measurement              | Formula |
| ------------------------ | ------- |
| Arithmetic Mean          |         |
| Weighted Mean            |         |
| Range                    |         |
| Population Variance      |         |
| Sample Variance          |         |
| Standard Deviation       |         |
| Z-Score                  |         |
| Interquartile Range      |         |
| Coefficient of Variation |         |
| Percentage Change        |         |
| Conversion Rate          |         |
| Expected Value           |         |
| Min-Max Normalization    |         |
| Mean Absolute Error      |         |
| RMSE                     |         |
| CAGR                     |         |
| Conditional Probability  |         |

### Understanding the measurement hierarchy

One of the most important distinctions when developing analytical systems is the difference between data, statistics, metrics, scores, ratings, rankings, and models.

Raw Data

Individual shot distances

Statistics

Average distance: 295 yards

Metrics

Driving distance differential: +12 yards

Scores

Driving performance score: 87/100

Ratings

Composite player ability: 91/100

Rankings

Relative player position: 8th

Predictive Models

Projected future performance

Decision Analytics

Recommended strategy

This is an illustrative analytical pipeline rather than a mandatory sequence. Models can also operate directly on raw data or engineered features.

### Recommended metric dictionary structure

When developing your own analytical systems, every custom statistic, metric, rating, and model output should have a documented definition.

| Documentation Field | Purpose                                  |
| ------------------- | ---------------------------------------- |
| Metric ID           | Unique identifier                        |
| Metric Name         | Human-readable name                      |
| Category            | Statistical or analytical classification |
| Definition          | What the metric measures                 |
| Objective           | Why the metric exists                    |
| Formula             | Exact calculation                        |
| Input Variables     | Required measurements                    |
| Output Type         | Integer, decimal, probability, etc.      |
| Measurement Unit    | Yards, seconds, percentage, points, etc. |
| Output Range        | Permitted minimum and maximum            |
| Granularity         | Observation, entity, event, period, etc. |
| Baseline            | Reference measurement                    |
| Sample Threshold    | Minimum required observations            |
| Directionality      | Whether higher or lower is better        |
| Weight              | Contribution to composite measurements   |
| Exclusion Rules     | Observations excluded from calculation   |
| Null Handling       | Treatment of missing values              |
| Data Source         | Origin of inputs                         |
| Validation Method   | How correctness is evaluated             |
| Update Frequency    | Calculation schedule                     |
| Version             | Formula or methodology version           |

### Reference resources

* [NIST Engineering Statistics Handbook](https://www.itl.nist.gov/div898/handbook/?utm_source=chatgpt.com)

* [Penn State Online Statistics Education](https://online.stat.psu.edu/statprogram/?utm_source=chatgpt.com)

* [OpenStax Introductory Statistics](https://openstax.org/details/books/introductory-statistics-2e?utm_source=chatgpt.com)

* [Scikit-learn Model Evaluation Documentation](https://scikit-learn.org/stable/modules/model_evaluation.html?utm_source=chatgpt.com)

* [Forecasting: Principles and Practice](https://otexts.com/fpp3/?utm_source=chatgpt.com)

### Implementation Notes

| Area                       | Recommendation                                                                                            |
| -------------------------- | --------------------------------------------------------------------------------------------------------- |
| Assumptions                | Definitions are general-purpose rather than tied to a specific industry.                                  |
| Risks                      | Inconsistent baselines, biased samples, undefined denominators, and confusing correlation with causation. |
| Next Steps                 | Build a searchable statistical dictionary, formula register, baseline register, and model catalog.        |
| Alternatives               | Organize terminology by mathematical discipline, analytical use case, or measurement hierarchy.           |
| Performance Considerations | Precompute frequently used aggregations and maintain reusable statistical baselines.                      |
| Maintenance Considerations | Version formulas, document methodology changes, and retain historical calculation results.                |
