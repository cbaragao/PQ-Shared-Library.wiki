# ConvertColumnToList

Home > [Table Functions](Table-Functions) > ConvertColumnToList

## Summary

Converts a specified column from a table into a list of text values.

## Syntax

```powerquery
ConvertColumnToList(t as table, column_name as text) as list
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| t | table | Yes | The input table. |
| column_name | text | Yes | The name of the column to convert to a list. |

## Returns

A list of text values from the specified column. All values are converted to text type.

## Example

```powerquery
ConvertColumnToList(#table({"A", "B"}, {{1, 2}, {3, 4}}), "A")
```

Result:

```text
{"1", "3"}
```

```powerquery
ConvertColumnToList(#table({"Name", "Age"}, {{"John", 25}, {"Jane", 30}}), "Name")
```

Result:

```text
{"John", "Jane"}
```

## Notes

The function errors if column_name does not exist in the table (MissingField.Error).

All column values are cast to 	ype text before returning.

## Related Functions

- [ConvertListToText](ConvertListToText)
- [RoundColumns](RoundColumns)

## Navigation

- [Back to Table Functions](Table-Functions)
- [Back to Home](Home)
