# Evidence and Statistics

Most manuscript problems are evidence problems wearing prose clothes. This reference covers claim-evidence alignment, the statistics a reviewer will check, and the reporting practices that make a result reproducible.

## The claim-evidence map

Before writing, list each claim and its support.

| Claim type | Required support | Common error |
|---|---|---|
| Descriptive | Data, measurement, citation | Vague quantifier ("many", "most") without a denominator |
| Associational | Design with a comparison, effect size, uncertainty | Causal language on observational data |
| Causal | Randomized or quasi-experimental design, identification strategy, robustness | Confounders unaddressed |
| Mechanistic | Experiment isolating the mechanism, or a formally stated model | Correlation presented as mechanism |
| Generalization | Representative sample, external validation | One site or one population extended to all |
| Novelty | Prior-work comparison | "First" without a search |

If a claim has no row, it has no support.

## What a reviewer checks

### Design

- Is the question answerable with this design?
- Is there a control or comparison group? Is it fair?
- Are participants or samples assigned in a way that supports the claim?
- Are inclusion and exclusion criteria pre-specified?
- Is the study registered? Are deviations reported?
- Are confounders measured and handled?

### Sample

- How was the sample size determined? Power analysis, precision, or convenience?
- Who was excluded, and why?
- What is the attrition, and is it differential?
- Is the sample representative of the population the paper claims?
- Are subgroups pre-specified or exploratory?

### Measurement

- Are instruments validated for this population and context?
- Are measurements blinded where bias is possible?
- Is inter-rater reliability reported for coded data?
- Are outcomes defined before analysis or chosen after seeing the data?
- Are there floor or ceiling effects?

### Analysis

- Do the tests match the data type and design?
- Are assumptions checked and reported?
- Is the unit of analysis correct (participant, session, cluster)?
- Are multiple comparisons corrected, or are the analyses labeled exploratory?
- Is missing data handled with a stated method?
- Is the model specification reported in enough detail to reproduce?
- Are sensitivity analyses reported for key choices?

## Reporting statistics

### Effect size and uncertainty

Report the effect, its direction, and its uncertainty. A p-value alone does not tell the reader how large or how uncertain the effect is.

- Continuous outcomes: mean difference or standardized effect with a confidence interval.
- Binary outcomes: risk ratio, odds ratio, or risk difference with an interval.
- Time-to-event: hazard ratio with an interval and the number at risk.
- Correlation: coefficient with an interval and a scatterplot.

State the confidence level (usually 95%) and what the interval means in plain language.

### P-values

- A p-value is the probability of data at least as extreme under the null model. It is not the probability that the null is true.
- Report exact p-values unless the venue requires thresholds; do not report `p = 0.000`.
- Do not describe `p = 0.06` as "a trend" unless the analysis plan defined it.
- Do not use significance as a binary gate for interpretation. Discuss the estimate and its uncertainty.
- Correct for multiple testing or label the analyses exploratory.

### Descriptive statistics

- Report n, mean and SD, or median and IQR, depending on distribution.
- State the denominator for every percentage.
- Report missingness.
- Keep precision consistent with the measurement.
- Do not report more decimal places than the instrument supports.

### Modeling

- State the model family, link function, and covariates.
- Report how continuous variables were modeled (linear, spline, categorical).
- Report the reference category for categorical variables.
- Report convergence issues and how they were handled.
- Report the software and version.

## Reproducibility

A result is reproducible when another team can repeat the analysis from the reported materials.

Include:

- Data availability: repository, accession, access conditions, or a justified restriction.
- Code availability: repository, version, license, and how to run it.
- Environment: language, packages, versions, and container if used.
- Parameters: hyperparameters, seeds, thresholds, and preprocessing steps.
- Protocol: registration number, deviations, and amendments.
- Materials: instruments, reagents, stimuli, and survey instruments in supplement.

Do not say "data available upon request" unless the restriction is real and explained. Reviewers increasingly treat that phrase as missing data.

## Figures that carry evidence

- Show distributions, not only means. A bar chart of means can hide bimodality and outliers.
- Show individual points when n is small.
- Show uncertainty and define it.
- Do not truncate axes to exaggerate differences; if you must, mark the break.
- Use consistent scales across panels that are meant to be compared.
- Avoid dual axes unless the relationship is the point and is labeled clearly.
- Make the figure readable in grayscale and for color-vision deficiencies.
- Put the sample size in the caption.

## Common statistical failure modes

- **P-hacking** - trying analyses until one is significant. Pre-specify or label exploratory.
- **HARKing** - hypothesizing after results are known. Report the analysis plan and deviations.
- **Garden of forking paths** - many defensible choices, one reported. Report sensitivity.
- **Simpson's paradox** - an aggregate trend reverses within groups. Check subgroups.
- **Regression to the mean** - extreme groups look better on retest. Use a control.
- **Survivorship bias** - only successful cases are observed. State the sampling frame.
- **Immortal time bias** - exposure requires survival. Align exposure and follow-up.
- **Pseudoreplication** - treating clustered observations as independent. Use the right unit.
- **Overfitting** - too many predictors for the sample. Pre-specify or validate.
- **Null misinterpretation** - absence of evidence is not evidence of absence; report the interval.

## Writing about statistics

- Report the result before the test: "The treatment group improved by 4.2 points (95% CI 1.1-7.3); the difference was consistent with the pre-specified model."
- Put the test statistic in parentheses or a table when the venue expects it.
- Define every abbreviation and symbol.
- Do not use "significant" as a synonym for "important". Use "statistically significant" when needed and discuss practical significance separately.
- Do not say "correlated" when you mean "associated" unless a correlation was computed.
- Do not say "proves" for any empirical result.

## Checklist

- [ ] Every claim has a support and a claim type.
- [ ] The design supports the causal language used.
- [ ] Sample size, exclusions, and attrition are reported.
- [ ] The primary outcome is distinguishable from exploratory outcomes.
- [ ] Effect sizes and intervals accompany significance tests.
- [ ] Assumptions and model specifications are reported.
- [ ] Missing data and multiple comparisons are handled.
- [ ] Data, code, and materials availability are stated honestly.
- [ ] Figures show distributions and uncertainty.
- [ ] No invented numbers and no overclaiming.
