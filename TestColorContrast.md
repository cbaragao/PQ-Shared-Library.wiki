# TestColorContrast

Home > [UX Functions](UX-Functions) > TestColorContrast

## Summary

Tests whether two hex color codes have sufficient contrast based on the WCAG AA accessibility standard (minimum 4.5:1 contrast ratio).

## Syntax

```powerquery
TestColorContrast(HEX1 as text, HEX2 as text, optional culture as nullable text) as text
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| HEX1 | text | Yes | First hex color code in #RRGGBB format. |
| HEX2 | text | Yes | Second hex color code in #RRGGBB format. |
| culture | text | No | Culture string. Defaults to "en-US". |

## Returns

A 	ext value:
- "Enough Contrast" — if the contrast ratio is ≥ 4.5:1 (WCAG AA standard).
- "Not Enough Contrast" — if the contrast ratio is < 4.5:1.

## Example

```powerquery
TestColorContrast("#FFFFFF", "#000000")
```

Result:

```text
Enough Contrast
```

```powerquery
TestColorContrast("#FF0000", "#FE0000")
```

Result:

```text
Not Enough Contrast
```

## Notes

Uses the WCAG relative luminance formula and a minimum contrast ratio of 4.5:1 (WCAG 2.0 Level AA for normal text).

For API-based testing with detailed WCAG level results, see [TestWebAimContrast](TestWebAimContrast).

## Related Functions

- [TestWebAimContrast](TestWebAimContrast)
- [TestColorBlindness](TestColorBlindness)
- [GetLuminosity](GetLuminosity)

## Navigation

- [Back to UX Functions](UX-Functions)
- [Back to Home](Home)
