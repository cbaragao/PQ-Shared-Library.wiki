# GetHexValue

## Description
The `GetHexValue` function converts RGB values to hex codes.

## Syntax
```m
GetHexValue(red as number, green as number, blue as number) as text
```

## Parameters
- `red` (number): The red component of the color (0-255).
- `green` (number): The green component of the color (0-255).
- `blue` (number): The blue component of the color (0-255).

## Example
### Description
This converts 255, 255, 255 to hex.

### Code
```m
=GetHexValue(255, 255, 255)
```

### Result
```
#FFFFFF
```

## Metadata
- **Name**: GetHexValue
- **Long Description**: This function converts RGB values to hex codes.
- **Examples**:
  - **Description**: This converts 255, 255, 255 to hex.
  - **Code**: `=GetHexValue(255, 255, 255)`
  - **Result**: `#FFFFFF`