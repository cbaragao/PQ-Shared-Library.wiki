# GetLinearModelCoefficients

Home > [R Functions](R-Functions) > GetLinearModelCoefficients

## Summary

Uses R to perform generalized linear model (GLM) regression analysis and returns model coefficients with statistical significance indicators.

## Syntax

```powerquery
GetLinearModelCoefficients(df as table, independent as text, dependent as text, family as text) as table
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| df | table | Yes | Input dataset table. |
| independent | text | Yes | Name of the independent variable column (predictor). Accepts R formula syntax for multiple variables (e.g., "Age + Income"). |
| dependent | text | Yes | Name of the dependent variable column (outcome). |
| family | text | Yes | GLM family: "binomial" for logistic regression, "gaussian" for linear regression. |

## Returns

A 	able with columns: Variable, Estimate, Std_Error, Z_value, P_value, Significant (logical, true if p-value ≤ 0.05).

## Example

```powerquery
GetLinearModelCoefficients(MyTable, "Age", "Outcome", "binomial")
```

Result:

```text
Table with coefficient statistics for intercept and Age variable
```

## Notes

**Requires R integration** to be configured in Power Query / Power BI.

Executes glm() and summary() in R, returning summary as a formatted table.

## Related Functions

- [InvokeLogitPrediction](InvokeLogitPrediction)

## Navigation

- [Back to R Functions](R-Functions)
- [Back to Home](Home)
