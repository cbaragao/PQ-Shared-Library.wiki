# ConvertToRoundedDateTime

Home > [DateTime Functions](DateTime-Functions) > ConvertToRoundedDateTime

## Summary

Rounds a datetime value to the nearest specified minute interval (e.g., 15, 30, or 60 minutes).

## Syntax

```powerquery
ConvertToRoundedDateTime(dt as datetime, interval as number, optional culture as nullable text) as datetime
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| dt | datetime | Yes | The datetime value to round. |
| interval | number | Yes | The minute interval to round to (e.g., 15 for 15-minute intervals). |
| culture | text | No | Culture string for conversion. Defaults to `"en-US"`. |

## Returns

A `datetime` value rounded to the nearest specified minute interval using `RoundingMode.AwayFromZero`.

## Example

```powerquery
ConvertToRoundedDateTime(#datetime(2022, 10, 1, 10, 17, 55), 15)
```

Result:

```text
#datetime(2022, 10, 1, 10, 15, 0)
```

## Notes

Uses `RoundingMode.AwayFromZero` for standard rounding behavior.

## Related Functions

- [ConvertDateTimeZoneToDate](ConvertDateTimeZoneToDate)

## Navigation

- [Back to DateTime Functions](DateTime-Functions)
- [Back to Home](Home)
