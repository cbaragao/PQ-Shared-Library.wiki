# CheckColorContrast

## Description
The `CheckColorContrast` function checks if there is enough contrast between two hex codes.

## Syntax
```m
CheckColorContrast(HEX1 as text, HEX2 as text) as text
```

## Parameters
- `HEX1` (text): The first hex value of the color to be checked.
- `HEX2` (text): The second hex value of the color to be checked.

## Example
### Description
This checks if there is enough contrast between white and black.

### Code
```m
CheckColorContrast("#FFFFFF", "#000000")
```

### Result
```
Enough Contrast
```

### Description
This checks if there is enough contrast between two shades of red.

### Code
```m
CheckColorContrast("#FF0000", "#FE0000")
```

### Result
```
Not Enough Contrast
```

## Metadata
- **Name**: CheckColorContrast
- **Long Description**: This function checks if there is enough contrast between two hex codes.
- **Examples**:
  - **Description**: This checks if there is enough contrast between white and black.
  - **Code**: `CheckColorContrast("#FFFFFF", "#000000")`
  - **Result**: `Enough Contrast`
  - **Description**: This checks if there is enough contrast between two shades of red.
  - **Code**: `CheckColorContrast("#FF0000", "#FE0000")`
  - **Result**: `Not Enough Contrast`
