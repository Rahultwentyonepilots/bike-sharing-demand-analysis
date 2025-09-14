🚲 Bike Sharing Demand Analysis & Hypothesis Testing
📌 Project Overview

This project analyzes the Bike Sharing dataset (day.csv) to understand how seasonality, weather conditions, and holidays influence rental demand. Using Python, EDA, and statistical hypothesis testing, the study uncovers demand patterns, validates statistical assumptions, and provides business-oriented recommendations.

The analysis demonstrates proficiency in Python basics, exploratory data analysis, visualization, and statistical modeling — key skills for data analysis and decision-making.

🎯 Objectives

Perform exploratory data analysis (EDA) with descriptive statistics and visualizations.

Conduct hypothesis testing to validate assumptions:

Do holidays significantly affect demand?

Are there seasonal differences in rentals?

Is there a relationship between weather and demand?

Identify correlations between numeric features (temperature, humidity, windspeed).

Provide data-driven insights and business recommendations.

🛠️ Tools & Technologies

Programming Language: Python

Libraries: Pandas, NumPy, Matplotlib, Seaborn, SciPy, Statsmodels

Environment: Jupyter Notebook

📊 Analysis Workflow
1. Data Preparation

Imported and inspected dataset with .info(), .describe().

Standardized categorical variables (season, holiday, weather).

Handled missing values and created subsets for analysis.

2. Exploratory Data Analysis (EDA)

Descriptive statistics: mean, median, variance, skewness, kurtosis.

Visualizations: histograms, density plots, boxplots, scatterplots, heatmaps.

3. Hypothesis Testing

T-Test → Compared average rentals on holidays vs. non-holidays.

ANOVA → Tested seasonal differences in demand.

Chi-Square Test → Association between season and weather.

Correlation → Relationship between rentals, temperature, humidity, windspeed.

4. Business Insights

Summer and Fall had significantly higher demand.

Holiday demand differences were not statistically significant.

Poor weather reduced demand; strong association with season.

Temperature strongly correlated with rentals (+0.62).

📈 Key Findings & Recommendations

Fleet Planning: Increase availability in Summer & Fall to meet peak demand.

Holiday Promotions: Offer discounts or campaigns to increase holiday usage.

Weather Strategies: Provide incentives (e.g., rain gear, flexible pricing) during poor weather.

Dynamic Pricing: Use temperature-based pricing models to optimize revenue.

🚀 Future Enhancements

Build predictive models (Linear Regression, Random Forest).

Apply time-series forecasting for long-term demand prediction.

Integrate external data (public holidays, weather APIs).

Deploy results as an interactive dashboard (Streamlit/Power BI).