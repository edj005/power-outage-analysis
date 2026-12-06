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
# Cleaning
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
