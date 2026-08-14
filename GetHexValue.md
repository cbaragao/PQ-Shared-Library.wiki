# GetHexValue

Home > [UX Functions](UX-Functions) > GetHexValue

## Summary

Converts RGB color values (0–255 range) to a hexadecimal color code in #RRGGBB format.

## Syntax

```powerquery
GetHexValue(red as number, green as number, blue as number, optional culture as nullable text) as text
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| red | number | Yes | Red channel value (0–255). |
| green | number | Yes | Green channel value (0–255). |
| blue | number | Yes | Blue channel value (0–255). |
| culture | text | No | Culture string. Defaults to "en-US". |

## Returns

A 	ext hex color code in #RRGGBB format.

## Example

```powerquery
GetHexValue(255, 255, 255)
```

Result:

```text
#FFFFFF
```

```powerquery
GetHexValue(255, 0, 0)
```

Result:

```text
#FF0000
```

```powerquery
GetHexValue(232, 221, 181)
```

Result:

```text
#E8DDB5
```

## Notes

This is the inverse of [GetRGBValue](GetRGBValue). Each RGB component is converted to two uppercase hexadecimal digits.

## Related Functions

- [GetRGBValue](GetRGBValue)
- [GetCompColor](GetCompColor)

## Navigation

- [Back to UX Functions](UX-Functions)
- [Back to Home](Home)
