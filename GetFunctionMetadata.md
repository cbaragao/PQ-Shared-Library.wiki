# GetFunctionMetadata

Home > [Utility Functions](Utility-Functions) > GetFunctionMetadata

## Summary

Retrieves metadata (name or description) for a specified Power Query function by name.

## Syntax

```powerquery
GetFunctionMetadata(function_name as text, return as text) as text
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| function_name | text | Yes | The name of the function to look up (e.g., "Table.SelectRows"). |
| return | text | Yes | The metadata field to return: "name" or "description". |

## Returns

A 	ext value containing the requested metadata for the function. Returns "Invalid return parameter value provided" if eturn is not "name" or "description".

## Example

```powerquery
GetFunctionMetadata("Table.SelectRows", "name")
```

Result:

```text
Table.SelectRows
```

```powerquery
GetFunctionMetadata("Table.SelectRows", "description")
```

Result:

```text
Returns a table that contains only the rows that match a condition.
```

## Notes

Uses #shared to access all available functions in the current environment and reads their Documentation.Name and Documentation.Description metadata fields.

## Related Functions

- [SelectCase](SelectCase)
- [SelectDynamicList](SelectDynamicList)

## Navigation

- [Back to Utility Functions](Utility-Functions)
- [Back to Home](Home)
