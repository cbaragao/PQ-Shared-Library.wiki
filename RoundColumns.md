# RoundColumns

## Description
The `RoundColumns` function rounds the values in all numeric columns of a given table to a specified number of decimal places. It takes a table, the number of decimal places, and an optional list of columns to exclude as input and returns the table with rounded values.

## Syntax
```m
RoundColumns(t as table, decimal_places as number, optional exclusions as list) as table
```

## Parameters
- `t` (table): The table containing the columns to be rounded.
- `decimal_places` (number): The number of decimal places to round to.
- `exclusions` (optional list): A list of column names to exclude from rounding.

## Example
### Description
Round the values in numeric columns of a table to 2 decimal places.

### Code
```m
=RoundColumns(Table.TransformColumnTypes(#table({"A", "B"}, {{1.234, 2.345}, {3.456, 4.567}}),{{"A", type number}, {"B", type number}}), 2)
```

### Result
```
#table({"A", "B"}, {{1.23, 2.35}, {3.46, 4.57}})
```

### Description
Round the values in numeric columns of a table to 2 decimal places, excluding the 'B' column.

### Code
```m
=RoundColumns(Table.TransformColumnTypes(#table({"A", "B"}, {{1.234, 2.345}, {3.456, 4.567}}),{{"A", type number}, {"B", type number}}), 2, {"B"})
```

### Result
```
#table({"A", "B"}, {{1.23, 2.345}, {3.46, 4.567}})
```

## Metadata
- **Name**: RoundColumns
- **Long Description**: This function rounds the values in all numeric columns of a given table to a specified number of decimal places. It takes a table, the number of decimal places, and an optional list of columns to exclude as input and returns the table with rounded values.
- **Examples**:
  - **Description**: Round the values in numeric columns of a table to 2 decimal places.
  - **Code**: `=RoundColumns(Table.TransformColumnTypes(#table({"A", "B"}, {{1.234, 2.345}, {3.456, 4.567}}),{{"A", type number}, {"B", type number}}), 2)`
  - **Result**: `#table({"A", "B"}, {{1.23, 2.35}, {3.46, 4.57}})`
  - **Description**: Round the values in numeric columns of a table to 2 decimal places, excluding the 'B' column.
  - **Code**: `=RoundColumns(Table.TransformColumnTypes(#table({"A", "B"}, {{1.234, 2.345}, {3.456, 4.567}}),{{"A", type number}, {"B", type number}}), 2, {"B"})`
  - **Result**: `#table({"A", "B"}, {{1.23, 2.345}, {3.46, 4.567}})`