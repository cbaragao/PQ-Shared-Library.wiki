# RunSQLQuery

## Description
The `RunSQLQuery` function runs a SQL query against a specified data source. It takes the connection information and SQL query string as inputs and returns the result as a table. The function enables query folding and preserves data types.

## Syntax
```m
RunSQLQuery(Source as any, Query as text) as table
```

## Parameters
- `Source` (any): The connection information for the data source.
- `Query` (text): The SQL query string to be executed.

## Example
### Description
Run a SQL query against a data source.

### Code
```m
=RunSQLQuery(#Connection information, "SELECT * FROM TableName")
```

### Result
A table with query results.

## Metadata
- **Name**: RunSQLQuery
- **Long Description**: This function runs a SQL query against a specified data source. It takes the connection information and SQL query string as inputs and returns the result as a table. The function enables query folding and preserves data types.
- **Examples**:
  - **Description**: Run a SQL query against a data source.
  - **Code**: `=RunSQLQuery(#Connection information, "SELECT * FROM TableName")`
  - **Result**: Table with query results