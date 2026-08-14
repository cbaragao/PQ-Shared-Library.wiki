# RoundColumns

Home > [Table Functions](Table-Functions) > RoundColumns

## Summary

Rounds the values in all numeric columns of a table to a specified number of decimal places, with optional column exclusions.

## Syntax

```powerquery
RoundColumns(t as table, decimal_places as number, optional exclusions as list) as table
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| t | table | Yes | The input table. |
| decimal_places | number | Yes | Number of decimal places to round to. |
| exclusions | list | No | List of column names to exclude from rounding. |

## Returns

The input 	able with all numeric columns (type Number.Type) rounded to the specified decimal places using RoundingMode.AwayFromZero.

## Example

```powerquery
RoundColumns(
  Table.TransformColumnTypes(
    #table({"A", "B"}, {{1.234, 2.345}, {3.456, 4.567}}),
    {{"A", type number}, {"B", type number}}
  ),
  2
)
```

Result:

```text
A     B
1.23  2.35
3.46  4.57
```

```powerquery
RoundColumns(
  Table.TransformColumnTypes(
    #table({"A", "B"}, {{1.234, 2.345}, {3.456, 4.567}}),
    {{"A", type number}, {"B", type number}}
  ),
  2,
  {"B"}
)
```

Result:

```text
A     B
1.23  2.345
3.46  4.567
```

## Notes

Only columns with type Number.Type (as reported by Table.Schema) are rounded. Integer and other typed columns are not affected.

## Related Functions

- [UpdateColumnNames](UpdateColumnNames)
- [ConvertColumnToList](ConvertColumnToList)

## Navigation

- [Back to Table Functions](Table-Functions)
- [Back to Home](Home)
