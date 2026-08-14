# CalculateEWMA

Home > [Math Functions](Math-Functions) > CalculateEWMA

## Summary

Computes the Exponential Weighted Moving Average (EWMA) for a list of numeric values at a specified index using a smoothing factor.

## Syntax

```powerquery
CalculateEWMA(alpha as number, values as list, index as number) as number
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| alpha | number | Yes | Smoothing factor between 0 and 1. Higher values give more weight to recent observations. |
| values | list | Yes | List of numeric values to calculate EWMA for. |
| index | number | Yes | Zero-based index position to return the EWMA value for. |

## Returns

A `number` — the EWMA value at the specified index position. The first EWMA value (index 0) equals the first value in the list unchanged.

## Example

```powerquery
CalculateEWMA(0.3, {10, 12, 15, 11, 13}, 4)
```

Result:

```text
12.0508
```

```powerquery
CalculateEWMA(0.7, {100, 110, 105, 115, 108}, 2)
```

Result:

```text
105.6
```

```powerquery
CalculateEWMA(0.5, {25, 30, 28, 32}, 0)
```

Result:

```text
25
```

## Notes

EWMA formula: `EWMA[i] = alpha * value[i] + (1 - alpha) * EWMA[i-1]`

This function is designed to be called per row in a table using `Table.AddColumn` with the row index as the `index` parameter.

## Related Functions

- [GetConfidenceInterval](GetConfidenceInterval)

## Navigation

- [Back to Math Functions](Math-Functions)
- [Back to Home](Home)
