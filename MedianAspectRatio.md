# MedianAspectRatio

## Description
The `MedianAspectRatio` function calculates the median aspect ratio for charts based on two lists of numbers.

## Syntax
```m
MedianAspectRatio(x as list, y as list) as record
```

## Parameters
- `x` (list): The list of x-values.
- `y` (list): The list of y-values.

## Example
### Description
Calculate the median aspect ratio for two lists of numbers.

### Code
```m
=MedianAspectRatio({1, 2, 3, 4}, {4, 5, 6, 7})
```

### Result
```
[aspect_ratio = 1, median_slope = 1]
```

## Metadata
- **Name**: MedianAspectRatio
- **Long Description**: This function calculates the median aspect ratio for charts based on two lists of numbers.
- **Examples**:
  - **Description**: Calculate the median aspect ratio for two lists of numbers.
  - **Code**: `=MedianAspectRatio({1, 2, 3, 4}, {4, 5, 6, 7})`
  - **Result**: `[aspect_ratio = 1, median_slope = 1]`