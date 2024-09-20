# CheckWebAimContrast

## Description
The `CheckWebAimContrast` function checks the WebAim API using background and font color hex codes and returns the contrast ratio and any test results that failed.

## Syntax
```m
CheckWebAimContrast(background_hex as text, font_hex as text) as text
```

## Parameters
- `background_hex` (text): The hex value of the background color.
- `font_hex` (text): The hex value of the font color.

## Example
### Description
This checks for #FFFFFF (white background) and #000000 (black font).

### Code
```m
CheckWebAimContrast("#FFFFFF", "#000000")
```

### Result
```
Ratio: 21 to 1
Test Failures: None
```

### Description
This checks for #FFFFFF (white background) and #FFFFFF (white font).

### Code
```m
CheckWebAimContrast("#FFFFFF", "#FFFFFF")
```

### Result
```
Ratio: 1 to 1
Test Failures:
WCAG 2.0 Level AA Normal Font Test Failed
WCAG 2.0 Level AA Large Font Test Failed
WCAG 2.0 Level AAA Normal Font Test Failed
WCAG 2.0 Level AAA Large Font Test Failed
```

## Metadata
- **Name**: CheckWebAimContrast
- **Long Description**: Check the WebAim API using background and font color hex codes and return the contrast ratio and any test results that failed.
- **Examples**:
  - **Description**: This checks for #FFFFFF (white background) and #000000 (black font).
  - **Code**: `CheckWebAimContrast("#FFFFFF", "#000000")`
  - **Result**: `Ratio: 21 to 1\nTest Failures: None`
  - **Description**: This checks for #FFFFFF (white background) and #FFFFFF (white font).
  - **Code**: `CheckWebAimContrast("#FFFFFF", "#FFFFFF")`
  - **Result**: `Ratio: 1 to 1\nTest Failures:\nWCAG 2.0 Level AA Normal Font Test Failed\nWCAG 2.0 Level AA Large Font Test Failed\nWCAG 2.0 Level AAA Normal Font Test Failed\nWCAG 2.0 Level AAA Large Font Test Failed`