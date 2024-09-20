# ColumnToList

## Description
The `ColumnToList` function converts a specified column from a given table into a list. It takes a table and a column name as input and returns the column as a list.

## Syntax
```m
ColumnToList(t as table, column_name as text) as list
```

## Parameters
- `t` (table): The table containing the column to be converted.
- `column_name` (text): The name of the column to convert to a list.

## Example
### Description
Convert the 'A' column of a table to a list.

### Code
```m
=ColumnToList(#table({"A", "B"}, {{1, 2}, {3, 4}}), "A")
```

### Result
```
{1, 3}
```

## Metadata
- **Name**: ColumnToList
- **Long Description**: This function converts a specified column from a given table into a list. It takes a table and a column name as input and returns the column as a list.
- **Examples**:
  - **Description**: Convert the 'A' column of a table to a list.
  - **Code**: `=ColumnToList(#table({"A", "B"}, {{1, 2}, {3, 4}}), "A")`
  - **Result**: `{1, 3}`