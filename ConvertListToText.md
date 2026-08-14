# ConvertListToText

Home > [String Functions](String-Functions) > ConvertListToText

## Summary

Converts the values in a list to text and combines non-null, non-empty values using the supplied separator.

## Syntax

```powerquery
ConvertListToText(list as list, separator as text) as text
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| list | list | Yes | The list of values to convert and combine. |
| separator | text | Yes | The delimiter to place between each value. |

## Returns

A 	ext string containing all non-null, non-empty values from the list joined by the separator.

## Example

```powerquery
ConvertListToText({"Seattle", "WA"}, ", ")
```

Result:

```text
Seattle, WA
```

```powerquery
ConvertListToText({"Seattle", null, "", "WA"}, ", ")
```

Result:

```text
Seattle, WA
```

## Notes

Null and empty string values are automatically filtered out before combining.

## Related Functions

- [ConvertToEncodedText](ConvertToEncodedText)
- [SplitAndValidate](SplitAndValidate)

## Navigation

- [Back to String Functions](String-Functions)
- [Back to Home](Home)
