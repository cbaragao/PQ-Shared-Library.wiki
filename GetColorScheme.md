# Power Query Function: `GetColorScheme`

## Description
The `GetColorScheme` function in Power Query retrieves a color scheme from the Color API based on a given hex color code, mode, and count of colors.

## Syntax
```markdown
GetColorScheme(hex as text, mode as number, count as number) as table
```

## Parameters
- `hex`: The hex color code for which you want to get the color scheme. This parameter is of type text.
- `mode`: The mode of the color scheme. This parameter is of type number and can take values from 0 to 6, each representing a different color scheme mode.
- `count`: The number of colors to retrieve in the scheme. This parameter is of type number.

## Example
```markdown
let
    hexColor = "#3498db",
    mode = 3, // analogic
    count = 5,
    colorScheme = GetColorScheme(hexColor, mode, count)
in
    colorScheme
```
Output: A table with columns `hex`, `rgb`, `closest_name`, `closest_named_hex`, and `contrast`.

## Metadata
- **Category**: Color
- **Compatibility**: Power Query M Language
- **Introduced in**: Power Query
- **Related Functions**: None
