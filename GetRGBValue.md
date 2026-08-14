# GetRGBValue

Home > [UX Functions](UX-Functions) > GetRGBValue

## Summary

Converts a hexadecimal color code to comma-separated RGB values in the 0–255 range.

## Syntax

```powerquery
GetRGBValue(HEX as text, optional culture as nullable text) as text
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| HEX | text | Yes | Hex color code in #RRGGBB format. |
| culture | text | No | Culture string. Defaults to "en-US". |

## Returns

A 	ext string in the format "R,G,B" where each value is a decimal integer (0–255).

## Example

```powerquery
GetRGBValue("#FFFFFF")
```

Result:

```text
255,255,255
```

```powerquery
GetRGBValue("#FF0000")
```

Result:

```text
255,0,0
```

```powerquery
GetRGBValue("#E8DDB5")
```

Result:

```text
232,221,181
```

## Notes

This is the inverse of [GetHexValue](GetHexValue). Each hex digit pair is converted to decimal: (first_digit * 16) + second_digit.

## Related Functions

- [GetHexValue](GetHexValue)
- [GetCompColor](GetCompColor)
- [GetLuminosity](GetLuminosity)

## Navigation

- [Back to UX Functions](UX-Functions)
- [Back to Home](Home)
