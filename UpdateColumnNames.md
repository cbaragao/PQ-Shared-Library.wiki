# UpdateColumnNames

Home > [Table Functions](Table-Functions) > UpdateColumnNames

## Summary

Replaces specified text in all column names and applies proper case formatting.

## Syntax

```powerquery
UpdateColumnNames(t as table, search as text, replacement as text, optional culture as text) as table
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| t | table | Yes | The input table. |
| search | text | Yes | The text to find in column names. |
| replacement | text | Yes | The text to replace the found text with. |
| culture | text | No | Culture string for Text.Proper formatting. Defaults to "en-US". |

## Returns

The input 	able with all column names updated: the search text is replaced with the replacement text, and Text.Proper is applied to capitalize the first letter of each word.

## Example

```powerquery
UpdateColumnNames(#table({"first_name", "last_name"}, {{"John", "Doe"}}), "_", " ")
```

Result:

```text
First Name  Last Name
John        Doe
```

```powerquery
UpdateColumnNames(#table({"col-a", "col-b"}, {{1, 2}}), "-", "_")
```

Result:

```text
Col_A  Col_B
1      2
```

## Notes

Text.Proper is applied after the replacement, so the final column names will have the first letter of each word capitalized.

## Related Functions

- [RoundColumns](RoundColumns)

## Navigation

- [Back to Table Functions](Table-Functions)
- [Back to Home](Home)
