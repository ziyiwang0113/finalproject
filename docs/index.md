# finalproject

## Statistical Analysis of Public Health Data

**Ziyi Wang \| Harvard T.H. Chan School of Public Health**

BST260 Final Project \| Fall 2026

## Project Overview

This project applies statistical and computational methods introduced in
BST260 to investigate two public health research questions using
publicly available datasets. It emphasizes reproducible data processing,
exploratory data analysis, statistical inference, model assessment, and
interpretation of uncertainty.

The project consists of two reproducible Quarto vignettes within an R
package. The first examines the association between body mass index
(BMI) and systolic blood pressure among adults, while the second
investigates seasonal patterns in reported waterborne disease outbreaks
in the United States.

## Vignette 1: Association Between BMI and Systolic Blood Pressure

**Research Question:** How is BMI associated with systolic blood
pressure among adults after adjusting for age and sex?

- **Data:** National Health and Nutrition Examination Survey
  (NHANESraw), 2009–2012.
- **Study Population:** Adults aged 20 years or older.
- **Methods:** Exploratory data analysis, simple and multivariable
  linear regression, confidence interval estimation, model diagnostics,
  heteroscedasticity-robust standard errors, and quadratic regression.
- **Objective:** Examine the association between BMI and systolic blood
  pressure while accounting for age and sex.

### Key Findings

- The final analytical sample consisted of 10,736 adults after excluding
  8.85% of eligible participants with missing information.
- In the unadjusted model, a one-unit increase in BMI was associated
  with a 0.287 mmHg higher systolic blood pressure.
- After adjusting for age and sex, the estimated association remained
  statistically significant (coefficient = 0.249 mmHg, robust 95% CI:
  0.202–0.297, p \< 0.001).
- The R-squared increased from 0.0114 in the unadjusted model to 0.2079
  in the adjusted model.
- The positive association remained statistically significant after
  applying HC3 robust standard errors.
- Adding a quadratic BMI term provided little improvement in model fit.

### Interpretation and Limitations

BMI was positively associated with systolic blood pressure after
adjustment for age and sex. However, BMI alone explained only a small
proportion of blood pressure variability.

The findings represent observational associations rather than causal
effects. Potential residual confounding, missing data, and the absence
of complex survey-design adjustments should be considered when
interpreting the results.

## Vignette 2: Seasonal Patterns of Waterborne Disease Outbreaks

**Research Question:** Do reported waterborne disease outbreaks in the
United States exhibit seasonal patterns, and are these patterns
consistent across water exposure types and historical periods?

- **Data:** CDC National Outbreak Reporting System (NORS), 1971–2023.
- **Methods:** Exploratory data analysis, Poisson distribution
  assessment, chi-square goodness-of-fit testing adjusted for month
  length, rate ratio estimation, stratified analysis, and year-level
  bootstrap resampling.
- **Objective:** Investigate seasonal variation in reported outbreak
  frequency and assess its consistency across water exposure types and
  historical periods.

### Key Findings

- A total of 3,106 reported waterborne disease outbreaks were identified
  between 1971 and 2023.
- Summer accounted for 1,487 outbreaks (47.88%), despite representing
  approximately one-quarter of the calendar year.
- July had the highest number of reported outbreaks, with 624 records.
- Monthly outbreak counts exhibited substantial overdispersion relative
  to a homogeneous Poisson distribution, with a variance-to-mean ratio
  of 4.66.
- The chi-square goodness-of-fit test identified significant seasonal
  variation (chi-square = 989.65, df = 11, p \< 0.001).
- The daily outbreak reporting frequency during summer was approximately
  2.73 times that during non-summer months (95% bootstrap CI:
  2.46–3.03).
- Untreated recreational water exhibited the strongest summer
  concentration, with 84.76% of its reported outbreaks occurring during
  summer.
- The summer-to-non-summer rate ratios were 2.33, 3.31, and 2.68 across
  the three historical periods, respectively. All corresponding 95%
  bootstrap confidence intervals excluded one.

### Interpretation and Limitations

The findings indicate a persistent summer concentration of reported
waterborne disease outbreaks, particularly those associated with
untreated recreational water.

However, the results represent reported outbreak frequencies rather than
population-based infection risk. Potential underreporting, changes in
surveillance practices, environmental variation, and dependence among
outbreak reports should be considered when interpreting the findings.

## References

1.  Chirinos et al. (2009). [Body Mass Index and Hypertension
    Hemodynamic Subtypes in the Adult US
    Population](https://doi.org/10.1001/archinternmed.2008.611).
    *Archives of Internal Medicine*.
2.  Wu et al. (2017). [Potential Mediating Biomarkers underlying the
    Association of Body Mass Index or Waist Circumference with Blood
    Pressure](https://doi.org/10.1038/s41598-017-05677-3). *Scientific
    Reports*.
3.  Hlavsa et al. (2021). [Outbreaks Associated with Treated
    Recreational Water — United States,
    2015–2019](https://doi.org/10.15585/mmwr.mm7020a1). *MMWR*.
4.  Vanden Esschert et al. (2020). [Outbreaks Associated with Untreated
    Recreational Water — California, Maine, and Minnesota,
    2018–2019](https://doi.org/10.15585/mmwr.mm6925a3). *MMWR*.

## Reproducibility

This project is developed as an R package using R, Quarto, and pkgdown
to support reproducible statistical analysis and transparent research
communication.

The complete analytical workflows, statistical results, visualizations,
and discussions are available in the two project vignettes.

[GitHub Repository](https://github.com/ziyiwang0113/finalproject)

[Project Website](https://ziyiwang0113.github.io/finalproject/)
