# GetColorHue

Home > [UX Functions](UX-Functions) > GetColorHue

## Summary

Calculates the hue value (0–360 degrees) of a color from its hexadecimal code.

## Syntax

```powerquery
GetColorHue(HEX as text, optional culture as nullable text) as number
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| HEX | text | Yes | Hex color code in #RRGGBB format. |
| culture | text | No | Culture string for text conversion. Defaults to "en-US". |

## Returns

A 
umber representing the hue in degrees (0–360). Returns -1 for achromatic colors (black, white, or gray where R=G=B).

## Example

```powerquery
GetColorHue("#FF5733")
```

Result:

```text
10.588235294117647
```

```powerquery
GetColorHue("#FF0000")
```

Result:

```text
0
```

## Notes

Hue represents position on the color wheel: red ≈ 0°, green ≈ 120°, blue ≈ 240°.

This is the H component in the HSL (Hue, Saturation, Lightness) color model.

## Related Functions

- [GetLuminosity](GetLuminosity)
- [GetColorScheme](GetColorScheme)
- [GetRGBValue](GetRGBValue)

## Navigation

- [Back to UX Functions](UX-Functions)
- [Back to Home](Home)
