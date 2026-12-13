# Statistical Analysis of Public Health Data

**Ziyi Wang \| Harvard T.H. Chan School of Public Health**

BST260 Final Project \| Fall 2026

## Project Overview

This project applies statistical and computational methods introduced in
BST260 to investigate two public health research questions using
publicly available datasets. It emphasizes reproducible data processing,
exploratory data analysis, statistical inference, and interpretation of
uncertainty.

The project consists of two reproducible Quarto vignettes within an R
package. The first examines the association between body mass index
(BMI) and systolic blood pressure among U.S. adults, while the second
investigates seasonal patterns in reported waterborne disease outbreaks
in the United States.

## Vignette 1: Association Between BMI and Systolic Blood Pressure

**Research Question:** How is BMI associated with systolic blood
pressure among U.S. adults after adjusting for age and sex?

- **Data:** National Health and Nutrition Examination Survey (NHANES).
- **Study Population:** Adults aged 20 years or older.
- **Methods:** Exploratory data analysis, simple and multivariable
  linear regression, confidence interval estimation, and model
  diagnostics.
- **Objective:** Examine the association between BMI and systolic blood
  pressure while accounting for potential confounding factors.

## Vignette 2: Seasonal Patterns of Waterborne Disease Outbreaks

**Research Question:** Do reported waterborne disease outbreaks in the
United States exhibit seasonal patterns, and are these patterns
consistent across historical periods?

- **Data:** CDC outbreak surveillance data, 1971–2023.
- **Methods:** Exploratory data analysis, Poisson distribution
  assessment, chi-square goodness-of-fit tests adjusted for month
  length, outbreak frequency ratio estimation, and year-level bootstrap
  resampling.
- **Objective:** Investigate seasonal variation in reported outbreak
  frequency and assess its consistency over time.

### Preliminary Findings

- 3,106 reported waterborne disease outbreaks were identified between
  1971 and 2023.
- 1,487 outbreaks (47.9%) occurred during June, July, and August.
- July had the highest number of reported outbreaks, with 624 records.

These preliminary findings are descriptive and do not establish
statistical significance or differences in individual infection risk.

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

[GitHub Repository](https://github.com/ziyiwang0113/finalproject)
