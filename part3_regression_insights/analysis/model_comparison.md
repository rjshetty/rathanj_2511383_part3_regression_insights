
# Model Comparison

## Business Objective

The objective of this analysis was to identify the factors most strongly associated with monthly sales and compare different regression models to determine which model provides the best business insights for decision-making.

---

# Models Developed

Three regression models were developed during the analysis.

1. Simple Regression Model using Footfall
2. Simple Regression Model using Marketing Spend
3. Multiple Regression Model

---

# Model Comparison

| Model               | Dependent Variable | Independent Variables                                                    | R-Squared | Significant Variables                      | Business Usefulness                     |
| ------------------- | ------------------ | ------------------------------------------------------------------------ | --------- | ------------------------------------------ | --------------------------------------- |
| Simple Regression 1 | Monthly Sales      | Footfall                                                                 | 0.7363    | Footfall                                   | Strong predictor of monthly sales       |
| Simple Regression 2 | Monthly Sales      | Marketing Spend                                                          | 0.1672    | Marketing Spend                            | Moderate predictor of monthly sales     |
| Multiple Regression | Monthly Sales      | Marketing Spend, Footfall, Avg Discount %, Customer Rating, Region_North | 0.7926    | Footfall, Marketing Spend, Customer Rating | Best model for business decision-making |

---

# Model 1 - Simple Regression (Footfall)

### Dependent Variable

Monthly Sales

### Independent Variable

Footfall

### Results

- R-Squared = 0.7363
- Footfall coefficient = 35.68
- P-value = 4.75E-94

### Business Interpretation

The model indicates a strong positive relationship between footfall and monthly sales. Approximately 73.63% of the variation in monthly sales is explained by footfall alone. The extremely small p-value confirms that footfall is a statistically significant predictor of sales.

---

# Model 2 - Simple Regression (Marketing Spend)

### Dependent Variable

Monthly Sales

### Independent Variable

Marketing Spend

### Results

- R-Squared = 0.1672
- Marketing Spend coefficient = 2.13
- P-value = 2.48E-14

### Business Interpretation

Marketing spend has a positive relationship with monthly sales and is statistically significant. However, it explains only 16.72% of the variation in sales, making it a weaker predictor than footfall.

---

# Model 3 - Multiple Regression

### Dependent Variable

Monthly Sales

### Independent Variables

- Marketing Spend
- Footfall
- Average Discount Percentage
- Customer Rating
- Region_North (Dummy Variable)

### Results

- R-Squared = 0.7926
- Adjusted R-Squared = 0.7893

### Significant Variables

- Footfall
- Marketing Spend
- Customer Rating

### Variables Requiring Careful Interpretation

- Average Discount Percentage (P-value slightly above 0.05)
- Region_North (Not statistically significant)

### Business Interpretation

The Multiple Regression model explains approximately 79.26% of the variation in monthly sales. Footfall remains the strongest predictor of sales, followed by marketing spend. The model provides a more comprehensive understanding of sales performance because it considers multiple business factors simultaneously.

---

# Comparison of Model Performance

| Criteria            | Footfall Model | Marketing Model | Multiple Regression |
| ------------------- | -------------- | --------------- | ------------------- |
| Number of Variables | 1              | 1               | 5                   |
| R-Squared           | 0.7363         | 0.1672          | 0.7926              |
| Prediction Accuracy | High           | Moderate        | Highest             |
| Business Insight    | Good           | Moderate        | Excellent           |

---

# Limitations

- Regression analysis measures association and does not establish causation.
- Important business factors may not be included in the available dataset.
- Results depend on the quality and completeness of the data.
- Some predictor variables may be correlated, affecting coefficient interpretation.

---

# Final Model Selection

The Multiple Regression model was selected as the final model because it provides the highest explanatory power (R-Squared = 0.7926) and incorporates multiple business variables simultaneously. This makes it the most suitable model for supporting business decision-making and identifying the key metrics of monthly sales.
