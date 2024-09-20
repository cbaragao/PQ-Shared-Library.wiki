# ConvertDateTimeZoneToDate

## Description
The `ConvertDateTimeZoneToDate` function converts columns of type 'datetimezone' or 'datetime' to type 'date' in a given table. It takes a table as input and returns the table with the specified columns' data types changed.

## Syntax
```m
ConvertDateTimeZoneToDate(tbl as table) as table
```

## Parameters
- `tbl` (table): The table containing the columns to be converted.

## Example
### Description
Convert 'datetimezone' or 'datetime' columns to 'date' in a table.

### Code
```m
=ConvertDateTimeZoneToDate(#table({"DateTimeZoneColumn"}, {{#datetimezone(2023, 1, 1, 0, 0, 0, 0, 0)}}))
```

### Result
```
#table({"DateTimeZoneColumn"}, {{#date(2023, 1, 1)}})
```

## Metadata
- **Name**: ConvertDateTimeZoneToDate
- **Long Description**: This function converts columns of type 'datetimezone' or 'datetime' to type 'date' in a given table. It takes a table as input and returns the table with the specified columns' data types changed.
- **Examples**:
  - **Description**: Convert 'datetimezone' or 'datetime' columns to 'date' in a table.
  - **Code**: `=ConvertDateTimeZoneToDate(#table({"DateTimeZoneColumn"}, {{#datetimezone(2023, 1, 1, 0, 0, 0, 0, 0)}}))`
  - **Result**: `#table({"DateTimeZoneColumn"}, {{#date(2023, 1, 1)}})`