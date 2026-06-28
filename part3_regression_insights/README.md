# Part 3: Regression-Based Business Insights & Model Interpretation

## Business Problem Summary

The objective of this project is to identify the business factors associated with monthly sales across retail stores using regression analysis. The analysis helps management understand how different operational variables influence sales performance and supports data-driven business decision-making.

---

# Dataset Description

The dataset contains monthly business performance information for multiple retail stores.

The dataset includes variables such as:

- Store ID
- Month
- Region
- Store Type
- Marketing Spend
- Footfall
- Average Discount Percentage
- Staff Count
- Inventory Availability Percentage
- Competitor Distance
- Holiday Flag
- Customer Rating
- Monthly Sales
- Monthly Profit

---

# Dependent Variable

- Monthly Sales

---

# Independent Variables

The following variables were considered during regression analysis:

- Marketing Spend
- Footfall
- Average Discount Percentage
- Customer Rating
- Region (Dummy Variable)

Other variables were reviewed during data understanding but were not included in the final regression model.

---

# Regression Approach

The analysis included:

1. Dataset understanding and preparation
2. Data cleaning and validation
3. Creation of dummy variables for categorical data
4. Two Simple Linear Regression models
5. One Multiple Linear Regression model
6. Model comparison
7. Prediction and residual analysis
8. Business interpretation and recommendations

---

# Dummy Variable Approach

The categorical variable **Region** was converted into dummy variables.

Created dummy variables:

- Region_East
- Region_North
- Region_South

The **West** region was selected as the reference category and therefore was not included in the regression model to avoid the Dummy Variable Trap.

---

# Model Comparison Summary

Three regression models were developed.

| Model                               | R-Squared |
| ----------------------------------- | --------: |
| Simple Regression (Footfall)        |    0.7363 |
| Simple Regression (Marketing Spend) |    0.1672 |
| Multiple Regression                 |    0.7926 |

The Multiple Regression model achieved the highest R-Squared value and was selected as the final model.

---

# Final Model Selected

The Multiple Regression model was selected because it provides the highest explanatory power and considers multiple business variables simultaneously.

The final model includes:

- Marketing Spend
- Footfall
- Average Discount Percentage
- Customer Rating
- Region_North (Dummy Variable)

---

# Business Recommendation

Based on the analysis:

- Increase customer footfall through targeted marketing and customer engagement activities.
- Continue investing in effective marketing campaigns.
- Review discount strategies carefully to balance sales growth and profitability.
- Monitor customer satisfaction while conducting further analysis of customer rating trends.
- Use regression analysis as a decision-support tool rather than the sole basis for business decisions.

---

# Assumptions

- The provided dataset is complete and representative of business operations.
- Linear relationships exist between dependent and independent variables.
- Regression assumptions are reasonably satisfied for this analysis.
- The selected variables adequately represent the available business information.

---

# Limitations

- Regression identifies association but does not establish causation.
- Some important business variables may not be included in the dataset.
- External market conditions and seasonal factors were not considered.
- Results depend on the quality of the available data.

---

# Tools Used

- Microsoft Excel
- Excel Data Analysis ToolPak
- Pivot Tables
- Regression Analysis
- GitHub

---



# Screenshots Included

The repository contains the following screenshots:

- simple_regression_output.png
- multiple_regression_output.png
- residuals_preview.png
- model_comparison_preview.png

These screenshots provide evidence of regression analysis, model comparison, and residual analysis completed during the project.

---

# Conclusion

This project demonstrates how regression analysis can be applied to identify factors associated with monthly sales in a retail business. The Multiple Regression model provided the strongest explanatory power and highlighted Footfall and Marketing Spend as the most influential variables. These insights can support management in making informed, data-driven business decisions while considering the limitations of statistical models.
