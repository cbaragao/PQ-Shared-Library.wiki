# GetRGBValue

## Description
The `GetRGBValue` function converts a hex code to RGB values.

## Syntax
```m
GetRGBValue(HEX as text) as text
```

## Parameters
- `HEX` (text): The hex value of the color.

## Example
### Description
This converts #FFFFFF to RGB.

### Code
```m
GetRGBValue("#FFFFFF")
```

### Result
```
255,255,255
```

## Metadata
- **Name**: GetRGBValue
- **Long Description**: This is a function that converts a hex code to RGB values.
- **Examples**:
  - **Description**: This converts #FFFFFF to RGB.
  - **Code**: `GetRGBValue("#FFFFFF")`
  - **Result**: `255,255,255`