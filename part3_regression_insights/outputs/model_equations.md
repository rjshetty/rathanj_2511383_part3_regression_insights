
# Regression Model Equations

## Objective

The objective of the regression analysis was to identify the business factors that are most strongly associated with monthly sales and develop predictive models for business decision-making.

---

# Simple Regression Model 1

## Dependent Variable

Monthly Sales

## Independent Variable

Footfall

## Regression Equation

Monthly Sales = 446410.58 + (35.68 × Footfall)

## Interpretation

- Intercept (446410.58)

  - Represents the estimated monthly sales when footfall is zero.
- Footfall Coefficient (35.68)

  - Every additional customer visiting the store is associated with an increase of approximately 35.68 units in monthly sales.
- R-Squared

  - 0.7363
- Business Meaning

  - Footfall is a strong predictor of monthly sales and explains approximately 73.63% of the variation in sales.

---

# Simple Regression Model 2

## Dependent Variable

Monthly Sales

## Independent Variable

Marketing Spend

## Regression Equation

Monthly Sales = 560777.35 + (2.13 × Marketing Spend)

## Interpretation

- Intercept (560777.35)

  - Represents estimated monthly sales when marketing spend is zero.
- Marketing Spend Coefficient (2.13)

  - Every additional unit spent on marketing is associated with an increase of approximately 2.13 units in monthly sales.
- R-Squared

  - 0.1672
- Business Meaning

  - Marketing spend positively influences sales but explains only 16.72% of the variation in monthly sales.

---

# Multiple Regression Model

## Dependent Variable

Monthly Sales

## Independent Variables

- Marketing Spend
- Footfall
- Average Discount Percentage
- Customer Rating
- Region_North (Dummy Variable)

## Regression Equation

Monthly Sales =
405727.30

+ (1.15 × Marketing Spend)
+ (33.86 × Footfall)
  − (77051.52 × Avg Discount %)
  − (6941.65 × Customer Rating)
+ (3630.64 × Region_North)

---

# Coefficient Interpretation

### Intercept

Estimated monthly sales when all independent variables are zero.

---

### Marketing Spend

Positive coefficient.

Higher marketing expenditure is associated with higher monthly sales while keeping other variables constant.

---

### Footfall

Positive coefficient.

Footfall is the strongest predictor in the model. More customers visiting the store generally leads to higher monthly sales.

---

### Average Discount Percentage

Negative coefficient.

Higher discount percentages are associated with lower monthly sales after controlling for other variables. However, this variable should be interpreted carefully because its p-value is slightly above the conventional significance level.

---

### Customer Rating

Negative coefficient.

The model shows a statistically significant negative relationship. This result may reflect interactions with other variables or characteristics of the dataset and should not be interpreted as a direct causal relationship.

---

### Region_North

Positive coefficient.

Stores located in the North region have slightly higher predicted sales than the reference category. However, the variable is not statistically significant and therefore should not be over-interpreted.

---

# Dummy Variable Explanation

The categorical variable **Region** was converted into dummy variables for regression analysis.

The following dummy variables were created:

- Region_East
- Region_North
- Region_South

The **West** region was selected as the **reference category** and therefore was not included in the regression model.

When all region dummy variables equal 0, the observation belongs to the West region.

This approach avoids the Dummy Variable Trap and allows valid coefficient estimation.

---

# Final Model Selected

The Multiple Regression model was selected as the final model because:

- It achieved the highest R-Squared value (0.7926).
- It explains approximately 79.26% of the variation in monthly sales.
- It incorporates multiple business drivers simultaneously.
- It provides stronger business insights than either simple regression model.
- It is the most suitable model for supporting business decision-making.
