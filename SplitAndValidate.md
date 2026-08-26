# SplitAndValidate

Home > [String Functions](String-Functions) > SplitAndValidate

## Summary

Splits a text value using a delimiter and applies named pattern rules to each resulting segment, returning a validation results table.

## Syntax

```powerquery
SplitAndValidate(string as text, delimiter as text, rules as list) as table
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| string | text | Yes | The text string to split. |
| delimiter | text | Yes | The delimiter to split on. |
| rules | list | Yes | A list of records, each with a Name (text) and a Pattern (function that accepts a text value and returns logical). |

## Returns

A 	able with three columns:
- Name (text): The rule name for each segment.
- Value (text): The split segment value.
- Success (logical): 	rue if the pattern matched, alse otherwise.

When all patterns pass, every row shows Success = true. When any pattern fails, each row shows its individual result.

## Example

`powerquery
SplitAndValidate(
  "AB,CD",
  ",",
  {
    [Name = "Part1", Pattern = each _ = "AB"],
    [Name = "Part2", Pattern = each _ = "CD"]
  }
)
`

Result:

```text
Name   Value  Success
Part1  AB     true
Part2  CD     true
```

`powerquery
SplitAndValidate(
  "AB,XY",
  ",",
  {
    [Name = "Part1", Pattern = each _ = "AB"],
    [Name = "Part2", Pattern = each _ = "CD"]
  }
)
`

Result:

```text
Name   Value  Success
Part1  AB     true
Part2  XY     false
```

## Notes

The number of rules must match the number of segments produced by splitting the string.

## Related Functions

- [ConvertListToText](ConvertListToText)
- [ConvertToMaskedText](ConvertToMaskedText)

## Navigation

- [Back to String Functions](String-Functions)
- [Back to Home](Home)
