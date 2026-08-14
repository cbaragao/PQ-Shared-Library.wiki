# GetFactors

Home > [Math Functions](Math-Functions) > GetFactors

## Summary

Generates and returns a sorted list of all factors (divisors) of a given number.

## Syntax

```powerquery
GetFactors(num as number) as list
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| num | number | Yes | The number to find all factors for. |

## Returns

A `list` of numbers containing all factors of `num`, sorted in ascending order.

## Example

```powerquery
GetFactors(28)
```

Result:

```text
{1, 2, 4, 7, 14, 28}
```

```powerquery
GetFactors(100)
```

Result:

```text
{1, 2, 4, 5, 10, 20, 25, 50, 100}
```

## Notes

A factor is a number that divides evenly into `num` with no remainder. The function always includes `1` and `num` itself in the result.

## Related Functions

- [NewRandomNumbers](NewRandomNumbers)
- [TestBenford](TestBenford)

## Navigation

- [Back to Math Functions](Math-Functions)
- [Back to Home](Home)
