# Major Power Outage Analysis
Analysis of major U.S. power outages dataset for a UCSD DSC-80 class project

# Introduction
Power outages can disrupt everyday life and leave large numbers of customers without electricity. However, not all outages are equally severe. Some outages affect relatively few customers or are restored quickly, while others can affect large populations, result in substantial electricity demand losses, and last for extended periods.

This project uses a dataset of major power outages in the United States from January 2000 to July 2016, from Purdue University's Laboratory for Advancing Sustainable Critical Infrastructure. The original dataset contains 1,534 observations and 56 columns, with each observation representing one major power outage. The dataset includes information about outage duration, affected customers, estimated demand loss, outage causes, geographic location, and climate conditions.

My project is centered around the following question: What are the characteristics of major power outages with higher severity?

 I will focus specifically on the duration of a power outage as a measure of severity when building my predictive model. I also investigate whether characteristics such as outage cause, location, time of year, and climate conditions are associated with more severe outages.
The following columns are particularly relevant to my investigation:

| Column | Description |
|---|---|
| `OUTAGE.DURATION` | Duration of the outage, measured in minutes. |
| `CUSTOMERS.AFFECTED` | Number of customers affected. |
| `DEMAND.LOSS.MW` | Estimated electricity demand lost, measured in megawatts. |
| `CAUSE.CATEGORY` | General category describing the cause. |
| `CAUSE.CATEGORY.DETAIL` | More specific description of cause category. |
| `YEAR` | Year in which the outage began. |
| `MONTH` | Month in which the outage began. |
| `OUTAGE.START.DATE` | Date when the outage began. |
| `OUTAGE.START.TIME` | Time when the outage began. |
| `CLIMATE.REGION` | Climate region associated with the outage location. |
| `CLIMATE.CATEGORY` | Climate category associated with the time period. |
| `ANOMALY.LEVEL` | Oceanic Niño Index anomaly level. |
| `U.S._STATE` | State in which the outage occurred. |
| `NERC.REGION` | NERC reliability region associated with the outage. |
| `POPULATION` | Population of the state associated with the outage. |
| `POPPCT_URBAN` | Percentage of the state's population living in urban areas. |
| `POPPCT_UC` | Percentage of the state's population living in urban clusters. |
| `POPDEN_URBAN` | Population density in urban areas. |
| `POPDEN_UC` | Population density in urban clusters. |
| `POPDEN_RURAL` | Population density in rural areas. |


# Data Cleaning and Exploratory Data Analysis
## Cleaning
I first cleaned the dataset by removing irrelevant columns and retaining variables relevant to investigating power outage severity, geographic characteristics, climate conditions, and outage timing.

I made several additional changes to prepare the data for analysis:
1. Removed observations with missing outage start dates. I removed 9 observations that were missing their outage start dates. These observations were also missing their month, climate category, and anomaly level. Since these variables are important for examining temporal and climate-related patterns, and their values could not be reliably recovered, I excluded these observations. This reduced the dataset from 1,534 to 1,525 observations.
2. Combined date and time columns. I combined OUTAGE.START.DATE and OUTAGE.START.TIME into a single datetime column called OUTAGE.START. I did the same with OUTAGE.RESTORATION.DATE and OUTAGE.RESTORATION.TIME, creating OUTAGE.RESTORATION. I then dropped the original date and time columns because their information was preserved in the new datetime columns. This made it easier to analyze outage timing and calculate duration-related features.
3. Handled missing outage durations. There were 49 missing values in OUTAGE.DURATION, corresponding to observations with missing restoration dates and times. Since outage duration could not be determined without restoration timestamps, I retained these missing values rather than imputing estimates. These observations could still be used in analyses involving other available variables, but were excluded from analyses and models requiring outage duration.
4. Retained missing values in secondary electricity-related variables. Eleven electricity-related columns contained 13 missing observations, all corresponding to July 2016 across different states. Since these variables were secondary to my research question, I kept the missing values rather than introducing potentially inaccurate estimates through imputation.
5. Handled missing population-density values. I examined the missing population-density values for the District of Columbia. Since the population-density information was based on geographic characteristics rather than changing annually, I used external sources to determine appropriate values. I filled POPDEN_RURAL with 0 because the District of Columbia has no rural population, but retained the missing value in POPDEN_UC because it has no urban clusters. This distinction was important because zero represents an actual absence of rural population, whereas the urban-cluster density was not applicable.
I also retained missing values in CUSTOMERS.AFFECTED, DEMAND.LOSS.MW, and CAUSE.CATEGORY.DETAIL. These values were not automatically replaced because their absence could reflect how information was collected or recorded. For example, the availability of specific cause details varied substantially across outage categories, with some categories having no recorded details at all. Imputing these values could introduce inaccurate information and distort the results.

