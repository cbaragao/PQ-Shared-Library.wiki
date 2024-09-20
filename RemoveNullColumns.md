# RemoveNullColumns

## Description
The `RemoveNullColumns` function removes columns that are completely null from a given table. It takes a table as input and returns the table with only the columns that contain non-null values.

## Syntax
```m
RemoveNullColumns(tbl as table) as table
```

## Parameters
- `tbl` (table): The table from which to remove completely null columns.

## Example
### Description
Remove columns that are completely null from a table.

### Code
```m
=RemoveNullColumns(#table({"A", "B"}, {{1, null}, {2, null}}))
```

### Result
```
#table({"A"}, {{1}, {2}})
```

## Metadata
- **Name**: RemoveNullColumns
- **Long Description**: This function removes columns that are completely null from a given table. It takes a table as input and returns the table with only the columns that contain non-null values.
- **Examples**:
  - **Description**: Remove columns that are completely null from a table.
  - **Code**: `=RemoveNullColumns(#table({"A", "B"}, {{1, null}, {2, null}}))`
  - **Result**: `#table({"A"}, {{1}, {2}})`