# InvokeSQLQuery

Home > [SQL Functions](SQL-Functions) > InvokeSQLQuery

## Summary

Executes a native SQL query against a specified data source using Value.NativeQuery, with query folding and type preservation enabled.

## Syntax

```powerquery
InvokeSQLQuery(Source as any, Query as text) as table
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| Source | any | Yes | The data source connection (e.g., a SQL Server connection object). |
| Query | text | Yes | The SQL query string to execute. |

## Returns

A 	able containing the results of the SQL query.

## Example

```powerquery
InvokeSQLQuery(SqlServer, "SELECT TOP 10 * FROM Customers")
```

Result:

```text
Table with the first 10 rows from the Customers table
```

## Notes

Sets EnableFolding = true and PreserveTypes = true for optimal performance and data fidelity.

## Related Functions

- None

## Navigation

- [Back to SQL Functions](SQL-Functions)
- [Back to Home](Home)
