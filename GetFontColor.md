# GetFontColor

## Description
The `GetFontColor` function takes a hex code and returns whether the font should be black or white hex codes for readability.

## Syntax
```m
GetFontColor(HEX as text) as text
```

## Parameters
- `HEX` (text): The hex value of the color.

## Example
### Description
This gets the font color for #666A86.

### Code
```m
=GetFontColor("#666A86")
```

### Result
```
#000000
```

## Metadata
- **Name**: GetFontColor
- **Long Description**: This function takes a hex code and returns whether the font should be black or white hex codes for readability.
- **Examples**:
  - **Description**: This gets the font color for #666A86.
  - **Code**: `=GetFontColor("#666A86")`
  - **Result**: `#000000`