# ReplaceInColumnNames

## Description
The `ReplaceInColumnNames` function replaces underscores with spaces in the column names of a given table. It takes a table, a string to find, and a replacement string as input and returns the table with updated column names.

## Syntax
```m
ReplaceInColumnNames(t as table, string as text, replacement as text) as table
```

## Parameters
- `t` (table): The table containing the columns to be renamed.
- `string` (text): The string to find in the column names.
- `replacement` (text): The string to replace the found string with in the column names.

## Example
### Description
Replace underscores with spaces in column names of a table.

### Code
```m
=ReplaceInColumnNames(#table({"A_B", "C_D"}, {{1, 2}, {3, 4}}), "_", " ")
```

### Result
```
#table({"A B", "C D"}, {{1, 2}, {3, 4}})
```

## Metadata
- **Name**: ReplaceInColumnNames
- **Long Description**: This function replaces underscores with spaces in the column names of a given table. It takes a table, a string to find, and a replacement string as input and returns the table with updated column names.
- **Examples**:
  - **Description**: Replace underscores with spaces in column names of a table.
  - **Code**: `=ReplaceInColumnNames(#table({"A_B", "C_D"}, {{1, 2}, {3, 4}}), "_", " ")`
  - **Result**: `#table({"A B", "C D"}, {{1, 2}, {3, 4}})`