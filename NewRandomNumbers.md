# NewRandomNumbers

Home > [Math Functions](Math-Functions) > NewRandomNumbers

## Summary

Generates a sorted list of distinct random integers up to a specified maximum value, using a seed for reproducibility.

## Syntax

```powerquery
NewRandomNumbers(sample as number, seed as number, max as number) as list
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| sample | number | Yes | Number of random values to generate initially. Actual result may be fewer after deduplication and filtering. |
| seed | number | Yes | Seed value for the random number generator. The same seed always produces the same results. |
| max | number | Yes | Maximum value for generated numbers (inclusive). |

## Returns

A `list` of distinct random integers sorted in ascending order, each between 0 and `max`.

## Example

```powerquery
NewRandomNumbers(10, 12345, 100)
```

Result:

```text
{7, 8, 17, 27, 51, 52, 74, 78, 80, 83}
```

## Notes

Because duplicates are removed and values above `max` are filtered out, the returned list may contain fewer items than the `sample` parameter specifies.

Uses `List.Random` internally with the provided seed.

## Related Functions

- [AddRandomNumber](AddRandomNumber)
- [GetFactors](GetFactors)

## Navigation

- [Back to Math Functions](Math-Functions)
- [Back to Home](Home)
