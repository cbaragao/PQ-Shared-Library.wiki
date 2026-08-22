# GetSchemaComparison

Home > [Table Functions](Table-Functions) > GetSchemaComparison

## Summary

Compares the column schemas of two tables and classifies each distinct column name as Match, Added, Removed, or Type Changed.

## Syntax

```powerquery
GetSchemaComparison(t1 as table, t2 as table) as table
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| t1 | table | Yes | The first table to compare. |
| t2 | table | Yes | The second table to compare. |

## Returns

A table with one row per column name found in either table, containing the column name, the type name reported by each table (null when the column is absent from that table), and a Status of Match, Added, Removed, or Type Changed.

## Example

```powerquery
GetSchemaComparison(
  #table(type table [ID = number, Name = text], {}),
  #table(type table [ID = number, Name = text], {})
)
```

Result:

```text
Column  FirstTable    SecondTable   Status
ID      Number.Type   Number.Type   Match
Name    Text.Type     Text.Type     Match
```

```powerquery
GetSchemaComparison(
  #table(type table [ID = number, Name = text, Amount = number], {}),
  #table(type table [ID = text, Name = text, Active = logical], {})
)
```

Result:

```text
Column  FirstTable    SecondTable   Status
ID      Number.Type   Text.Type     Type Changed
Name    Text.Type     Text.Type     Match
Amount  Number.Type   null          Removed
Active  null          Logical.Type  Added
```

## Notes

Uses a full outer join on column name, so every column present in either table appears exactly once in the result. Columns present in both tables with the same type are marked Match; columns only in the first table are Removed; columns only in the second table are Added; columns present in both with different types are Type Changed.

## Related Functions

- [GetDataQualityMetrics](GetDataQualityMetrics)
- [UpdateColumnNames](UpdateColumnNames)
- [ConvertColumnToList](ConvertColumnToList)

## Navigation

- [Back to Table Functions](Table-Functions)
- [Back to Home](Home)
