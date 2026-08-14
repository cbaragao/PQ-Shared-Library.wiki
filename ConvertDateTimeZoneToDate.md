# ConvertDateTimeZoneToDate

Home > [Table Functions](Table-Functions) > ConvertDateTimeZoneToDate

## Summary

Converts all datetime and datetimezone columns in a table to date type, discarding the time and timezone portions.

## Syntax

```powerquery
ConvertDateTimeZoneToDate(tbl as table, optional culture as text) as table
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| tbl | table | Yes | The input table containing datetime or datetimezone columns. |
| culture | text | No | Culture string for date conversion. Defaults to "en-US". |

## Returns

The input 	able with all datetime and datetimezone columns converted to date type. All other columns are unchanged.

## Example

```powerquery
ConvertDateTimeZoneToDate(
  #table({"DateTimeZoneColumn"}, {{#datetimezone(2023, 1, 1, 0, 0, 0, 0, 0)}})
)
```

Result:

```text
DateTimeZoneColumn
#date(2023, 1, 1)
```

```powerquery
ConvertDateTimeZoneToDate(
  #table({"DateTime", "Text"}, {{#datetime(2023, 6, 15, 10, 30, 0), "Keep"}})
)
```

Result:

```text
DateTime            Text
#date(2023, 6, 15)  Keep
```

## Notes

Uses Table.Schema to auto-detect columns of kind "datetimezone" or "datetime". No manual column list is required.

## Related Functions

- [ConvertToRoundedDateTime](ConvertToRoundedDateTime)

## Navigation

- [Back to Table Functions](Table-Functions)
- [Back to Home](Home)
