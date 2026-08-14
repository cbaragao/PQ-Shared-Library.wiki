# TestBenford

Home > [Math Functions](Math-Functions) > TestBenford

## Summary

Tests whether a number follows Benford''s Law by calculating the expected probability for the first three digits.

## Syntax

```powerquery
TestBenford(num as number, optional culture as nullable text) as record
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| num | number | Yes | The number to test against Benford''s Law. |
| culture | text | No | Culture string for text conversion. Defaults to `"en-US"`. |

## Returns

A `record` with three fields:
- `Digit_One` (number): Expected probability for the first leading digit.
- `Digit_Two` (number): Expected probability for the first two leading digits. `null` if `num` has fewer than 2 digits.
- `Digit_Three` (number): Expected probability for the first three leading digits. `null` if `num` has fewer than 3 digits.

## Example

```powerquery
TestBenford(123)
```

Result:

```text
[Digit_One = 0.30103, Digit_Two = 0.03476, Digit_Three = 0.00352]
```

```powerquery
TestBenford(5)
```

Result:

```text
[Digit_One = 0.07918, Digit_Two = null, Digit_Three = null]
```

## Notes

Benford''s Law states that in many naturally occurring datasets, the leading digit `d` appears with probability `log10(1 + 1/d)`. For example, `1` appears as the first digit ~30% of the time.

This function is useful for fraud detection and data quality analysis.

## Related Functions

- [GetFactors](GetFactors)
- [GetConfidenceInterval](GetConfidenceInterval)

## Navigation

- [Back to Math Functions](Math-Functions)
- [Back to Home](Home)
