# AddRandomNumber

Home > [Table Functions](Table-Functions) > AddRandomNumber

## Summary

Adds a Random column to a table with reproducible random numbers generated using a seed value.

## Syntax

```powerquery
AddRandomNumber(t as table, seed as number) as table
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| t | table | Yes | The input table to add random numbers to. |
| seed | number | Yes | Seed value for the random number generator. The same seed always produces the same random numbers. |

## Returns

The input 	able with an additional Random column containing a reproducible random number (0–1) for each row.

## Example

```powerquery
AddRandomNumber(#table({"ID"}, {{1}, {2}, {3}}), 12345)
```

Result:

```text
ID  Random
1   0.729
2   0.315
3   0.892
```

## Notes

Uses List.Random with the provided seed for deterministic output. This makes random numbers consistent across refreshes, enabling repeatable sampling or shuffling.

Internally adds a temporary __Index column to align rows with random values, then removes it.

## Related Functions

- [NewRandomNumbers](NewRandomNumbers)

## Navigation

- [Back to Table Functions](Table-Functions)
- [Back to Home](Home)
