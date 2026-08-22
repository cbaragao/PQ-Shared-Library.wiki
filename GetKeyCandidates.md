# GetKeyCandidates

Home > [Table Functions](Table-Functions) > GetKeyCandidates

## Summary

Analyzes each column of a table for uniqueness and classifies it as a Perfect key, Nearly Key, or Not a Key. Columns that are not already a key on their own are also checked in pairs for composite keys.

## Syntax

```powerquery
GetKeyCandidates(t as table, optional threshold as nullable number) as table
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| t | table | Yes | The table to analyze for key candidates. |
| threshold | nullable number | No | The minimum distinct ratio (0–1) a column must meet to be classified as "Nearly Key". Defaults to 0.85. |

## Returns

A table with columns Column, Second Column, Percent Unique, and Classification. Single-column results have "N/A" in Second Column. Columns are classified as Perfect key (100% distinct), Nearly Key (distinct ratio at or above the threshold), or Not a Key. For columns not already a key on their own, every unordered pair of those columns is also checked, and pairs whose combined values are fully distinct are reported as Composite key. Composite key detection is limited to two-column combinations.

## Example

```powerquery
GetKeyCandidates(#table(type table [ID = number, Category = text], {{1, "A"}, {2, "A"}, {3, "B"}}))
```

Result:

```text
Column    Second Column  Percent Unique  Classification
ID        N/A            1               Perfect key
Category  N/A            0.66666667      Not a Key
```

```powerquery
GetKeyCandidates(#table(type table [A = number, B = number], {{1, 1}, {1, 2}, {2, 1}, {2, 2}}))
```

Result:

```text
Column  Second Column  Percent Unique  Classification
A       N/A            0.5             Not a Key
B       N/A            0.5             Not a Key
A       B              1               Composite key
```

## Notes

Buffers the source table once so repeated profiling and per-pair scans don't re-read it. Composite key checks only run on columns that are not already a Perfect key or Nearly Key on their own, since checking combinations beyond two columns grows combinatorially and would be too expensive to evaluate in Power Query.

## Related Functions

- [GetDataQualityMetrics](GetDataQualityMetrics)
- [GetSchemaComparison](GetSchemaComparison)
- [UpdateColumnNames](UpdateColumnNames)

## Navigation

- [Back to Table Functions](Table-Functions)
- [Back to Home](Home)
