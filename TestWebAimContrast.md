# TestWebAimContrast

Home > [UX Functions](UX-Functions) > TestWebAimContrast

## Summary

Tests color contrast using the WebAIM API, checking background and font hex colors against WCAG 2.0 AA and AAA standards for both normal and large text.

## Syntax

```powerquery
TestWebAimContrast(background_hex as text, font_hex as text, optional culture as nullable text) as text
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| background_hex | text | Yes | Background color hex code in #RRGGBB format. |
| font_hex | text | Yes | Font (foreground) color hex code in #RRGGBB format. |
| culture | text | No | Culture string. Defaults to "en-US". |

## Returns

A 	ext string containing:
- The contrast ratio on line 1 (e.g., "Ratio: 21 to 1").
- "Test Failures: None" if all WCAG tests pass.
- A list of failed tests if any fail (AA, AALarge, AAA, AAALarge).

## Example

```powerquery
TestWebAimContrast("#FFFFFF", "#000000")
```

Result:

```text
Ratio: 21 to 1
Test Failures: None
```

```powerquery
TestWebAimContrast("#FFFFFF", "#FFFFFF")
```

Result:

```text
Ratio: 1 to 1
Test Failures:
WCAG 2.0 Level AA Normal Font Test Failed
WCAG 2.0 Level AA Large Font Test Failed
WCAG 2.0 Level AAA Normal Font Test Failed
WCAG 2.0 Level AAA Large Font Test Failed
```

## Notes

**Requires internet access.** Makes an HTTP call to https://webaim.org/resources/contrastchecker/.

Invalid or non-6-digit hex codes are automatically replaced with #FFFFFF.

For offline contrast testing, see [TestColorContrast](TestColorContrast).

## Related Functions

- [TestColorContrast](TestColorContrast)
- [TestColorBlindness](TestColorBlindness)

## Navigation

- [Back to UX Functions](UX-Functions)
- [Back to Home](Home)
