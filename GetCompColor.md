# GetCompColor

Home > [UX Functions](UX-Functions) > GetCompColor

## Summary

Calculates the complementary (opposite) color for a given hex color code by inverting the RGB values.

## Syntax

```powerquery
GetCompColor(HEX as text, optional culture as nullable text) as text
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| HEX | text | Yes | Hex color code in #RRGGBB format. |
| culture | text | No | Culture string. Defaults to "en-US". |

## Returns

A 	ext hex color code in #RRGGBB format representing the complementary color.

## Example

```powerquery
GetCompColor("#E8DDB5")
```

Result:

```text
#17224A
```

```powerquery
GetCompColor("#FF0000")
```

Result:

```text
#00FFFF
```

## Notes

The complementary color is calculated by inverting each RGB component: 255 - R, 255 - G, 255 - B.

Complementary colors are opposite on the color wheel and produce high contrast — useful for text-on-background design decisions.

## Related Functions

- [GetRGBValue](GetRGBValue)
- [GetHexValue](GetHexValue)
- [GetLuminosity](GetLuminosity)

## Navigation

- [Back to UX Functions](UX-Functions)
- [Back to Home](Home)
