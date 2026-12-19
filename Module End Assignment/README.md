# Social Media Engagement Analytics Using Python

**Python for Data Analytics: Module End Assignment**

This project analyses a social media dataset of 5,000 posts using Python to understand what affects engagement, and whether any content type, country or user group does clearly better than the others.

## Overview

The dataset covers posts from 2022 and 2023 and has 19 columns, including likes, comments, shares, impressions, watch time, user details (age, gender and country), the device used and the sentiment of each post.

The main result is that engagement is fairly even across groups. Most of the differences found were small, and no single factor strongly drives engagement.

## Repository Contents

| File | Description |
|---|---|
| `Module_end_Assignment_Final.ipynb` | Jupyter notebook with the full analysis, code, outputs, visualizations and explanations |
| `Module_End_Assignment_Documentation.pdf` | 2-page summary of the findings, insights, trends and patterns |

## Dataset

- **Records:** 5,000 posts
- **Columns:** 19
- **Period:** 2022–2023

[Download Dataset](https://raw.githubusercontent.com/GeethaGunasekaran1/Dataset_rep/main/social_media_engagement_5000.csv)

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- Google Colab

## Analysis Performed

1. **Data Loading and Setup**
   - Importing libraries
   - Loading the dataset
   - Checking data types
   - Converting dates

2. **Data Cleaning**
   - Handling missing values
   - Checking duplicates and outliers
   - Extracting hashtag counts
   - Standardizing sentiment labels

3. **Exploratory Data Analysis**
   - Dataset inspection
   - Summary statistics
   - Value counts
   - Correlation matrix
   - Group-wise analysis

4. **Feature Engineering**
   - Engagement score
   - Log transformation of likes
   - Hashtag count

5. **Statistical Analysis**
   - Mean, median and mode
   - Standard deviation and variance
   - Percentiles
   - Skewness and kurtosis

6. **Data Visualization**
   - 13 visualizations using Matplotlib, Seaborn and Plotly

7. **Final Insights**
   - Post type
   - Content category
   - Country
   - Age group
   - Verification status
   - Device
   - Sentiment
   - Best time of day

## Key Findings

- **Post Type:** Video posts had the highest average engagement score (12,665), while reels had the lowest (12,524).
- **Content Category:** Music recorded the highest average engagement score (12,789), while fashion recorded the lowest (12,356).
- **Country:** Brazil had the highest average engagement rate (1.54), while the USA had the lowest (0.58).
- **Age:** No consistent engagement pattern was observed across age groups.
- **Verification:** Non-verified accounts (12,644) had a higher average engagement score than verified accounts (12,309).
- **Device:** Mobile users recorded the longest average watch time (4,088 seconds).
- **Sentiment:** Negative posts had the highest average engagement score (12,731), while neutral posts had the lowest (12,448).
- **Best Time of Day:** Could not be determined because the dataset contained dates but no specific posting times.

## Key Insights

- Engagement rate showed the clearest relationship with impressions, with a negative correlation of **-0.23**.
- Differences across post types, content categories, sentiment and verification status were relatively small (approximately 1%–4%).
- Engagement rate was heavily skewed, with a mean of 0.96 compared to a median of 0.25.
- Country-wise averages should be interpreted carefully because a few extreme engagement values may influence the results.

## How to Run the Project

1. Open `Module_end_Assignment_Final.ipynb` in [Google Colab](https://colab.research.google.com/).
2. Download the dataset from the link provided above.
3. Upload `social_media_engagement_5000.csv` to the Colab session files.
4. Ensure the dataset is available at `/content/social_media_engagement_5000.csv`.
5. Run all notebook cells in sequence using **Runtime → Run all**.

### Required Libraries

```python
pandas
numpy
matplotlib
seaborn
plotly
