# Association Between BMI and Systolic Blood Pressure

## 1. Introduction

Previous studies have identified body mass index (BMI) as an important
factor associated with hypertension and elevated blood pressure
([Chirinos et al. 2009](#ref-Chirinos2009); [Wu et al.
2017](#ref-BMI2017)).

This study investigates the association between BMI and systolic blood
pressure among adults using data from the National Health and Nutrition
Examination Survey (NHANES).

### Research Question

How is body mass index associated with systolic blood pressure among
adults after adjusting for age and gender?

### Research Objectives

- Describe the distributions of BMI and systolic blood pressure.
- Estimate the unadjusted association between BMI and systolic blood
  pressure.
- Examine whether this association persists after adjusting for age and
  gender.
- Assess model assumptions and quantify statistical uncertainty.

## 2. Data Source and Study Population

The data were obtained from the National Health and Nutrition
Examination Survey (NHANES), conducted by the National Center for Health
Statistics (NCHS).

This analysis uses the NHANESraw dataset from the NHANES R package,
which contains survey observations from the 2009–2012 cycles.

The analysis is restricted to adults aged 20 years or older. Each
observation represents an individual survey participant.

Data source: <https://www.cdc.gov/nchs/nhanes/>

### Variables of Interest

| Variable | Description                            | Role      |
|----------|----------------------------------------|-----------|
| BMI      | Body mass index (kg/m²)                | Exposure  |
| BPSysAve | Average systolic blood pressure (mmHg) | Outcome   |
| Age      | Age in years                           | Covariate |
| Gender   | Female or male                         | Covariate |

## 3. Data Preparation

### 3.1 Load the Data

``` r

library(NHANES)
library(dplyr)
library(ggplot2)

data("NHANESraw", package = "NHANES")

dim(NHANESraw)
```

    [1] 20293    79

The original dataset contains 20293 observations and 79 variables.

### 3.2 Study Population Selection

``` r

# Select adults and variables of interest
adult_data <- NHANESraw |>
  filter(Age >= 20) |>
  select(ID, Age, Gender, BMI, BPSysAve)

head(adult_data)
```

         ID Age Gender   BMI BPSysAve
    1 51624  34   male 32.22      113
    2 51628  60 female 42.39      150
    3 51629  26   male 32.61      104
    4 51630  49 female 30.57      112
    5 51633  80   male 26.04      139
    6 51635  80   male 27.62      121

``` r

dim(adult_data)
```

    [1] 11778     5

After restricting the study population to adults aged 20 years or older,
11778 participants remained.

### 3.3 Missing Data and Duplicate Observations

``` r

# Calculate missing counts and percentages
missing_summary <- data.frame(
  Variable = names(adult_data),
  Missing_Count = colSums(is.na(adult_data)),
  Missing_Percentage = round(
    colMeans(is.na(adult_data)) * 100, 2
  )
)

knitr::kable(missing_summary, row.names = FALSE)
```

| Variable | Missing_Count | Missing_Percentage |
|:---------|--------------:|-------------------:|
| ID       |             0 |               0.00 |
| Age      |             0 |               0.00 |
| Gender   |             0 |               0.00 |
| BMI      |           547 |               4.64 |
| BPSysAve |           926 |               7.86 |

Missing values were identified in BMI (4.64%) and average systolic blood
pressure (7.86%). No missing values were identified in age or gender.

``` r

# Check duplicate participant IDs
sum(duplicated(adult_data$ID))
```

    [1] 0

No duplicate participant IDs were identified.

### 3.4 Complete-Case Analysis

``` r

# Retain observations with complete information
analysis_data <- adult_data |>
  filter(complete.cases(Age, Gender, BMI, BPSysAve))

# Calculate the number of excluded participants
excluded <- nrow(adult_data) - nrow(analysis_data)

# Calculate the percentage of excluded participants
excluded_pct <- round(
  100 * excluded / nrow(adult_data), 2
)

nrow(analysis_data)
```

    [1] 10736

``` r

excluded
```

    [1] 1042

``` r

excluded_pct
```

    [1] 8.85

``` r

# Verify that no missing values remain
colSums(is.na(analysis_data))
```

          ID      Age   Gender      BMI BPSysAve
           0        0        0        0        0 

Complete-case analysis excluded 1042 participants (8.85%), resulting in
a final analytical sample of 10736 participants.

Although complete-case analysis provides a straightforward approach to
handling missing data, potential selection bias may arise if missingness
is systematically associated with participant characteristics or blood
pressure.

## 4. Exploratory Data Analysis

### 4.1 Descriptive Statistics

``` r

summary(analysis_data)
```

           ID             Age           Gender          BMI           BPSysAve
     Min.   :51624   Min.   :20.00   female:5455   Min.   :13.18   Min.   : 74.0
     1st Qu.:56616   1st Qu.:34.00   male  :5281   1st Qu.:24.20   1st Qu.:110.0
     Median :61490   Median :49.00                 Median :27.90   Median :120.0
     Mean   :61647   Mean   :49.13                 Mean   :28.98   Mean   :122.7
     3rd Qu.:66756   3rd Qu.:63.00                 3rd Qu.:32.40   3rd Qu.:132.0
     Max.   :71915   Max.   :80.00                 Max.   :84.87   Max.   :233.0  

``` r

# Summarize continuous variables
descriptive_stats <- analysis_data |>
  summarise(
    across(
      c(Age, BMI, BPSysAve),
      list(
        Mean = mean,
        SD = sd,
        Median = median,
        Min = min,
        Max = max
      )
    )
  )

knitr::kable(
  t(descriptive_stats),
  digits = 2,
  col.names = "Value"
)
```

|                 |  Value |
|:----------------|-------:|
| Age_Mean        |  49.13 |
| Age_SD          |  17.76 |
| Age_Median      |  49.00 |
| Age_Min         |  20.00 |
| Age_Max         |  80.00 |
| BMI_Mean        |  28.98 |
| BMI_SD          |   6.84 |
| BMI_Median      |  27.90 |
| BMI_Min         |  13.18 |
| BMI_Max         |  84.87 |
| BPSysAve_Mean   | 122.68 |
| BPSysAve_SD     |  18.42 |
| BPSysAve_Median | 120.00 |
| BPSysAve_Min    |  74.00 |
| BPSysAve_Max    | 233.00 |

The analytical sample consisted of 10,736 adults. The mean age was 49.13
years, the mean BMI was 28.98 kg/m², and the mean systolic blood
pressure was 122.7 mmHg.

``` r

# Summarize gender distribution
gender_summary <- analysis_data |>
  count(Gender) |>
  mutate(
    Percentage = round(n / sum(n) * 100, 2)
  )

knitr::kable(gender_summary)
```

| Gender |    n | Percentage |
|:-------|-----:|-----------:|
| female | 5455 |      50.81 |
| male   | 5281 |      49.19 |

The sample contained 5,455 female participants (50.81%) and 5,281 male
participants (49.19%), indicating a relatively balanced gender
distribution.

### 4.2 Distribution of BMI

``` r

ggplot(analysis_data, aes(x = BMI)) +
  geom_histogram(
    bins = 40,
    fill = "steelblue",
    color = "white"
  ) +
  labs(
    title = "Distribution of Body Mass Index",
    x = "BMI (kg/m²)",
    y = "Frequency"
  ) +
  theme_minimal()
```

![](bmi_blood_pressure_files/figure-html/unnamed-chunk-9-1.png)

Distribution of BMI among adult participants.

### 4.3 Distribution of Systolic Blood Pressure

``` r

ggplot(analysis_data, aes(x = BPSysAve)) +
  geom_histogram(
    bins = 40,
    fill = "steelblue",
    color = "white"
  ) +
  labs(
    title = "Distribution of Systolic Blood Pressure",
    x = "Systolic Blood Pressure (mmHg)",
    y = "Frequency"
  ) +
  theme_minimal()
```

![](bmi_blood_pressure_files/figure-html/unnamed-chunk-10-1.png)

Distribution of average systolic blood pressure.

### 4.4 Association Between BMI and Blood Pressure

``` r

ggplot(analysis_data, aes(x = BMI, y = BPSysAve)) +
  geom_point(
    alpha = 0.03,
    size = 0.8,
    color = "steelblue"
  ) +
  geom_smooth(
    method = "lm",
    formula = y ~ x,
    color = "darkblue",
    se = TRUE
  ) +
  labs(
    title = "Association Between BMI and Systolic Blood Pressure",
    x = "BMI (kg/m²)",
    y = "Systolic Blood Pressure (mmHg)"
  ) +
  theme_minimal()
```

![](bmi_blood_pressure_files/figure-html/unnamed-chunk-11-1.png)

## 5. Statistical Analysis

### 5.1 Simple Linear Regression

A simple linear regression model was fitted to examine the unadjusted
association between BMI and systolic blood pressure.

The model is specified as:

``` math
SBP_i = \beta_0 + \beta_1 BMI_i + \epsilon_i
```

where $`\beta_1`$ represents the expected difference in systolic blood
pressure associated with a one-unit increase in BMI.

The null and alternative hypotheses are:

``` math
H_0: \beta_1 = 0
```

``` math
H_A: \beta_1 \neq 0
```

A significance level of 0.05 was used.

``` r

# Fit the unadjusted regression model
model_simple <- lm(
  BPSysAve ~ BMI,
  data = analysis_data
)

summary(model_simple)
```

    Call:
    lm(formula = BPSysAve ~ BMI, data = analysis_data)

    Residuals:
        Min      1Q  Median      3Q     Max
    -48.740 -12.479  -2.899   9.260 109.915

    Coefficients:
                 Estimate Std. Error t value Pr(>|t|)
    (Intercept) 114.36691    0.76896   148.7   <2e-16 ***
    BMI           0.28677    0.02583    11.1   <2e-16 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    Residual standard error: 18.31 on 10734 degrees of freedom
    Multiple R-squared:  0.01136,   Adjusted R-squared:  0.01126
    F-statistic: 123.3 on 1 and 10734 DF,  p-value: < 2.2e-16

``` r

# Calculate 95% confidence intervals
confint(model_simple, level = 0.95)
```

                      2.5 %      97.5 %
    (Intercept) 112.8596087 115.8742165
    BMI           0.2361403   0.3373901

### 5.2 Multiple Linear Regression

A multiple linear regression model was fitted to examine the association
between BMI and systolic blood pressure after adjusting for age and
gender.

The model is specified as:

``` math
SBP_i = \beta_0 + \beta_1 BMI_i +
\beta_2 Age_i + \beta_3 Male_i + \epsilon_i
```

Female participants were used as the reference group.

``` r

# Set female as the reference category
analysis_data$Gender <- relevel(
  factor(analysis_data$Gender),
  ref = "female"
)

# Fit the adjusted regression model
model_adjusted <- lm(
  BPSysAve ~ BMI + Age + Gender,
  data = analysis_data
)

summary(model_adjusted)
```

    Call:
    lm(formula = BPSysAve ~ BMI + Age + Gender, data = analysis_data)

    Residuals:
        Min      1Q  Median      3Q     Max
    -57.525 -10.242  -1.459   8.190 102.000

    Coefficients:
                Estimate Std. Error t value Pr(>|t|)
    (Intercept) 91.55762    0.82293  111.26   <2e-16 ***
    BMI          0.24939    0.02320   10.75   <2e-16 ***
    Age          0.44484    0.00892   49.87   <2e-16 ***
    Gendermale   4.14144    0.31712   13.06   <2e-16 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    Residual standard error: 16.39 on 10732 degrees of freedom
    Multiple R-squared:  0.2079,    Adjusted R-squared:  0.2077
    F-statistic: 938.9 on 3 and 10732 DF,  p-value: < 2.2e-16

``` r

# Calculate 95% confidence intervals
confint(model_adjusted, level = 0.95)
```

                     2.5 %     97.5 %
    (Intercept) 89.9445293 93.1707077
    BMI          0.2039216  0.2948654
    Age          0.4273586  0.4623269
    Gendermale   3.5198174  4.7630643

### 5.3 Model Comparison

The BMI coefficients from the unadjusted and adjusted models were
compared to assess how adjustment for age and gender influenced the
estimated association.

``` r

# Compare the estimated BMI coefficients
model_comparison <- data.frame(
  Model = c("Unadjusted", "Adjusted"),
  BMI_Coefficient = c(
    coef(model_simple)["BMI"],
    coef(model_adjusted)["BMI"]
  ),
  CI_Lower = c(
    confint(model_simple)["BMI", 1],
    confint(model_adjusted)["BMI", 1]
  ),
  CI_Upper = c(
    confint(model_simple)["BMI", 2],
    confint(model_adjusted)["BMI", 2]
  ),
  P_Value = c(
    summary(model_simple)$coefficients["BMI", 4],
    summary(model_adjusted)$coefficients["BMI", 4]
  ),
  R_Squared = c(
    summary(model_simple)$r.squared,
    summary(model_adjusted)$r.squared
  ),
  Adjusted_R_Squared = c(
    summary(model_simple)$adj.r.squared,
    summary(model_adjusted)$adj.r.squared
  )
)

knitr::kable(
  model_comparison,
  digits = 4,
  caption = "Comparison of unadjusted and adjusted regression models."
)
```

| Model | BMI_Coefficient | CI_Lower | CI_Upper | P_Value | R_Squared | Adjusted_R_Squared |
|:---|---:|---:|---:|---:|---:|---:|
| Unadjusted | 0.2868 | 0.2361 | 0.3374 | 0 | 0.0114 | 0.0113 |
| Adjusted | 0.2494 | 0.2039 | 0.2949 | 0 | 0.2079 | 0.2077 |

Comparison of unadjusted and adjusted regression models. {.table
.caption-top}

#### Interpretation of Results

In the unadjusted model, a one-unit increase in BMI was associated with
a 0.287 mmHg higher systolic blood pressure (95% CI: 0.236–0.337, p \<
0.001).

After adjusting for age and gender, the estimated BMI coefficient
decreased to 0.249 mmHg per unit increase in BMI (95% CI: 0.204–0.295, p
\< 0.001).

The adjusted estimate was approximately 13.0% lower than the unadjusted
estimate. However, the positive association remained statistically
significant after adjustment.

Age and male gender were also positively associated with systolic blood
pressure in the multivariable model.

The R-squared increased from 0.0114 in the unadjusted model to 0.2079 in
the adjusted model, indicating that age and gender substantially
improved the explanatory power of the model.

Despite the statistically significant association, BMI alone explained
only a small proportion of the variation in systolic blood pressure.
This highlights the distinction between statistical significance and
predictive performance.

## 6. Model Diagnostics

Diagnostic plots were used to assess the assumptions of the multiple
linear regression model, including linearity, constant error variance,
residual normality, and potentially influential observations.

``` r

# Display diagnostic plots
par(mfrow = c(2, 2))

plot(model_adjusted)

par(mfrow = c(1, 1))
```

![](bmi_blood_pressure_files/figure-html/fig-model-diagnostics-1.png)

Figure 1: Diagnostic plots for the adjusted linear regression model.

#### Interpretation of Diagnostic Plots

The residuals versus fitted values plot showed no substantial systematic
curvature, suggesting that the linear specification was broadly
reasonable. However, the spread of residuals increased with fitted
values.

The normal Q-Q plot showed departures from normality, particularly in
the upper tail of the residual distribution.

The scale-location plot indicated nonconstant error variance, providing
evidence of potential heteroscedasticity.

The residuals versus leverage plot showed that most observations had
relatively low leverage, although several observations had large
standardized residuals or higher leverage.

Given the evidence of heteroscedasticity, robust standard errors were
used as a sensitivity analysis to evaluate the reliability of
statistical inference.

### 6.1 Heteroscedasticity-Robust Standard Errors

To account for potential heteroscedasticity, HC3 robust standard errors
were calculated for the adjusted linear regression model.

``` r

library(sandwich)
library(lmtest)

# Calculate heteroscedasticity-robust standard errors
robust_vcov <- vcovHC(
  model_adjusted,
  type = "HC3"
)

coeftest(
  model_adjusted,
  vcov. = robust_vcov
)
```

    t test of coefficients:

                  Estimate Std. Error t value  Pr(>|t|)
    (Intercept) 91.5576185  0.7732495 118.406 < 2.2e-16 ***
    BMI          0.2493935  0.0244066  10.218 < 2.2e-16 ***
    Age          0.4448427  0.0094185  47.231 < 2.2e-16 ***
    Gendermale   4.1414409  0.3176231  13.039 < 2.2e-16 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

``` r

# Calculate robust 95% confidence intervals
coefci(
  model_adjusted,
  vcov. = robust_vcov,
  level = 0.95
)
```

                     2.5 %     97.5 %
    (Intercept) 90.0419063 93.0733307
    BMI          0.2015520  0.2972349
    Age          0.4263808  0.4633047
    Gendermale   3.5188407  4.7640410

The HC3 robust standard error for the BMI coefficient increased from
0.0232 to 0.0244, resulting in a slightly wider confidence interval.

The estimated BMI coefficient remained unchanged at 0.2494, with a
robust 95% confidence interval of 0.2016 to 0.2972 (p \< 0.001).

These results suggest that the positive association between BMI and
systolic blood pressure remains statistically significant after
accounting for potential heteroscedasticity through robust standard
errors.

## 7. Nonlinearity Assessment

A quadratic regression model was fitted to investigate whether the
association between BMI and systolic blood pressure deviated from a
linear relationship.

BMI was centered at its sample mean before constructing the quadratic
term to reduce potential multicollinearity between the linear and
quadratic terms.

``` r

# Center BMI
analysis_data <- analysis_data |>
  mutate(
    BMI_centered = BMI - mean(BMI)
  )

# Fit the quadratic regression model
model_quadratic <- lm(
  BPSysAve ~ BMI_centered +
    I(BMI_centered^2) + Age + Gender,
  data = analysis_data
)

summary(model_quadratic)
```

    Call:
    lm(formula = BPSysAve ~ BMI_centered + I(BMI_centered^2) + Age +
        Gender, data = analysis_data)

    Residuals:
        Min      1Q  Median      3Q     Max
    -57.551 -10.240  -1.453   8.188 101.961

    Coefficients:
                        Estimate Std. Error t value Pr(>|t|)
    (Intercept)       98.8293242  0.5082931 194.434   <2e-16 ***
    BMI_centered       0.2545611  0.0277181   9.184   <2e-16 ***
    I(BMI_centered^2) -0.0005838  0.0017138  -0.341    0.733
    Age                0.4445633  0.0089576  49.630   <2e-16 ***
    Gendermale         4.1333819  0.3180191  12.997   <2e-16 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    Residual standard error: 16.39 on 10731 degrees of freedom
    Multiple R-squared:  0.2079,    Adjusted R-squared:  0.2076
    F-statistic: 704.2 on 4 and 10731 DF,  p-value: < 2.2e-16

Given the evidence of heteroscedasticity, HC3 robust standard errors
were used to evaluate the statistical significance of the quadratic
term.

``` r

# Test the quadratic model using robust standard errors
coeftest(
  model_quadratic,
  vcov. = vcovHC(model_quadratic, type = "HC3")
)
```

    t test of coefficients:

                         Estimate  Std. Error  t value Pr(>|t|)
    (Intercept)       98.82932416  0.46462878 212.7060   <2e-16 ***
    BMI_centered       0.25456109  0.02899725   8.7788   <2e-16 ***
    I(BMI_centered^2) -0.00058383  0.00172204  -0.3390   0.7346
    Age                0.44456331  0.00950212  46.7857   <2e-16 ***
    Gendermale         4.13338193  0.31903500  12.9559   <2e-16 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

### 7.1 Model Comparison

``` r

# Compare model fit
nonlinear_comparison <- data.frame(
  Model = c("Linear", "Quadratic"),
  R_Squared = c(
    summary(model_adjusted)$r.squared,
    summary(model_quadratic)$r.squared
  ),
  Adjusted_R_Squared = c(
    summary(model_adjusted)$adj.r.squared,
    summary(model_quadratic)$adj.r.squared
  )
)

knitr::kable(nonlinear_comparison, digits = 4)
```

| Model     | R_Squared | Adjusted_R_Squared |
|:----------|----------:|-------------------:|
| Linear    |    0.2079 |             0.2077 |
| Quadratic |    0.2079 |             0.2076 |

#### Interpretation of Model Comparison

The quadratic BMI term was not statistically significant under
conventional OLS inference (p = 0.733).

Both models had approximately the same R-squared (0.2079), while the
adjusted R-squared decreased slightly from 0.2077 to 0.2076 after
including the quadratic term.

These results provide little evidence that the quadratic specification
improves model fit. Therefore, the multiple linear regression model was
retained as the primary model because of its simplicity and
interpretability.

## 8. Discussion

This study investigated the association between BMI and systolic blood
pressure among 10,736 adult participants from the NHANES dataset.

Both the unadjusted and adjusted regression models identified a
statistically significant positive association between BMI and systolic
blood pressure.

After adjusting for age and gender, a one-unit increase in BMI was
associated with a 0.249 mmHg higher systolic blood pressure (robust 95%
CI: 0.202–0.297, p \< 0.001).

The estimated BMI coefficient decreased by approximately 13% after
adjustment, suggesting that age and gender influenced the estimated
association.

Although BMI was statistically significant, it explained only
approximately 1.14% of the variation in systolic blood pressure in the
unadjusted model. Including age and gender increased the explained
variation to approximately 20.79%.

This finding highlights the distinction between statistical significance
and explanatory power. Blood pressure is influenced by multiple factors,
and BMI alone does not fully explain its variability.

Diagnostic plots indicated potential heteroscedasticity and departures
from residual normality. However, the positive association remained
statistically significant when HC3 robust standard errors were applied.

Furthermore, the quadratic model provided little improvement in model
fit, supporting the use of the simpler linear specification for this
analysis.

### 8.1 Limitations

Several limitations should be considered when interpreting these
findings.

First, this study used cross-sectional observational data. Therefore,
the estimated associations cannot be interpreted as causal
relationships.

Second, the regression models adjusted only for age and gender. Other
potentially relevant factors, including physical activity, smoking,
medication use, diet, and socioeconomic characteristics, were not
included. Residual confounding may therefore remain.

Third, complete-case analysis excluded 8.85% of eligible participants.
If missingness was systematically related to participant characteristics
or blood pressure, selection bias may have affected the results.

Fourth, the analysis did not incorporate NHANES survey weights, sampling
strata, or clustering. Consequently, the findings should be interpreted
as associations within the analytical sample rather than nationally
representative population estimates.

Finally, although robust standard errors accounted for potential
heteroscedasticity, they do not correct model misspecification, omitted
variable bias, or dependence introduced by the complex survey design.

### 8.2 Future Directions

Future analyses could incorporate additional relevant covariates and
apply survey-weighted regression methods to account for the NHANES
sampling design.

More flexible approaches, such as regression splines, could also be
considered to investigate possible nonlinear relationships beyond a
quadratic specification.

## 9. Conclusion

This study identified a positive and statistically significant
association between BMI and systolic blood pressure among adult NHANES
participants.

After adjusting for age and gender, each one-unit increase in BMI was
associated with an approximately 0.249 mmHg higher systolic blood
pressure (robust 95% CI: 0.202–0.297, p \< 0.001).

The association remained statistically significant after applying
heteroscedasticity-robust standard errors. Adding a quadratic BMI term
provided little improvement in model fit.

However, BMI alone explained only a small proportion of blood pressure
variability, emphasizing the importance of considering additional
factors.

These findings demonstrate the application of descriptive statistics,
regression modeling, hypothesis testing, confidence intervals, and model
diagnostics to a real-world public health research question.

## References

Chirinos, Julio A., Stanley S. Franklin, Raymond R. Townsend, and
Leopoldo Raij. 2009. “Body Mass Index and Hypertension Hemodynamic
Subtypes in the Adult US Population.” *Archives of Internal Medicine*
169 (6): 580–86. <https://doi.org/10.1001/archinternmed.2008.611>.

Wu, Xiaoyan, Xue Yang, Ruiqi Shan, et al. 2017. “Potential Mediating
Biomarkers Underlying the Association of Body Mass Index or Waist
Circumference with Blood Pressure: Results from Three Population-Based
Studies.” *Scientific Reports* 7: 5364.
<https://doi.org/10.1038/s41598-017-05677-3>.
