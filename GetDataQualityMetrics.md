# GetDataQualityMetrics

Home > [Table Functions](Table-Functions) > GetDataQualityMetrics

## Summary

Calculates column-level data quality metrics including Null %, Distinct %, Blank %, Error %, and an overall Quality score. A blank value is defined strictly as an empty text string (`""`); whitespace-only values are not treated as blank. The Quality score is computed as 1 - Null % - Blank % - Error %. Distinctness is reported separately and does not influence the Quality score because low cardinality may be expected for categorical columns. The function is intended to measure structural completeness and usability of data rather than business accuracy or validity.

## Syntax

```powerquery
GetDataQualityMetrics(t as table) as table
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| t | table | Yes | The table to profile for data quality metrics. |

## Returns

A table with one row per input column, containing Column, Null %, Distinct %, Quality, and (when applicable) Blank % and Error %. Blank % and Error % columns are included only when at least one blank or error value occurs somewhere in the table.

## Example

```powerquery
GetDataQualityMetrics(#table(type table [A = number, B = text], {{1, "x"}, {2, null}, {3, ""}, {4, "y"}}))
```

Result:

```text
Column  Null %  Distinct %  Blank %  Quality
A       0       1           0        1
B       0.25    1           0.25     0.5
```

```powerquery
GetDataQualityMetrics(#table(type table [Category = text], {{"A"}, {"A"}, {"B"}, {"B"}}))
```

Result:

```text
Column    Null %  Distinct %  Quality
Category  0       0.5         1
```

## Notes

Uses `Table.Profile` to source Null % and Distinct %, and a separate unpivot/pivot pass to detect blanks and errors, so a Blank % or Error % column only appears when that sentinel actually occurs somewhere in the table. A column with duplicate values has a lower Distinct %, but Quality is unaffected since Distinct % does not factor into it.

## Related Functions

- [GetKeyCandidates](GetKeyCandidates)
- [GetSchemaComparison](GetSchemaComparison)

## Navigation

- [Back to Table Functions](Table-Functions)
- [Back to Home](Home)
