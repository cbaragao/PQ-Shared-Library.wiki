# GetConfidenceInterval

Home > [Math Functions](Math-Functions) > GetConfidenceInterval

## Summary

Calculates the positive and negative confidence interval range based on a z-score, standard deviation, and population size.

## Syntax

```powerquery
GetConfidenceInterval(z as number, stdev as number, population as number, optional mode as nullable text) as record
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| z | number | Yes | Z-score corresponding to the desired confidence level (e.g., 1.96 for 95%). |
| stdev | number | Yes | Standard deviation of the data. |
| population | number | Yes | Size of the population or sample. |
| mode | text | No | `"s"` for sample (default, subtracts 1 from population) or `"p"` for full population. |

## Returns

A `record` with two fields:
- `positive` (number): Upper confidence interval boundary.
- `negative` (number): Lower confidence interval boundary (negative of positive).

## Example

```powerquery
GetConfidenceInterval(1.75, 4, 5000)
```

Result:

```text
[positive = 0.09900485, negative = -0.09900485]
```

```powerquery
GetConfidenceInterval(1.96, 2.5, 1000, "p")
```

Result:

```text
[positive = 0.1549516, negative = -0.1549516]
```

## Notes

Common z-scores: 1.645 (90%), 1.96 (95%), 2.576 (99%).

When mode is `"s"` (default), population is reduced by 1 to apply Bessel's correction for samples.

## Related Functions

- [CalculateEWMA](CalculateEWMA)
- [GetErlangC](GetErlangC)

## Navigation

- [Back to Math Functions](Math-Functions)
- [Back to Home](Home)