|   OBS |   YEAR |   MONTH | U.S._STATE   | CAUSE.CATEGORY     | OUTAGE.START        | OUTAGE.RESTORATION   |   OUTAGE.DURATION |   CUSTOMERS.AFFECTED |   DEMAND.LOSS.MW |
|------:|-------:|--------:|:-------------|:-------------------|:--------------------|:---------------------|------------------:|---------------------:|-----------------:|
|     1 |   2011 |       7 | Minnesota    | severe weather     | 2011-07-01 17:00:00 | 2011-07-03 20:00:00  |              3060 |                70000 |              nan |
|     2 |   2014 |       5 | Minnesota    | intentional attack | 2014-05-11 18:38:00 | 2014-05-11 18:39:00  |                 1 |                  nan |              nan |
|     3 |   2010 |      10 | Minnesota    | severe weather     | 2010-10-26 20:00:00 | 2010-10-28 22:00:00  |              3000 |                70000 |              nan |
|     4 |   2012 |       6 | Minnesota    | severe weather     | 2012-06-19 04:30:00 | 2012-06-20 23:00:00  |              2550 |                68200 |              nan |
|     5 |   2015 |       7 | Minnesota    | severe weather     | 2015-07-18 02:00:00 | 2015-07-19 07:00:00  |              1740 |               250000 |              250 |

## Exploratory Data Analysis
### Univariate Analysis
First I looked at the distribution of Outage Duration.
<iframe
  src="assets/outage-duration.html"
  width="100%"
  height="500"
  frameborder="0">
</iframe>
The distribution of outage duration is strongly right-skewed, with most outages lasting for relatively short periods and a small number lasting substantially longer. 

Next, I looked at the distribution of customers affected. 
<iframe
  src="assets/customers-affected.html"
  width="100%"
  height="500"
  frameborder="0">
</iframe>
The number of customers affected is also strongly right-skewed. Most outages affect relatively fewer customers, while a small number affect millions, indicating that the scale of customer disruption varies substantially between outages.

Both histograms use a logarithmic scale on the y-axis (count) to make the distribution of less frequent observations easier to see. Since most observations are concentrated in the lower-value bins, a log scale allows the smaller counts in the tails to remain visible rather than being compressed near zero.
### Bivariate Analysis
I examined the relationship between outage duration and the number of customers affected. I expected a positive relationship, since outages affecting more customers probably require more time to restore. However, there is considerable variability in the number of customers affected across outage durations. Most observations are concentrated around 10,000 to a few hundred thousand affected customers, although some outages affect substantially more. This suggests that the number of customers affected and outage duration capture different aspects of outage severity, and a longer outage does not necessarily affect more customers.
<iframe
  src="assets/duration-customers.html"
  width="100%"
  height="500"
  frameborder="0">
</iframe>
I used logarithmic scales on both axes because outage duration and the number of customers affected are highly skewed, with a small number of extreme observations. 

### Interesting Aggregates
I grouped outages by cause category and calculated the number of observations, median duration, and mean duration for each category. There are substantial differences in outage duration across causes, such as Severe weather versus International attack. These differences suggest that the cause of an outage is associated with its duration.

| CAUSE.CATEGORY                |   count |   median |      mean |
|:------------------------------|--------:|---------:|----------:|
| equipment failure             |      55 |    221   |  1816.91  |
| fuel supply emergency         |      38 |   3960   | 13484     |
| intentional attack            |     403 |     56   |   429.98  |
| islanding                     |      44 |     77.5 |   200.545 |
| public appeal                 |      69 |    455   |  1468.45  |
| severe weather                |     744 |   2460   |  3883.99  |
| system operability disruption |     123 |    215   |   728.87  |

## Missingness Dependency
I investigated whether missingness in CUSTOMERS.AFFECTED was associated with other variables in the dataset. First, I compared outage durations between observations where CUSTOMERS.AFFECTED was missing and observations where it was available.
The observed difference in median outage duration was −1,113 minutes, with a p-value of approximately 0.0001. At a significance level of 0.05, I reject the null hypothesis that the two groups have equal median outage durations. This provides evidence that missingness in CUSTOMERS.AFFECTED is associated with outage duration, suggesting that the missingness is not completely random.
<iframe
  src="assets/missing-customers.html"
  width="100%"
  height="500"
  frameborder="0">
</iframe>

I also tested whether missingness in CUSTOMERS.AFFECTED was associated with MONTH. The resulting p-value was approximately 0.206, so I failed to reject the null hypothesis. I did not find statistically significant evidence of a relationship between the month and whether customer information was missing.

## Hypothesis Testing
I will be finding out if severe weather outages tend to affect a different number of customers than outages caused by other factors.
**Null hypothesis**: The median number of customers affected is the same for severe-weather outages and non-severe-weather outages.
**Alternative hypothesis**: The median number of customers affected differs between severe-weather outages and non-severe-weather outages.
**Test statistic**: Difference in medians. Specifically, median customers affected by severe weather outage - median customers affected by non-severe weather outage. 

