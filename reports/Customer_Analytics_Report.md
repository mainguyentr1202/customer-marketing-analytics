# Customer Intelligence & Marketing Campaign Effectiveness Analysis

## 1. Executive Summary

This project investigates customer purchasing behaviour, customer segmentation and historical marketing campaign response using Python and Power BI.

The analysis uses a customer-level dataset containing 2,240 records. Exploratory data analysis was conducted to examine customer demographics, product spending patterns, purchasing channels and campaign response behaviour.

K-Means clustering identified four distinct customer segments based on purchasing recency, purchase frequency and total spending. Predictive modelling compared Logistic Regression and Random Forest to assess their ability to distinguish historical campaign responders from non-responders.

The Random Forest model achieved a ROC-AUC score of 0.902 on the held-out test set, compared with 0.859 for Logistic Regression. However, Logistic Regression achieved higher recall at the selected classification threshold.

The findings provide a basis for more focused customer targeting and differentiated marketing strategies. The analysis is observational and does not establish causal campaign impact or financial return.
## 2. Key Analytical Findings

### 2.1 Product Spending

- Wine generated the highest recorded spending at 680,816.
- Meat products ranked second at 373,968.
- Wine and meat together accounted for approximately 75.7% of total recorded spending.
- The remaining product categories contributed considerably less.

### 2.2 Purchasing Channels

- Store purchases represented approximately 46.2% of recorded purchases.
- Web purchases represented approximately 32.6%.
- Catalogue purchases represented approximately 21.2%.

Store purchasing was the most frequently used channel. These figures measure purchase counts, not revenue or profitability.

### 2.3 Campaign Response

- 334 customers responded, representing 14.9% of the dataset.
- 1,906 customers did not respond, representing 85.1%.
- Responders had higher average spending and purchase frequency, and lower average recency than non-responders.

### 2.4 Customer Segmentation

K-Means identified four customer segments:

| Segment | Customers | Average Spending | Response Rate |
|---|---:|---:|---:|
| 0 | 596 | 1,006.61 | 26% |
| 1 | 507 | 79.09 | 14% |
| 2 | 518 | 105.05 | 4% |
| 3 | 619 | 1,070.34 | 14% |

Segment 0 demonstrated the highest historical campaign response rate. Segment 3 had the highest average spending but a lower response rate.

### 2.5 Predictive Modelling

Random Forest achieved a ROC-AUC of 0.902, compared with 0.859 for Logistic Regression.

Random Forest achieved a higher F1-score and precision, while Logistic Regression achieved higher recall at the selected classification threshold.

Recency was the strongest predictor according to permutation importance on the test dataset.

## 3. Business Recommendations

Prioritise Segment 0 for targeted campaign testing. Its historical response rate was the highest at 26%.

Investigate Segment 3 separately. These customers have high average spending but a lower response rate than Segment 0. Test different messaging and engagement strategies rather than assuming high spending guarantees campaign response.

Develop re-engagement strategies for Segment 2. Its 4% historical response rate suggests that broad campaign contact may be less effective for this group.

Use purchasing behaviour to inform product recommendations. Wine and meat represented the largest spending categories, making them useful candidates for cross-selling experiments.

Evaluate targeting thresholds against campaign economics. Model precision and recall should be balanced against contact costs and the value of successful responses.

## 4. Limitations

Historical response patterns do not demonstrate causal campaign effectiveness.

Campaign costs, profit margins and attributable revenue are unavailable.

The dataset contains customer-level observations rather than transaction-level records.

Predictive performance may change when applied to new customer populations or future campaigns.

Segment numbers represent cluster labels, not an inherent ranking of customer value.