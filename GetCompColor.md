# GetCompColor

## Description
The `GetCompColor` function takes a hex code and returns the complimentary color.

## Syntax
```m
GetCompColor(HEX as text) as text
```

## Parameters
- `HEX` (text): The hex value of the color.

## Example
### Description
This gets the complimentary color for #E8DDB5 (dutch white).

### Code
```m
=GetCompColor("#E8DDB5")
```

### Result
```
#17224A
```

## Metadata
- **Name**: GetCompColor
- **Long Description**: This function takes a hex code and returns the complimentary color.
- **Examples**:
  - **Description**: This gets the complimentary color for #E8DDB5 (dutch white).
  - **Code**: `=GetCompColor("#E8DDB5")`
  - **Result**: `#17224A`