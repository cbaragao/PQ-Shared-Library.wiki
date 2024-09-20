# GetLuminosity

## Description
The `GetLuminosity` function calculates the luminosity of a color given its HEX code.

## Syntax
```m
GetLuminosity(HEX as text) as number
```

## Parameters
- `HEX` (text): The hex value of the color.

## Example
### Description
Calculate the luminosity of a color given its HEX code.

### Code
```m
=GetLuminosity("#FF5733")
```

### Result
```
0.6
```

## Metadata
- **Name**: GetLuminosity
- **Long Description**: This function calculates the luminosity of a color given its HEX code.
- **Examples**:
  - **Description**: Calculate the luminosity of a color given its HEX code.
  - **Code**: `=GetLuminosity("#FF5733")`
  - **Result**: `0.6`