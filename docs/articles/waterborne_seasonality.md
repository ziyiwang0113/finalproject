# Seasonal Patterns of Waterborne Disease Outbreaks in the United States

## 1. Introduction

Waterborne disease outbreaks represent an important public health
concern in the United States. Previous surveillance studies have
documented seasonal patterns in outbreaks associated with both treated
and untreated recreational water ([Hlavsa et al. 2021](#ref-Hlavsa2021);
[Vanden Esschert et al. 2020](#ref-Waterborne2020)).

Waterborne outbreaks may arise from different types of water exposure,
including drinking water, recreational water, and environmental water.

Understanding the seasonal distribution of reported outbreaks and
potential differences across water exposure types may help inform public
health surveillance and prevention efforts.

### 1.1 Research Questions

- Do reported waterborne disease outbreaks exhibit significant seasonal
  patterns?
- Is the reported daily outbreak frequency higher during summer than
  during non-summer months?
- Do seasonal patterns differ across water exposure types?
- Are these seasonal patterns consistent across different historical
  periods?

### 1.2 Research Objectives

- Describe the monthly and annual distributions of reported waterborne
  disease outbreaks.
- Compare seasonal patterns across water exposure types.
- Evaluate the suitability of the Poisson distribution for modeling
  monthly outbreak counts.
- Conduct a chi-square goodness-of-fit test to assess seasonal
  variation.
- Estimate the summer-to-non-summer outbreak rate ratio and its
  confidence interval.
- Examine historical changes in seasonal patterns and quantify
  uncertainty using bootstrap resampling.

## 2. Data Source and Provenance

The data were obtained from the National Outbreak Reporting System
(NORS), maintained by the Centers for Disease Control and Prevention
(CDC).

This analysis uses the `waterborne` dataset included in the
`finalproject` R package. The original data were retrieved through the
CDC public data API and stored as a nested list.

The analysis focuses on outbreak reports classified as waterborne,
covering the study period from 1971 through 2023.

Original data source:
https://data.cdc.gov/Foodborne-Waterborne-and-Related-Diseases/NORS/5xkq-dg7x

The original unit of observation is an individual outbreak report. For
the subsequent statistical analysis, reports are aggregated into
year-month counts.

### 2.1 Variables of Interest

| Variable       | Description                                 |
|----------------|---------------------------------------------|
| ID             | Unique report identifier                    |
| Year           | Calendar year of the outbreak               |
| Month          | Calendar month of the outbreak              |
| Primary_Mode   | Primary mode of disease transmission        |
| Water_Exposure | Type of water exposure                      |
| Count          | Number of reported outbreaks per year-month |
| Summer         | Indicator for June, July, and August        |
| Days           | Number of calendar days in each month       |

## 3. Data Preparation

### 3.1 Load the Dataset

``` r

library(dplyr)
library(ggplot2)

data("waterborne", package = "finalproject")

class(waterborne)
```

    [1] "list"

``` r

length(waterborne)
```

    [1] 66713

``` r

# Examine the structure of the first record
str(waterborne[[1]])
```

    List of 15
     $ :id            : chr "row-hyg9-jcdi~yik4"
     $ :version       : chr "rv-vb33.4br8-pajm"
     $ :created_at    : chr "2024-12-20T19:57:31.962Z"
     $ :updated_at    : chr "2024-12-20T19:57:31.962Z"
     $ year           : chr "1971"
     $ month          : chr "2"
     $ state          : chr "California"
     $ primary_mode   : chr "Water"
     $ etiology       : chr "Copper"
     $ etiology_status: chr "Confirmed"
     $ setting        : chr "Restaurant"
     $ illnesses      : chr "2"
     $ deaths         : chr "0"
     $ water_exposure : chr "Drinking water"
     $ water_type     : chr "Community"

The original dataset contains 66713 outbreak records covering multiple
disease transmission modes.

### 3.2 Transform the Nested List

The original dataset contains nested outbreak records with multiple
fields. The relevant fields were extracted to construct a structured
data frame.

``` r

# Extract a scalar field from an outbreak record
extract_field <- function(record, field) {
  value <- record[[field]]

  if (is.null(value) || length(value) == 0) {
    return(NA_character_)
  }

  as.character(value[[1]])
}

# Convert selected fields into a data frame
outbreak_data <- data.frame(
  ID = vapply(
    waterborne, extract_field,
    character(1), field = ":id"
  ),
  Year = as.integer(vapply(
    waterborne, extract_field,
    character(1), field = "year"
  )),
  Month = as.integer(vapply(
    waterborne, extract_field,
    character(1), field = "month"
  )),
  Primary_Mode = vapply(
    waterborne, extract_field,
    character(1), field = "primary_mode"
  ),
  Water_Exposure = vapply(
    waterborne, extract_field,
    character(1), field = "water_exposure"
  )
)

head(outbreak_data)
```

                      ID Year Month Primary_Mode Water_Exposure
    1 row-hyg9-jcdi~yik4 1971     2        Water Drinking water
    2 row-fpay-ixyk~rxc9 1971     6        Water Drinking water
    3 row-nujn.f7jr~xx8b 1971     6        Water Drinking water
    4 row-vd6g_xag7-e4sg 1971     6        Water Drinking water
    5 row-g66x~6mng.bsbt 1971     6        Water Drinking water
    6 row-6gad~jc69_q24a 1971     6        Water Drinking water

``` r

dim(outbreak_data)
```

    [1] 66713     5

### 3.3 Select Waterborne Outbreaks

``` r

# Retain reports classified as waterborne outbreaks
water_data <- outbreak_data |>
  filter(Primary_Mode == "Water")

head(water_data)
```

                      ID Year Month Primary_Mode Water_Exposure
    1 row-hyg9-jcdi~yik4 1971     2        Water Drinking water
    2 row-fpay-ixyk~rxc9 1971     6        Water Drinking water
    3 row-nujn.f7jr~xx8b 1971     6        Water Drinking water
    4 row-vd6g_xag7-e4sg 1971     6        Water Drinking water
    5 row-g66x~6mng.bsbt 1971     6        Water Drinking water
    6 row-6gad~jc69_q24a 1971     6        Water Drinking water

``` r

dim(water_data)
```

    [1] 3106    5

A total of 3106 records were classified as waterborne outbreaks and
retained for the subsequent analysis.

### 3.4 Data Quality Assessment

``` r

# Check missing values
colSums(is.na(water_data))
```

                ID           Year          Month   Primary_Mode Water_Exposure
                 0              0              0              0              0 

``` r

# Check the range of year and month
range(water_data$Year, na.rm = TRUE)
```

    [1] 1971 2023

``` r

range(water_data$Month, na.rm = TRUE)
```

    [1]  1 12

``` r

# Check duplicate non-missing report IDs
sum(duplicated(
  water_data$ID[!is.na(water_data$ID)]
))
```

    [1] 0

``` r

# Identify invalid year or month values
water_data |>
  filter(
    is.na(Year) |
    is.na(Month) |
    !(Month %in% 1:12) |
    !(Year %in% 1971:2023)
  )
```

    [1] ID             Year           Month          Primary_Mode   Water_Exposure
    <0 rows> (or 0-length row.names)

No missing year or month values and no duplicate report IDs were
identified in the selected dataset.

All reports contained valid year and month information within the study
period.

### 3.5 Define Summer and Non-Summer Periods

Summer was defined as June, July, and August. All remaining calendar
months were classified as non-summer.

``` r

water_data <- water_data |>
  filter(
    !is.na(Year),
    !is.na(Month),
    Month %in% 1:12,
    Year %in% 1971:2023
  ) |>
  mutate(
    Summer = if_else(
      Month %in% c(6, 7, 8),
      "Summer",
      "Non-summer"
    )
  )

# Summarize outbreak counts by season
season_summary <- water_data |>
  count(Summer) |>
  mutate(
    Percentage = round(n / sum(n) * 100, 2)
  )

knitr::kable(season_summary)
```

| Summer     |    n | Percentage |
|:-----------|-----:|-----------:|
| Non-summer | 1619 |      52.12 |
| Summer     | 1487 |      47.88 |

Among the 3,106 waterborne outbreak reports, 1,487 (47.88%) occurred
during summer, while 1,619 (52.12%) occurred during non-summer months.

Although summer represents only three months of the year, it accounted
for nearly half of the reported outbreaks. This suggests a potential
seasonal concentration that requires further statistical investigation.

### 3.6 Classification of Water Exposure Types

Waterborne outbreaks may involve different types of water exposure,
including:

- Drinking water
- Treated recreational water
- Untreated recreational water
- Other or environmental water
- Undetermined water exposure

Records involving multiple exposure categories were grouped separately
to avoid double counting.

``` r

# Classify water exposure types
water_data <- water_data |>
  mutate(
    Exposure_Type = case_when(
      is.na(Water_Exposure) ~ "Missing",
      grepl(";", Water_Exposure) ~ "Multiple exposure types",
      TRUE ~ Water_Exposure
    )
  )

# Summarize water exposure types
water_type_summary <- water_data |>
  count(Exposure_Type, sort = TRUE) |>
  mutate(
    Percentage = round(n / sum(n) * 100, 2)
  )

knitr::kable(water_type_summary)
```

| Exposure_Type                  |    n | Percentage |
|:-------------------------------|-----:|-----------:|
| Drinking water                 | 1256 |      40.44 |
| Recreational water – treated   | 1085 |      34.93 |
| Recreational water – untreated |  361 |      11.62 |
| Undetermined water             |  192 |       6.18 |
| Other/Environmental water      |  180 |       5.80 |
| Multiple exposure types        |   32 |       1.03 |

Drinking water accounted for 40.44% of the reported outbreaks. Treated
recreational water and untreated recreational water accounted for 34.93%
and 11.62%, respectively.

The substantial proportion of recreational water outbreaks motivates
further investigation of seasonal patterns across different water
exposure types.

### 3.7 Construct Year-Month Count Data

For the count-based analysis, individual outbreak reports were
aggregated into year-month counts.

A complete calendar covering January 1971 through December 2023 was
constructed. Months without recorded outbreaks were assigned a reported
count of zero.

This approach assumes that the study period is represented in the
dataset. A zero reported count does not necessarily indicate the absence
of actual outbreaks.

``` r

# Aggregate outbreak reports by year and month
observed_counts <- water_data |>
  count(Year, Month, name = "Count")

# Construct a complete monthly calendar
month_starts <- seq(
  as.Date("1971-01-01"),
  as.Date("2024-01-01"),
  by = "month"
)

calendar_data <- data.frame(
  Date = head(month_starts, -1),
  Days = as.integer(diff(month_starts))
) |>
  mutate(
    Year = as.integer(format(Date, "%Y")),
    Month = as.integer(format(Date, "%m"))
  )

# Combine calendar data with observed outbreak counts
monthly_data <- calendar_data |>
  left_join(
    observed_counts,
    by = c("Year", "Month")
  ) |>
  mutate(
    Count = coalesce(Count, 0L),
    Summer = if_else(
      Month %in% c(6, 7, 8),
      "Summer",
      "Non-summer"
    )
  )

head(monthly_data, 12)
```

             Date Days Year Month Count     Summer
    1  1971-01-01   31 1971     1     0 Non-summer
    2  1971-02-01   28 1971     2     1 Non-summer
    3  1971-03-01   31 1971     3     0 Non-summer
    4  1971-04-01   30 1971     4     0 Non-summer
    5  1971-05-01   31 1971     5     0 Non-summer
    6  1971-06-01   30 1971     6     5     Summer
    7  1971-07-01   31 1971     7     4     Summer
    8  1971-08-01   31 1971     8     3     Summer
    9  1971-09-01   30 1971     9     2 Non-summer
    10 1971-10-01   31 1971    10     0 Non-summer
    11 1971-11-01   30 1971    11     4 Non-summer
    12 1971-12-01   31 1971    12     1 Non-summer

``` r

# Verify the dimensions and total outbreak count
dim(monthly_data)
```

    [1] 636   6

``` r

sum(monthly_data$Count)
```

    [1] 3106

``` r

# Calculate the number of months with zero reported outbreaks
sum(monthly_data$Count == 0)
```

    [1] 51

``` r

# Verify consistency between the original and aggregated data
stopifnot(
  nrow(monthly_data) == 636,
  sum(monthly_data$Count) == nrow(water_data)
)
```

The final monthly dataset contains 636 year-month observations covering
53 calendar years.

## 4. Exploratory Data Analysis

### 4.1 Monthly Distribution of Outbreaks

``` r

# Summarize outbreak counts by calendar month
month_summary <- monthly_data |>
  group_by(Month) |>
  summarise(
    Total_Count = sum(Count),
    Mean_Count = mean(Count),
    Variance = var(Count),
    Total_Days = sum(Days),
    .groups = "drop"
  ) |>
  mutate(
    Month_Name = factor(
      month.abb[Month],
      levels = month.abb
    ),
    Summer = if_else(
      Month %in% c(6, 7, 8),
      "Summer",
      "Non-summer"
    )
  )

knitr::kable(
  month_summary,
  digits = 2
)
```

| Month | Total_Count | Mean_Count | Variance | Total_Days | Month_Name | Summer     |
|------:|------------:|-----------:|---------:|-----------:|:-----------|:-----------|
|     1 |         169 |       3.19 |     9.27 |       1643 | Jan        | Non-summer |
|     2 |         140 |       2.64 |     5.20 |       1497 | Feb        | Non-summer |
|     3 |         212 |       4.00 |     7.92 |       1643 | Mar        | Non-summer |
|     4 |         204 |       3.85 |     8.78 |       1590 | Apr        | Non-summer |
|     5 |         247 |       4.66 |    15.31 |       1643 | May        | Non-summer |
|     6 |         428 |       8.08 |    25.03 |       1590 | Jun        | Summer     |
|     7 |         624 |      11.77 |    48.10 |       1643 | Jul        | Summer     |
|     8 |         435 |       8.21 |    32.40 |       1643 | Aug        | Summer     |
|     9 |         224 |       4.23 |    12.45 |       1590 | Sep        | Non-summer |
|    10 |         153 |       2.89 |     6.45 |       1643 | Oct        | Non-summer |
|    11 |         148 |       2.79 |     6.71 |       1590 | Nov        | Non-summer |
|    12 |         122 |       2.30 |     4.56 |       1643 | Dec        | Non-summer |

``` r

ggplot(
  month_summary,
  aes(
    x = Month_Name,
    y = Total_Count,
    fill = Summer
  )
) +
  geom_col() +
  scale_fill_manual(
    values = c(
      "Summer" = "darkorange",
      "Non-summer" = "steelblue"
    )
  ) +
  labs(
    title = "Monthly Distribution of Waterborne Outbreaks",
    x = "Calendar Month",
    y = "Total Reported Outbreaks",
    fill = "Season"
  ) +
  theme_minimal() +
  theme(legend.position = "bottom")
```

![](waterborne_seasonality_files/figure-html/fig-monthly-distribution-1.png)

Figure 1: Distribution of reported waterborne disease outbreaks by
calendar month.

The monthly distribution showed a pronounced seasonal pattern, with the
highest number of reported outbreaks occurring during summer.

July had the highest total of 624 outbreaks, followed by August (435)
and June (428). December had the lowest total of 122 outbreaks.

These findings suggest a substantial concentration of reported
waterborne outbreaks during summer months. However, formal statistical
testing is needed to determine whether the observed distribution differs
significantly from a constant daily outbreak frequency.

### 4.2 Annual Trends in Outbreak Counts

``` r

# Summarize outbreak counts by year
annual_summary <- monthly_data |>
  group_by(Year) |>
  summarise(
    Total_Count = sum(Count),
    .groups = "drop"
  )

summary(annual_summary$Total_Count)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max.
       20.0    32.0    48.0    58.6    73.0   163.0 

``` r

ggplot(
  annual_summary,
  aes(x = Year, y = Total_Count)
) +
  geom_line(
    color = "steelblue",
    linewidth = 0.8
  ) +
  geom_point(
    color = "steelblue",
    size = 1.5
  ) +
  labs(
    title = "Annual Trends in Waterborne Disease Outbreaks",
    x = "Year",
    y = "Reported Outbreaks"
  ) +
  theme_minimal()
```

![](waterborne_seasonality_files/figure-html/fig-annual-trends-1.png)

Figure 2: Annual reported waterborne disease outbreaks from 1971 to
2023.

Annual outbreak counts varied substantially across the study period,
ranging from 20 to 163 outbreaks per year, with an annual mean of
approximately 58.6.

This variation suggests that the overall frequency of reported outbreaks
was not constant over time.

Changes in surveillance practices, reporting systems, environmental
conditions, and population exposure may have contributed to the observed
temporal variation.

Therefore, historical differences should be considered when interpreting
seasonal patterns.

### 4.3 Distribution of Water Exposure Types

``` r

ggplot(
  water_type_summary,
  aes(
    x = reorder(Exposure_Type, n),
    y = n
  )
) +
  geom_col(fill = "steelblue") +
  geom_text(
    aes(label = n),
    hjust = -0.1,
    size = 3.5
  ) +
  coord_flip() +
  scale_y_continuous(
    expand = expansion(mult = c(0, 0.15))
  ) +
  labs(
    title = "Waterborne Outbreaks by Exposure Type",
    x = "Water Exposure Type",
    y = "Reported Outbreaks"
  ) +
  theme_minimal()
```

![](waterborne_seasonality_files/figure-html/fig-exposure-distribution-1.png)

Figure 3: Distribution of reported outbreaks across water exposure
types.

Drinking water was the largest individual exposure category, accounting
for 40.44% of reported outbreaks.

Treated and untreated recreational water together accounted for 46.55%
of reported outbreaks classified under these single exposure categories.

These findings indicate that recreational water exposure represents a
substantial proportion of the reported waterborne outbreak burden.

However, differences in outbreak counts do not necessarily reflect
differences in individual infection risk, because population exposure
denominators are unavailable.

### 4.4 Seasonal Distribution by Water Exposure Type

To investigate whether the overall seasonal concentration differs across
water exposure types, the proportion of summer outbreaks was calculated
separately for each group.

``` r

# Compare summer proportions across exposure types
exposure_season_summary <- water_data |>
  group_by(Exposure_Type) |>
  summarise(
    Total_Outbreaks = n(),
    Summer_Outbreaks = sum(Summer == "Summer"),
    Non_Summer_Outbreaks = sum(Summer == "Non-summer"),
    Summer_Percentage = round(
      100 * Summer_Outbreaks / Total_Outbreaks, 2
    ),
    .groups = "drop"
  ) |>
  arrange(desc(Summer_Percentage))

knitr::kable(exposure_season_summary)
```

| Exposure_Type | Total_Outbreaks | Summer_Outbreaks | Non_Summer_Outbreaks | Summer_Percentage |
|:---|---:|---:|---:|---:|
| Recreational water – untreated | 361 | 306 | 55 | 84.76 |
| Other/Environmental water | 180 | 95 | 85 | 52.78 |
| Recreational water – treated | 1085 | 496 | 589 | 45.71 |
| Drinking water | 1256 | 509 | 747 | 40.53 |
| Undetermined water | 192 | 70 | 122 | 36.46 |
| Multiple exposure types | 32 | 11 | 21 | 34.38 |

``` r

# Calculate the proportion of calendar days in summer
summer_day_percentage <- monthly_data |>
  summarise(
    Percentage = 100 *
      sum(Days[Summer == "Summer"]) / sum(Days)
  ) |>
  pull(Percentage)
```

``` r

ggplot(
  exposure_season_summary,
  aes(
    x = reorder(
      Exposure_Type,
      Summer_Percentage
    ),
    y = Summer_Percentage
  )
) +
  geom_col(fill = "darkorange") +
  geom_hline(
    yintercept = summer_day_percentage,
    linetype = "dashed",
    color = "steelblue",
    linewidth = 0.8
  ) +
  geom_text(
    aes(label = paste0(Summer_Percentage, "%")),
    hjust = -0.1,
    size = 3.5
  ) +
  coord_flip() +
  scale_y_continuous(
    limits = c(0, 110),
    breaks = seq(0, 100, 25)
  ) +
  labs(
    title = "Summer Outbreak Concentration by Exposure Type",
    subtitle = "Dashed line indicates the proportion of calendar days in summer",
    x = "Water Exposure Type",
    y = "Summer Outbreaks (%)"
  ) +
  theme_minimal()
```

![](waterborne_seasonality_files/figure-html/fig-exposure-seasonality-1.png)

Figure 4: Percentage of reported outbreaks occurring during summer by
water exposure type.

The seasonal distribution differed substantially across water exposure
types.

Untreated recreational water exhibited the strongest summer
concentration, with 84.76% of reported outbreaks occurring during
summer.

In comparison, 45.71% of treated recreational water outbreaks and 40.53%
of drinking water outbreaks occurred during summer.

All exposure categories had summer outbreak proportions above the
proportion of calendar days represented by summer (approximately 25.2%).

These descriptive findings suggest that untreated recreational water may
contribute disproportionately to the observed seasonal concentration.
Increased recreational water exposure during summer is one possible
explanation, although this mechanism cannot be directly established
using the available data.

### 4.5 Summary of Exploratory Findings

The exploratory analysis identified three major patterns:

1.  Reported waterborne disease outbreaks were concentrated during
    summer, with July having the highest number of reported outbreaks.

2.  Annual outbreak counts varied substantially, indicating temporal
    variation in reported outbreak frequency.

3.  Seasonal concentration differed across water exposure types, with
    untreated recreational water exhibiting the strongest summer
    concentration.

These findings motivate the subsequent statistical analyses, including
Poisson distribution assessment, chi-square goodness-of-fit testing,
estimation of summer-to-non-summer rate ratios, and historical
comparisons.

The following analyses aim to quantify the observed patterns and
associated statistical uncertainty.

## 5. Distributional Assessment of Monthly Outbreak Counts

Monthly outbreak counts are non-negative integers, making the Poisson
distribution a natural reference distribution for evaluating their
statistical properties.

Under a homogeneous Poisson distribution:

``` math
Y_i \sim \text{Poisson}(\lambda)
```

the mean and variance are equal:

``` math
E(Y_i) = \text{Var}(Y_i) = \lambda
```

The empirical mean, variance, frequency of zero counts, and observed
count distribution were examined to assess whether a homogeneous Poisson
distribution adequately described the monthly outbreak counts.

### 5.1 Mean and Variance

``` r

# Calculate the empirical mean and variance
mean_count <- mean(monthly_data$Count)
variance_count <- var(monthly_data$Count)

# Calculate the variance-to-mean ratio
dispersion_ratio <- variance_count / mean_count

poisson_summary <- data.frame(
  Statistic = c(
    "Mean",
    "Variance",
    "Variance-to-Mean Ratio"
  ),
  Value = c(
    mean_count,
    variance_count,
    dispersion_ratio
  )
)

knitr::kable(poisson_summary, digits = 4)
```

| Statistic              |   Value |
|:-----------------------|--------:|
| Mean                   |  4.8836 |
| Variance               | 22.7612 |
| Variance-to-Mean Ratio |  4.6607 |

The observed mean monthly outbreak count was 4.8836, while the variance
was 22.7612.

The variance-to-mean ratio was 4.6607, substantially greater than the
theoretical Poisson ratio of one.

These results indicate considerable overdispersion relative to a
homogeneous Poisson distribution, suggesting that a single constant
outbreak rate does not adequately describe the variability in monthly
outbreak counts.

### 5.2 Observed and Expected Zero Counts

Under the fitted Poisson distribution, the probability of observing zero
outbreaks is:

``` math
P(Y=0)=e^{-\lambda}
```

The observed frequency of zero-count months was compared with the
theoretical frequency expected under the Poisson distribution.

``` r

# Calculate observed zero counts
observed_zeros <- sum(monthly_data$Count == 0)

observed_zero_probability <- mean(
  monthly_data$Count == 0
)

# Calculate expected zero counts under Poisson
expected_zero_probability <- dpois(
  0,
  lambda = mean_count
)

expected_zeros <- nrow(monthly_data) *
  expected_zero_probability

# Compare observed and expected zero counts
zero_comparison <- data.frame(
  Type = c("Observed", "Expected under Poisson"),
  Zero_Count = c(
    observed_zeros,
    expected_zeros
  ),
  Percentage = 100 * c(
    observed_zero_probability,
    expected_zero_probability
  )
)

knitr::kable(zero_comparison, digits = 4)
```

| Type                   | Zero_Count | Percentage |
|:-----------------------|-----------:|-----------:|
| Observed               |    51.0000 |     8.0189 |
| Expected under Poisson |     4.8141 |     0.7569 |

A total of 51 months (8.02%) had no reported waterborne outbreaks,
whereas the fitted Poisson distribution predicted approximately 4.81
zero-count months (0.76%).

The observed number of zero counts was approximately 10.59 times the
expected number under the Poisson distribution.

This discrepancy provides further evidence that a homogeneous Poisson
distribution does not adequately capture the empirical count
distribution.

However, the excess zeros may arise from variation in outbreak rates
across seasons and years, rather than necessarily indicating a separate
zero-generating process.

### 5.3 Comparison with the Poisson Distribution

The empirical distribution of monthly outbreak counts was visually
compared with the theoretical Poisson distribution using the observed
mean as the estimated rate parameter.

``` r

# Construct the range of observed counts
count_values <- 0:max(monthly_data$Count)

# Calculate observed relative frequencies
observed_probabilities <- as.numeric(
  table(
    factor(
      monthly_data$Count,
      levels = count_values
    )
  )
) / nrow(monthly_data)

# Calculate theoretical Poisson probabilities
poisson_comparison <- data.frame(
  Count = count_values,
  Observed = observed_probabilities,
  Expected = dpois(
    count_values,
    lambda = mean_count
  )
)
```

``` r

ggplot(poisson_comparison, aes(x = Count)) +
  geom_col(
    aes(y = Observed, fill = "Observed"),
    alpha = 0.7
  ) +
  geom_line(
    aes(y = Expected, color = "Poisson"),
    linewidth = 1
  ) +
  geom_point(
    aes(y = Expected, color = "Poisson"),
    size = 1.5
  ) +
  scale_fill_manual(
    values = c("Observed" = "steelblue")
  ) +
  scale_color_manual(
    values = c("Poisson" = "darkorange")
  ) +
  labs(
    title = "Observed versus Poisson Count Distribution",
    x = "Monthly Outbreak Count",
    y = "Relative Frequency",
    fill = NULL,
    color = NULL
  ) +
  theme_minimal() +
  theme(legend.position = "bottom")
```

![](waterborne_seasonality_files/figure-html/fig-poisson-comparison-1.png)

Figure 5: Observed monthly outbreak count distribution compared with the
fitted homogeneous Poisson distribution.

The graphical comparison revealed substantial differences between the
observed count distribution and the theoretical Poisson distribution.

The observed distribution contained more zero and low counts, as well as
a longer right tail than expected under the Poisson distribution.

The theoretical distribution concentrated too much probability around
its mean and underestimated the frequency of high monthly outbreak
counts.

These graphical findings are consistent with the previous evidence of
overdispersion.

#### Summary of Distributional Assessment

Overall, the empirical distribution exhibited substantial
overdispersion, more zero counts, and a longer right tail than expected
under a homogeneous Poisson distribution.

These findings suggest heterogeneity in reported outbreak frequency
across months, potentially reflecting seasonal variation, historical
changes in reporting frequency, and differences in water exposure types.

Rather than assuming a constant Poisson rate throughout the study
period, the subsequent analyses investigate seasonal and historical
variation and quantify the associated statistical uncertainty through
hypothesis testing and bootstrap resampling.

## 6. Chi-Square Goodness-of-Fit Test

A chi-square goodness-of-fit test was conducted to determine whether the
observed monthly distribution of waterborne disease outbreaks differed
from the distribution expected under a constant daily outbreak reporting
frequency.

Because calendar months differ in length, the expected monthly outbreak
counts were calculated in proportion to the total number of calendar
days in each month over the study period.

### 6.1 Research Hypotheses

The null hypothesis assumes a constant daily outbreak reporting
frequency across calendar months.

``` math
H_0: p_m =
\frac{D_m}{\sum_{j=1}^{12}D_j},
\quad m=1,\ldots,12
```

where $`D_m`$ represents the total number of calendar days for month
$`m`$ throughout the study period.

The alternative hypothesis states that at least one monthly outbreak
probability differs from its expected value.

A significance level of 0.05 was used.

### 6.2 Calculate Expected Monthly Counts

The expected number of outbreaks for month $`m`$ was calculated as:

``` math
E_m=N\times
\frac{D_m}{\sum_{j=1}^{12}D_j}
```

where $`N`$ is the total number of reported outbreaks.

``` r

# Calculate expected probabilities and outbreak counts
gof_data <- month_summary |>
  mutate(
    Expected_Probability =
      Total_Days / sum(Total_Days),
    Expected_Count =
      sum(Total_Count) * Expected_Probability
  )

# Display observed and expected monthly counts
knitr::kable(
  gof_data |>
    select(
      Month_Name,
      Total_Count,
      Total_Days,
      Expected_Probability,
      Expected_Count
    ),
  digits = 4
)
```

| Month_Name | Total_Count | Total_Days | Expected_Probability | Expected_Count |
|:-----------|------------:|-----------:|---------------------:|---------------:|
| Jan        |         169 |       1643 |               0.0849 |       263.6201 |
| Feb        |         140 |       1497 |               0.0773 |       240.1943 |
| Mar        |         212 |       1643 |               0.0849 |       263.6201 |
| Apr        |         204 |       1590 |               0.0821 |       255.1162 |
| May        |         247 |       1643 |               0.0849 |       263.6201 |
| Jun        |         428 |       1590 |               0.0821 |       255.1162 |
| Jul        |         624 |       1643 |               0.0849 |       263.6201 |
| Aug        |         435 |       1643 |               0.0849 |       263.6201 |
| Sep        |         224 |       1590 |               0.0821 |       255.1162 |
| Oct        |         153 |       1643 |               0.0849 |       263.6201 |
| Nov        |         148 |       1590 |               0.0821 |       255.1162 |
| Dec        |         122 |       1643 |               0.0849 |       263.6201 |

### 6.3 Chi-Square Hypothesis Test

The chi-square test statistic is defined as:

``` math
X^2 =
\sum_{m=1}^{12}
\frac{(O_m-E_m)^2}{E_m}
```

where $`O_m`$ and $`E_m`$ denote the observed and expected outbreak
counts for month $`m`$.

Under the null hypothesis and the assumptions of the test, the statistic
approximately follows a chi-square distribution with 11 degrees of
freedom.

``` math
df=12-1=11
```

``` r

# Perform the chi-square goodness-of-fit test
gof_test <- chisq.test(
  x = gof_data$Total_Count,
  p = gof_data$Expected_Probability
)

gof_test
```

        Chi-squared test for given probabilities

    data:  gof_data$Total_Count
    X-squared = 989.65, df = 11, p-value < 2.2e-16

``` r

# Check the minimum expected count
min(gof_test$expected)
```

    [1] 240.1943

### 6.4 Observed versus Expected Monthly Counts

``` r

# Construct a dataset for visualization
observed_expected <- bind_rows(
  gof_data |>
    transmute(
      Month_Name,
      Count = Total_Count,
      Type = "Observed"
    ),
  gof_data |>
    transmute(
      Month_Name,
      Count = Expected_Count,
      Type = "Expected"
    )
)
```

``` r

ggplot(
  observed_expected,
  aes(
    x = Month_Name,
    y = Count,
    fill = Type
  )
) +
  geom_col(position = "dodge") +
  scale_fill_manual(
    values = c(
      "Observed" = "steelblue",
      "Expected" = "gray75"
    )
  ) +
  labs(
    title = "Observed versus Expected Monthly Outbreak Counts",
    x = "Calendar Month",
    y = "Outbreak Count",
    fill = NULL
  ) +
  theme_minimal() +
  theme(legend.position = "bottom")
```

![](waterborne_seasonality_files/figure-html/fig-gof-comparison-1.png)

Figure 6: Observed and expected monthly outbreak counts under a constant
daily reporting frequency.

### 6.5 Pearson Residuals and Chi-Square Contributions

To identify the months contributing most strongly to the overall
chi-square statistic, Pearson residuals and individual chi-square
contributions were calculated.

The Pearson residual for month $`m`$ is:

``` math
r_m=\frac{O_m-E_m}{\sqrt{E_m}}
```

The contribution of each month to the overall chi-square statistic is:

``` math
C_m=\frac{(O_m-E_m)^2}{E_m}
```

``` r

# Calculate Pearson residuals and monthly contributions
gof_data <- gof_data |>
  mutate(
    Pearson_Residual =
      (Total_Count - Expected_Count) /
      sqrt(Expected_Count),
    Chi_Square_Contribution =
      (Total_Count - Expected_Count)^2 /
      Expected_Count
  )

# Rank months by their chi-square contributions
knitr::kable(
  gof_data |>
    select(
      Month_Name,
      Pearson_Residual,
      Chi_Square_Contribution
    ) |>
    arrange(desc(Chi_Square_Contribution)),
  digits = 4
)
```

| Month_Name | Pearson_Residual | Chi_Square_Contribution |
|:-----------|-----------------:|------------------------:|
| Jul        |          22.1958 |                492.6546 |
| Jun        |          10.8239 |                117.1576 |
| Aug        |          10.5553 |                111.4144 |
| Dec        |          -8.7224 |                 76.0801 |
| Oct        |          -6.8131 |                 46.4183 |
| Nov        |          -6.7064 |                 44.9751 |
| Feb        |          -6.4649 |                 41.7949 |
| Jan        |          -5.8277 |                 33.9616 |
| Apr        |          -3.2003 |                 10.2419 |
| Mar        |          -3.1793 |                 10.1079 |
| Sep        |          -1.9481 |                  3.7952 |
| May        |          -1.0236 |                  1.0478 |

``` r

ggplot(
  gof_data,
  aes(
    x = Month_Name,
    y = Pearson_Residual,
    fill = Pearson_Residual > 0
  )
) +
  geom_col() +
  geom_hline(
    yintercept = 0,
    color = "gray40"
  ) +
  scale_fill_manual(
    values = c(
      "TRUE" = "darkorange",
      "FALSE" = "steelblue"
    ),
    guide = "none"
  ) +
  labs(
    title = "Pearson Residuals by Calendar Month",
    x = "Calendar Month",
    y = "Pearson Residual"
  ) +
  theme_minimal()
```

![](waterborne_seasonality_files/figure-html/fig-pearson-residuals-1.png)

Figure 7: Pearson residuals from the monthly chi-square goodness-of-fit
test.

Positive Pearson residuals indicate higher observed outbreak counts than
expected under the null hypothesis, while negative residuals indicate
lower observed counts than expected.

The chi-square contributions help identify which months account for the
largest deviations from the null distribution. \### Interpretation of
the Goodness-of-Fit Test

The chi-square goodness-of-fit test yielded a test statistic of 989.65
with 11 degrees of freedom (p \< 0.001).

The minimum expected count was 240.19, satisfying the commonly used
expected-frequency condition for the chi-square approximation.

Under the assumptions of the test, the null hypothesis of a constant
daily outbreak reporting frequency was rejected.

The Pearson residuals were positive for June, July, and August, while
all other months had negative residuals.

July exhibited the largest positive residual (22.20), contributing
approximately 49.78% of the overall chi-square statistic.

Together, the three summer months accounted for approximately 72.88% of
the total chi-square statistic.

These results provide strong evidence of seasonal concentration in
reported waterborne disease outbreaks, particularly during summer.

However, potential dependence among outbreak reports and historical
changes in surveillance practices may affect the statistical inference.
The results describe seasonal variation in reported outbreak frequency
rather than differences in individual infection risk.

## 7. Summer-to-Non-Summer Rate Ratio

Although the chi-square goodness-of-fit test identified significant
seasonal variation, it did not directly quantify the magnitude of the
difference between summer and non-summer outbreak frequencies.

A rate ratio was therefore calculated to compare reported outbreak
frequencies between the two periods, accounting for their unequal
observation time.

### 7.1 Calculate Season-Specific Outbreak Rates

The outbreak reporting rate was calculated as:

``` math
\text{Rate} =
\frac{\text{Number of Reported Outbreaks}}
{\text{Total Calendar Days}}
```

Rates were expressed as reported outbreaks per 100 calendar days to
facilitate interpretation.

``` r

# Calculate season-specific outbreak reporting rates
season_rates <- monthly_data |>
  group_by(Summer) |>
  summarise(
    Total_Outbreaks = sum(Count),
    Total_Days = sum(Days),
    Rate_Per_Day = Total_Outbreaks / Total_Days,
    Rate_Per_100_Days = Rate_Per_Day * 100,
    .groups = "drop"
  )

knitr::kable(
  season_rates,
  digits = 4
)
```

| Summer     | Total_Outbreaks | Total_Days | Rate_Per_Day | Rate_Per_100_Days |
|:-----------|----------------:|-----------:|-------------:|------------------:|
| Non-summer |            1619 |      14482 |       0.1118 |           11.1794 |
| Summer     |            1487 |       4876 |       0.3050 |           30.4963 |

### 7.2 Calculate the Summer-to-Non-Summer Rate Ratio

The rate ratio is defined as:

``` math
RR=
\frac{N_S/T_S}{N_{NS}/T_{NS}}
```

where:

- $`N_S`$ is the number of summer outbreak reports.
- $`N_{NS}`$ is the number of non-summer outbreak reports.
- $`T_S`$ is the total number of summer calendar days.
- $`T_{NS}`$ is the total number of non-summer calendar days.

A rate ratio greater than one indicates a higher reported outbreak
frequency during summer.

``` r

# Extract summer and non-summer reporting rates
summer_rate <- season_rates$Rate_Per_Day[
  season_rates$Summer == "Summer"
]

non_summer_rate <- season_rates$Rate_Per_Day[
  season_rates$Summer == "Non-summer"
]

# Calculate the overall rate ratio
rate_ratio <- summer_rate / non_summer_rate

rate_ratio
```

    [1] 2.727903

The estimated summer-to-non-summer rate ratio was approximately 2.73.

This indicates that the daily frequency of reported waterborne disease
outbreaks during summer was approximately 2.73 times the frequency
during non-summer months.

These rates represent reported outbreaks per unit of calendar time
rather than population-based infection incidence rates.

### 7.3 Visualization of Season-Specific Rates

``` r

ggplot(
  season_rates,
  aes(
    x = Summer,
    y = Rate_Per_100_Days,
    fill = Summer
  )
) +
  geom_col(width = 0.6) +
  geom_text(
    aes(label = round(Rate_Per_100_Days, 2)),
    vjust = -0.5,
    size = 4
  ) +
  scale_fill_manual(
    values = c(
      "Summer" = "darkorange",
      "Non-summer" = "steelblue"
    ),
    guide = "none"
  ) +
  scale_y_continuous(
    expand = expansion(mult = c(0, 0.15))
  ) +
  labs(
    title = "Summer versus Non-Summer Outbreak Rates",
    x = "Season",
    y = "Reported Outbreaks per 100 Calendar Days"
  ) +
  theme_minimal()
```

![](waterborne_seasonality_files/figure-html/fig-season-rates-1.png)

Figure 8: Reported waterborne outbreaks per 100 calendar days during
summer and non-summer periods.

### 7.4 Rate Ratios by Water Exposure Type

To examine whether seasonal concentration differed across water exposure
types, summer-to-non-summer rate ratios were calculated separately for
each exposure category.

``` r

# Extract the total calendar days for each season
summer_days <- sum(
  monthly_data$Days[
    monthly_data$Summer == "Summer"
  ]
)

non_summer_days <- sum(
  monthly_data$Days[
    monthly_data$Summer == "Non-summer"
  ]
)

# Calculate exposure-specific outbreak reporting rates
exposure_rate_ratios <- exposure_season_summary |>
  mutate(
    Summer_Rate =
      Summer_Outbreaks / summer_days * 100,
    Non_Summer_Rate =
      Non_Summer_Outbreaks / non_summer_days * 100,
    Rate_Ratio =
      Summer_Rate / Non_Summer_Rate
  ) |>
  arrange(desc(Rate_Ratio))

knitr::kable(
  exposure_rate_ratios |>
    select(
      Exposure_Type,
      Summer_Outbreaks,
      Non_Summer_Outbreaks,
      Summer_Rate,
      Non_Summer_Rate,
      Rate_Ratio
    ),
  digits = 3
)
```

| Exposure_Type | Summer_Outbreaks | Non_Summer_Outbreaks | Summer_Rate | Non_Summer_Rate | Rate_Ratio |
|:---|---:|---:|---:|---:|---:|
| Recreational water – untreated | 306 | 55 | 6.276 | 0.380 | 16.524 |
| Other/Environmental water | 95 | 85 | 1.948 | 0.587 | 3.319 |
| Recreational water – treated | 496 | 589 | 10.172 | 4.067 | 2.501 |
| Drinking water | 509 | 747 | 10.439 | 5.158 | 2.024 |
| Undetermined water | 70 | 122 | 1.436 | 0.842 | 1.704 |
| Multiple exposure types | 11 | 21 | 0.226 | 0.145 | 1.556 |

### 7.5 Visualization of Exposure-Specific Rate Ratios

``` r

ggplot(
  exposure_rate_ratios,
  aes(
    x = reorder(
      Exposure_Type,
      Rate_Ratio
    ),
    y = Rate_Ratio
  )
) +
  geom_col(fill = "steelblue") +
  geom_hline(
    yintercept = 1,
    linetype = "dashed",
    color = "darkorange",
    linewidth = 0.8
  ) +
  geom_text(
    aes(label = round(Rate_Ratio, 2)),
    hjust = -0.15,
    size = 3.5
  ) +
  coord_flip() +
  scale_y_continuous(
    expand = expansion(mult = c(0, 0.2))
  ) +
  labs(
    title = "Seasonal Rate Ratios by Water Exposure Type",
    subtitle = "Dashed line indicates equal reporting frequencies",
    x = "Water Exposure Type",
    y = "Summer-to-Non-Summer Rate Ratio"
  ) +
  theme_minimal()
```

![](waterborne_seasonality_files/figure-html/fig-exposure-rate-ratios-1.png)

Figure 9: Summer-to-non-summer outbreak reporting rate ratios across
water exposure types.

These exposure-specific rate ratios quantify seasonal differences in
reported outbreak frequencies across water exposure categories.

Because population exposure denominators are unavailable, these
comparisons should not be interpreted as relative individual infection
risks.

## 8. Historical Comparison

The previous analyses identified a substantial seasonal concentration of
waterborne disease outbreaks over the entire study period.

However, reporting practices, environmental conditions, and population
exposure may have changed over time.

To investigate whether seasonal patterns were consistent across
historical periods, the study period was divided into three
approximately equal intervals:

- Early period: 1971–1988
- Middle period: 1989–2006
- Recent period: 2007–2023

These intervals were selected for descriptive comparison and do not
represent specific policy or surveillance change points.

### 8.1 Define Historical Periods

``` r

# Classify observations by historical period
monthly_data <- monthly_data |>
  mutate(
    Period = case_when(
      Year <= 1988 ~ "1971-1988",
      Year <= 2006 ~ "1989-2006",
      TRUE ~ "2007-2023"
    ),
    Period = factor(
      Period,
      levels = c(
        "1971-1988",
        "1989-2006",
        "2007-2023"
      )
    )
  )

# Verify the distribution of observations
monthly_data |>
  count(Period)
```

         Period   n
    1 1971-1988 216
    2 1989-2006 216
    3 2007-2023 204

### 8.2 Seasonal Reporting Rates by Historical Period

``` r

# Calculate season-specific rates for each period
historical_rates <- monthly_data |>
  group_by(Period, Summer) |>
  summarise(
    Total_Outbreaks = sum(Count),
    Total_Days = sum(Days),
    Rate_Per_100_Days =
      100 * Total_Outbreaks / Total_Days,
    .groups = "drop"
  )

knitr::kable(
  historical_rates,
  digits = 3
)
```

| Period    | Summer     | Total_Outbreaks | Total_Days | Rate_Per_100_Days |
|:----------|:-----------|----------------:|-----------:|------------------:|
| 1971-1988 | Non-summer |             402 |       4919 |             8.172 |
| 1971-1988 | Summer     |             315 |       1656 |            19.022 |
| 1989-2006 | Non-summer |             354 |       4918 |             7.198 |
| 1989-2006 | Summer     |             394 |       1656 |            23.792 |
| 2007-2023 | Non-summer |             863 |       4645 |            18.579 |
| 2007-2023 | Summer     |             778 |       1564 |            49.744 |

### 8.3 Calculate Historical Rate Ratios

The summer-to-non-summer rate ratio was calculated separately for each
historical period.

``` r

# Compare summer and non-summer rates by period
historical_summary <- monthly_data |>
  group_by(Period) |>
  summarise(
    Summer_Outbreaks =
      sum(Count[Summer == "Summer"]),
    Non_Summer_Outbreaks =
      sum(Count[Summer == "Non-summer"]),
    Summer_Days =
      sum(Days[Summer == "Summer"]),
    Non_Summer_Days =
      sum(Days[Summer == "Non-summer"]),
    Summer_Rate =
      100 * Summer_Outbreaks / Summer_Days,
    Non_Summer_Rate =
      100 * Non_Summer_Outbreaks / Non_Summer_Days,
    Rate_Ratio =
      Summer_Rate / Non_Summer_Rate,
    .groups = "drop"
  )

knitr::kable(
  historical_summary,
  digits = 3
)
```

| Period | Summer_Outbreaks | Non_Summer_Outbreaks | Summer_Days | Non_Summer_Days | Summer_Rate | Non_Summer_Rate | Rate_Ratio |
|:---|---:|---:|---:|---:|---:|---:|---:|
| 1971-1988 | 315 | 402 | 1656 | 4919 | 19.022 | 8.172 | 2.328 |
| 1989-2006 | 394 | 354 | 1656 | 4918 | 23.792 | 7.198 | 3.305 |
| 2007-2023 | 778 | 863 | 1564 | 4645 | 49.744 | 18.579 | 2.677 |

### 8.4 Visualization of Historical Outbreak Rates

``` r

ggplot(
  historical_rates,
  aes(
    x = Period,
    y = Rate_Per_100_Days,
    fill = Summer
  )
) +
  geom_col(position = "dodge") +
  geom_text(
    aes(
      label = round(Rate_Per_100_Days, 2)
    ),
    position = position_dodge(width = 0.9),
    vjust = -0.4,
    size = 3.5
  ) +
  scale_fill_manual(
    values = c(
      "Summer" = "darkorange",
      "Non-summer" = "steelblue"
    )
  ) +
  scale_y_continuous(
    expand = expansion(mult = c(0, 0.15))
  ) +
  labs(
    title = "Seasonal Outbreak Rates across Historical Periods",
    x = "Historical Period",
    y = "Reported Outbreaks per 100 Calendar Days",
    fill = "Season"
  ) +
  theme_minimal() +
  theme(legend.position = "bottom")
```

![](waterborne_seasonality_files/figure-html/fig-historical-rates-1.png)

Figure 10: Summer and non-summer outbreak reporting rates across
historical periods.

### 8.5 Comparison of Historical Rate Ratios

``` r

ggplot(
  historical_summary,
  aes(
    x = Period,
    y = Rate_Ratio,
    group = 1
  )
) +
  geom_line(
    color = "steelblue",
    linewidth = 1
  ) +
  geom_point(
    color = "steelblue",
    size = 3
  ) +
  geom_text(
    aes(label = round(Rate_Ratio, 2)),
    vjust = -0.8,
    size = 4
  ) +
  geom_hline(
    yintercept = 1,
    linetype = "dashed",
    color = "darkorange"
  ) +
  scale_y_continuous(
    limits = c(0, NA),
    expand = expansion(mult = c(0, 0.15))
  ) +
  labs(
    title = "Historical Comparison of Seasonal Rate Ratios",
    subtitle = "Dashed line indicates equal reporting frequencies",
    x = "Historical Period",
    y = "Summer-to-Non-Summer Rate Ratio"
  ) +
  theme_minimal()
```

![](waterborne_seasonality_files/figure-html/fig-historical-rate-ratios-1.png)

Figure 11: Summer-to-non-summer outbreak reporting rate ratios across
historical periods.

The historical rate ratios provide a descriptive comparison of seasonal
concentration across different time periods.

However, differences in point estimates alone do not establish
statistically significant changes in seasonal patterns. Bootstrap
confidence intervals will therefore be constructed in the subsequent
analysis to quantify uncertainty.

#### Interpretation of Historical Patterns

The summer-to-non-summer rate ratios were 2.328, 3.305, and 2.677 for
the three historical periods, respectively.

All three periods exhibited higher reported outbreak frequencies during
summer, suggesting that the seasonal concentration persisted throughout
the study period.

The strongest seasonal association was observed during 1989–2006,
although the most recent period had the highest absolute outbreak
reporting frequencies during both summer and non-summer months.

These findings suggest that changes in overall outbreak reporting
frequency do not necessarily correspond to changes in the relative
strength of seasonal patterns.

Because these comparisons are based on point estimates, bootstrap
confidence intervals are needed to quantify their statistical
uncertainty.

## 9. Bootstrap Confidence Intervals

The previous analyses provided point estimates of summer-to-non-summer
outbreak reporting rate ratios.

However, point estimates alone do not quantify the statistical
uncertainty associated with these estimates.

A year-level cluster bootstrap was therefore conducted to construct
confidence intervals for the overall rate ratio and the rate ratios
within historical periods.

Entire calendar years were sampled with replacement to preserve the
seasonal structure and potential dependence among monthly outbreak
counts within each year.

For the overall analysis, years were resampled within each historical
period to preserve the original historical composition of the dataset.

A total of 5,000 bootstrap replicates were generated. The 2.5th and
97.5th percentiles of the bootstrap distribution were used to construct
95% percentile confidence intervals.

### 9.1 Construct Year-Level Summary Data

Individual year-month observations were aggregated into annual summaries
containing summer and non-summer outbreak counts and observation time.

``` r

# Construct year-level summaries
year_summary <- monthly_data |>
  group_by(Year, Period) |>
  summarise(
    Summer_Outbreaks =
      sum(Count[Summer == "Summer"]),
    Non_Summer_Outbreaks =
      sum(Count[Summer == "Non-summer"]),
    Summer_Days =
      sum(Days[Summer == "Summer"]),
    Non_Summer_Days =
      sum(Days[Summer == "Non-summer"]),
    .groups = "drop"
  ) |>
  arrange(Year)

head(year_summary)
```

    # A tibble: 6 × 6
       Year Period Summer_Outbreaks Non_Summer_Outbreaks Summer_Days Non_Summer_Days
      <int> <fct>             <int>                <int>       <int>           <int>
    1  1971 1971-…               12                    8          92             273
    2  1972 1971-…                8                   22          92             274
    3  1973 1971-…               17                   10          92             273
    4  1974 1971-…               12                   12          92             273
    5  1975 1971-…               13                   13          92             273
    6  1976 1971-…               18                   18          92             274

``` r

dim(year_summary)
```

    [1] 53  6

The year-level dataset contains 53 observations, with each observation
representing one complete calendar year.

### 9.2 Overall Bootstrap Confidence Interval

The summer-to-non-summer rate ratio was recalculated for each bootstrap
sample using the following formula:

``` math
RR^* =
\frac{\sum_i N_{S,i}^*/\sum_i T_{S,i}^*}
{\sum_i N_{NS,i}^*/\sum_i T_{NS,i}^*}
```

where $`N`$ represents the reported outbreak count, $`T`$ represents
observation time, and the superscript $`*`$ indicates a bootstrap
sample.

``` r

# Define a function to calculate the rate ratio
calculate_rr <- function(data) {

  summer_rate <- sum(data$Summer_Outbreaks) /
    sum(data$Summer_Days)

  non_summer_rate <- sum(data$Non_Summer_Outbreaks) /
    sum(data$Non_Summer_Days)

  if (non_summer_rate == 0) {
    return(NA_real_)
  }

  summer_rate / non_summer_rate
}

# Calculate the observed rate ratio
observed_rr <- calculate_rr(year_summary)

observed_rr
```

    [1] 2.727903

``` r

# Set the random seed for reproducibility
set.seed(260)

# Specify the number of bootstrap replicates
B <- 5000

# Identify years within each historical period
period_indices <- split(
  seq_len(nrow(year_summary)),
  year_summary$Period
)

# Generate stratified year-level bootstrap samples
bootstrap_indices <- replicate(B, {

  unlist(
    lapply(period_indices, function(index) {

      index[
        sample.int(
          length(index),
          size = length(index),
          replace = TRUE
        )
      ]

    }),
    use.names = FALSE
  )

})

# Calculate the rate ratio for each bootstrap sample
bootstrap_rr <- apply(
  bootstrap_indices,
  2,
  function(index) {
    calculate_rr(year_summary[index, ])
  }
)
```

The bootstrap distribution was used to construct a 95% percentile
confidence interval:

``` math
CI_{95\%} =
\left[
Q_{0.025}(RR^*),
Q_{0.975}(RR^*)
\right]
```

``` r

# Calculate the 95% percentile confidence interval
bootstrap_ci <- quantile(
  bootstrap_rr,
  probs = c(0.025, 0.975),
  na.rm = TRUE
)

# Summarize the bootstrap results
overall_bootstrap_result <- data.frame(
  Rate_Ratio = observed_rr,
  Bootstrap_SE = sd(
    bootstrap_rr,
    na.rm = TRUE
  ),
  CI_Lower = unname(bootstrap_ci[1]),
  CI_Upper = unname(bootstrap_ci[2]),
  Valid_Replicates = sum(is.finite(bootstrap_rr))
)

knitr::kable(
  overall_bootstrap_result,
  digits = 4
)
```

| Rate_Ratio | Bootstrap_SE | CI_Lower | CI_Upper | Valid_Replicates |
|-----------:|-------------:|---------:|---------:|-----------------:|
|     2.7279 |       0.1458 |   2.4592 |   3.0319 |             5000 |

### 9.3 Visualization of the Bootstrap Distribution

``` r

ggplot(
  data.frame(Rate_Ratio = bootstrap_rr),
  aes(x = Rate_Ratio)
) +
  geom_histogram(
    bins = 40,
    fill = "steelblue",
    color = "white"
  ) +
  geom_vline(
    xintercept = observed_rr,
    color = "darkorange",
    linewidth = 1
  ) +
  geom_vline(
    xintercept = as.numeric(bootstrap_ci),
    linetype = "dashed",
    color = "darkred",
    linewidth = 0.8
  ) +
  labs(
    title = "Bootstrap Distribution of the Rate Ratio",
    subtitle = "5,000 year-level bootstrap replicates",
    x = "Summer-to-Non-Summer Rate Ratio",
    y = "Frequency"
  ) +
  theme_minimal()
```

![](waterborne_seasonality_files/figure-html/fig-bootstrap-distribution-1.png)

Figure 12: Bootstrap distribution of the overall summer-to-non-summer
rate ratio.

The orange vertical line represents the observed rate ratio, while the
dashed red lines represent the lower and upper bounds of the 95%
percentile bootstrap confidence interval.

### 9.4 Bootstrap Confidence Intervals by Historical Period

Separate year-level bootstrap confidence intervals were calculated for
the three historical periods to quantify uncertainty in their estimated
summer-to-non-summer rate ratios.

Within each historical period, complete calendar years were
independently sampled with replacement.

``` r

# Set the random seed for historical bootstrap
set.seed(261)

# Separate the year-level dataset by historical period
period_data <- split(
  year_summary,
  year_summary$Period
)

# Generate bootstrap estimates for each period
period_bootstrap <- lapply(
  period_data,
  function(data) {

    simulated_rr <- replicate(B, {

      index <- sample.int(
        nrow(data),
        size = nrow(data),
        replace = TRUE
      )

      calculate_rr(data[index, ])

    })

    interval <- quantile(
      simulated_rr,
      probs = c(0.025, 0.975),
      na.rm = TRUE
    )

    data.frame(
      Rate_Ratio = calculate_rr(data),
      Bootstrap_SE = sd(
        simulated_rr,
        na.rm = TRUE
      ),
      CI_Lower = unname(interval[1]),
      CI_Upper = unname(interval[2]),
      Valid_Replicates = sum(is.finite(simulated_rr))
    )
  }
)

# Combine period-specific bootstrap results
historical_bootstrap <- bind_rows(
  period_bootstrap,
  .id = "Period"
)

knitr::kable(
  historical_bootstrap,
  digits = 4
)
```

| Period    | Rate_Ratio | Bootstrap_SE | CI_Lower | CI_Upper | Valid_Replicates |
|:----------|-----------:|-------------:|---------:|---------:|-----------------:|
| 1971-1988 |     2.3276 |       0.2198 |   1.9267 |   2.7842 |             5000 |
| 1989-2006 |     3.3054 |       0.3003 |   2.7633 |   3.9511 |             5000 |
| 2007-2023 |     2.6774 |       0.2135 |   2.3028 |   3.1365 |             5000 |

### 9.5 Visualization of Historical Confidence Intervals

``` r

ggplot(
  historical_bootstrap,
  aes(
    x = factor(
      Period,
      levels = c(
        "1971-1988",
        "1989-2006",
        "2007-2023"
      )
    ),
    y = Rate_Ratio
  )
) +
  geom_point(
    color = "steelblue",
    size = 3
  ) +
  geom_errorbar(
    aes(
      ymin = CI_Lower,
      ymax = CI_Upper
    ),
    color = "steelblue",
    width = 0.15,
    linewidth = 0.8
  ) +
  geom_hline(
    yintercept = 1,
    linetype = "dashed",
    color = "darkorange",
    linewidth = 0.8
  ) +
  labs(
    title = "Historical Rate Ratios with Bootstrap Confidence Intervals",
    subtitle = "Dashed line indicates equal outbreak reporting frequencies",
    x = "Historical Period",
    y = "Summer-to-Non-Summer Rate Ratio"
  ) +
  theme_minimal()
```

![](waterborne_seasonality_files/figure-html/fig-historical-bootstrap-1.png)

Figure 13: Historical summer-to-non-summer rate ratios with 95%
year-level bootstrap confidence intervals.

The confidence intervals quantify uncertainty in the period-specific
rate ratios.

A confidence interval entirely above one supports a higher summer
outbreak reporting frequency within the corresponding historical period,
under the bootstrap resampling assumptions.

However, overlapping or non-overlapping confidence intervals alone do
not constitute a formal test of differences between historical periods.

The year-level bootstrap preserves within-year seasonal structure but
assumes that years are approximately exchangeable within historical
periods. Potential dependence between years remains a limitation of this
approach.

#### Interpretation of Bootstrap Results

The overall summer-to-non-summer rate ratio was 2.728, with a bootstrap
standard error of 0.146 and a 95% confidence interval of 2.459 to 3.032.

The confidence interval was entirely above one, supporting the
conclusion that reported waterborne outbreak frequencies were higher
during summer.

The historical rate ratios were:

- 1971–1988: 2.328 (95% CI: 1.927–2.784)
- 1989–2006: 3.305 (95% CI: 2.763–3.951)
- 2007–2023: 2.677 (95% CI: 2.303–3.137)

All three historical confidence intervals excluded one, suggesting that
the summer concentration persisted throughout the study period.

Although the 1989–2006 period had the largest estimated rate ratio, the
confidence intervals overlapped. Formal comparisons between historical
periods would require additional statistical testing.

All 5,000 bootstrap replicates were valid in each analysis.

## 10. Discussion

This study investigated seasonal patterns in reported waterborne disease
outbreaks in the United States using 3,106 outbreak reports from 1971
through 2023.

The exploratory analysis identified a pronounced seasonal concentration,
with nearly half of all reported outbreaks occurring during June, July,
and August.

The chi-square goodness-of-fit test provided strong evidence that the
observed monthly distribution differed from the distribution expected
under a constant daily outbreak reporting frequency (X-squared = 989.65,
df = 11, p \< 0.001).

July had the largest contribution to the overall chi-square statistic,
while the three summer months collectively accounted for approximately
72.88% of the test statistic.

The overall summer-to-non-summer rate ratio was 2.728 (95% bootstrap CI:
2.459–3.032), indicating that the daily frequency of reported waterborne
outbreaks was approximately 2.73 times higher during summer.

### 10.1 Differences across Water Exposure Types

Seasonal concentration differed across water exposure categories.

Untreated recreational water exhibited the strongest summer
concentration, with 84.76% of its reported outbreaks occurring during
summer.

The estimated summer-to-non-summer rate ratio was 16.52 for untreated
recreational water, compared with 2.50 for treated recreational water
and 2.02 for drinking water.

These descriptive findings suggest that recreational water exposure,
particularly untreated recreational water, may contribute to the
observed seasonal concentration.

Increased participation in recreational water activities during warmer
months is one possible explanation. However, the available data do not
directly establish this mechanism.

### 10.2 Historical Consistency of Seasonal Patterns

The summer-to-non-summer rate ratios remained above one across all three
historical periods.

Their respective estimates were 2.328, 3.305, and 2.677, with all 95%
bootstrap confidence intervals excluding one.

These findings support the persistence of summer concentration
throughout the study period.

Although the most recent period had the highest absolute reporting
frequencies, the strongest relative seasonal association was observed
during 1989–2006.

This distinction highlights the importance of considering both absolute
reporting frequencies and relative seasonal patterns.

### 10.3 Statistical Implications

The monthly outbreak counts exhibited considerable overdispersion
relative to a homogeneous Poisson distribution, with a variance-to-mean
ratio of 4.66.

The empirical distribution also contained more zero counts and a longer
right tail than the fitted Poisson distribution.

Year-level bootstrap resampling was therefore used to quantify
uncertainty in the estimated rate ratios without requiring a homogeneous
Poisson count model.

This approach preserved the seasonal structure within individual
calendar years.

### 10.4 Limitations

Several limitations should be considered when interpreting the results.

First, the analysis was based on reported outbreak records rather than
all actual waterborne disease outbreaks. Underreporting and differences
in reporting completeness may affect the observed patterns.

Second, surveillance practices and reporting systems may have changed
throughout the study period, particularly given the long observation
period from 1971 to 2023.

Third, the analysis used calendar days as the observation-time
denominator. Information on the number of individuals exposed to
different water sources was unavailable. Therefore, the estimated rate
ratios represent relative outbreak reporting frequencies rather than
individual infection risk ratios.

Fourth, environmental conditions, water usage, population
characteristics, and other potential confounding factors were not
directly examined. The observed seasonal associations should not be
interpreted as causal relationships.

Fifth, the chi-square goodness-of-fit test assumes an appropriate
independent-event framework. Potential dependence among outbreak reports
may affect conventional statistical inference.

Finally, the year-level bootstrap preserves within-year seasonal
structure but may not fully account for dependence or systematic changes
between calendar years. Its confidence intervals depend on the
suitability of the resampling assumptions.

### 10.5 Future Directions

Future research could incorporate environmental variables, geographic
information, temperature, precipitation, and population exposure data to
investigate potential mechanisms underlying seasonal outbreak patterns.

More detailed comparisons across water exposure types and geographic
regions could help identify specific sources of seasonal variation.

Alternative count models, such as negative binomial regression, could
also be explored to account for overdispersion while incorporating
relevant temporal and environmental covariates.

## 11. Conclusion

This study identified substantial seasonal variation in reported
waterborne disease outbreaks in the United States from 1971 to 2023.

Summer accounted for 47.88% of the reported outbreaks, despite
representing approximately one-quarter of the calendar year.

The daily outbreak reporting frequency during summer was approximately
2.73 times that during non-summer months (95% bootstrap CI: 2.46–3.03).

Seasonal concentration was particularly pronounced for untreated
recreational water outbreaks.

The summer concentration was also observed across all three historical
periods, suggesting a persistent seasonal pattern in reported outbreaks.

These findings should be interpreted as reporting patterns rather than
causal effects of season or direct estimates of individual infection
risk.

Overall, this study demonstrates how descriptive statistics, probability
distributions, hypothesis testing, rate ratios, and bootstrap confidence
intervals can be applied to a real-world public health surveillance
dataset.

## References

Hlavsa, Michele C., Samaria K. Aluko, Allison D. Miller, et al. 2021.
“Outbreaks Associated with Treated Recreational Water – United States,
2015–2019.” *MMWR Morbidity and Mortality Weekly Report* 70 (20):
733–38. <https://doi.org/10.15585/mmwr.mm7020a1>.

Vanden Esschert, Kayla L., Mia C. Mattioli, Elizabeth D. Hilborn, et al.
2020. “Outbreaks Associated with Untreated Recreational Water –
California, Maine, and Minnesota, 2018–2019.” *MMWR Morbidity and
Mortality Weekly Report* 69 (25): 781–83.
<https://doi.org/10.15585/mmwr.mm6925a3>.
