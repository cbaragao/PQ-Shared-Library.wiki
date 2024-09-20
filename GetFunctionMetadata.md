# GetFunctionMetadata

## Description
The `GetFunctionMetadata` function takes a function name and return type (name, description, or example) and provides the metadata associated with the function.

## Syntax
```m
GetFunctionMetadata(function_name as text, return as text) as text
```

## Parameters
- `function_name` (text): The name of the function for which to retrieve metadata.
- `return` (text): The type of metadata to return. Valid values are "name", "description", and "example".

## Example
### Description
Get the name of a function.

### Code
```m
=GetFunctionMetadata("Table.SelectRows", "name")
```

### Result
```
Table.SelectRows
```

### Description
Get the description of a function.

### Code
```m
=GetFunctionMetadata("Table.SelectRows", "description")
```

### Result
```
Returns a table that contains only the rows that match a condition.
```

## Metadata
- **Name**: GetFunctionMetadata
- **Long Description**: This function takes a function name and return type (name, description, or example) and provides the metadata associated with the function.
- **Examples**:
  - **Description**: Get the name of a function.
  - **Code**: `=GetFunctionMetadata("Table.SelectRows", "name")`
  - **Result**: `Table.SelectRows`
  - **Description**: Get the description of a function.
  - **Code**: `=GetFunctionMetadata("Table.SelectRows", "description")`
  - **Result**: `Returns a table that contains only the rows that match a condition.`