I chose the median because the number of customers affected is strongly right skewed, making it less sensitive to extreme values than the mean. I chose a significance level of 0.05, the conventional threshold for hypothesis testing, to balance the risk of incorrectly rejecting a true null hypothesis with the ability to detect a statistically significant difference.

The observed difference in medians was 110,433 customers, with a p-value of approximately 0.0001. Since the p-value is below the significance level of 0.05, I reject the null hypothesis. There is strong statistical evidence that severe-weather outages and non-severe-weather outages differ in their median number of affected customers.  


## Framing a Prediction Problem
I chose to predict the duration of a power outage using information available at the time the outage begins. This is a regression problem, since the response variable, OUTAGE.DURATION, is a continuous numerical value. I chose outage duration because it is one measure of outage severity: longer outages generally represent more prolonged disruptions to electricity service. This prediction problem also connects to my overall research question by examining which characteristics are associated with more severe outages.

I assume that predictions are made when an outage begins. Therefore, I exclude variables that would not be known at that point, such as OUTAGE.RESTORATION, CUSTOMERS.AFFECTED, and DEMAND.LOSS.MW. I assume that CAUSE.CATEGORY is known at the time of prediction, although in practice the cause may not always be identified immediately.

I evaluate my models using root mean squared logarithmic error, or RMSLE. Outage duration is strongly right skewed, with a small number of extremely long outages. Therefore, using the logarithm of the response variable reduces the influence of extreme values and emphasizes relative prediction errors rather than absolute differences in duration. I chose this metric because I want the model to make useful predictions across outages of different durations, rather than having a few exceptionally long outages control its predictions. 

## Baseline Model
For my baseline model, I used a linear regression model with five features: YEAR(Ordinal), U.S._STATE(Nominal), NERC.REGION(Nominal), MONTH(Ordinal), and POPDEN_URBAN(quantitative). 
I used one-hot encoding to transform the four categorical features (YEAR, U.S._STATE, NERC.REGION, and MONTH) into numerical variables that could be used by the linear regression model. I left POPDEN_URBAN as it was as. I implemented the preprocessing and model training together in a single sklearn Pipeline. 
I evaluated the model on a held-out test set using mean absolute error (MAE) and R², calculated on the logarithmic scale of outage duration. The model achieved a log-scale MAE of approximately 1.994 and a log-scale R² of approximately 0.236.
I consider this a reasonable baseline, but a weak predictive model.  Its R² indicates that it explains approximately 23.6% of the variation in log outage duration on the test set. This means that most of the variation is left unexplained, and suggests that the selected features and linear regression model do not capture all the factors associated with outage duration. 

## Final Model
My final model incorporated the following features: YEAR, MONTH, U.S._STATE, NERC.REGION, CLIMATE.CATEGORY, CAUSE.CATEGORY, POPDEN_URBAN, START.HOUR, IS.WEEKEND, and IS_PEAK_HURRICANE_SEASON. I used a RandomForestRegressor and achieved a log scaled MAE of 1.356 and a log scaled R² of 0.568 on the test set.

I added CLIMATE.CATEGORY because different climate conditions may be associated with different weather patterns and outage restoration challenges. I added CAUSE.CATEGORY because different causes of outages may require different repairs and restoration times. I also engineered IS_PEAK_HURRICANE_SEASON to represent seasonal weather patterns, START.HOUR to account for differences in response conditions throughout the day, and IS.WEEKEND to account for potential differences in staffing and repair operations on weekends.

I used GridSearchCV to tune the hyperparameters of my RandomForestRegressor. The best parameters were:

- max_depth: None

- max_features: 'sqrt'

- min_samples_leaf: 1

- min_samples_split: 2

- n_estimators: 100

The tuned model performed slightly worse on the test set, so I retained the original untuned model as the final model because it achieved better performance on unseen data. 
Compared to my baseline linear regression model, which had a log scaled MAE of 1.994 and a log scaled R² of 0.236, my final model achieved a lower error and higher R². This indicates that the final model performed better at predicting outage duration.

## Fairness Analysis
For my fairness analysis, I compared the model's performance on severe-weather outages versus outages caused by other factors. I chose these groups because different outage causes may involve different restoration challenges, and severe weather can involve widespread damage and more complicated restoration efforts. I investigated whether my model predicted outage duration less accurately for one group. 
I used root mean squared logarithmic error (RMSLE) to measure prediction error. 

**Null hypothesis:** The model has approximately equal RMSLE for both groups, and any observed difference is due to random chance. **Alternative hypothesis:** The model has a higher RMSLE for severe-weather outages than for other outages.

I used the difference in RMSLE (severe weather group - other causes group) as my test statistic and performed a permutation test with 10,000 trials and a significance level of 0.05. 

The observed difference in RMSLE was approximately −0.626, and the resulting p-value was approximately 0.9994. Since the p-value is greater than 0.05, I failed to reject the null hypothesis. Therefore, I did not find statistically significant evidence that my model performs worse on severe-weather outages than on other outages. 
