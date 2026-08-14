# GetFileText

Home > [String Functions](String-Functions) > GetFileText

## Summary

Reads the contents of a file and returns all lines combined into a single text string separated by line feeds.

## Syntax

```powerquery
GetFileText(filepath as text) as text
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| filepath | text | Yes | The full file path to the file to read. |

## Returns

A 	ext string containing all lines from the file, joined by line feed characters (#(lf)).

## Example

```powerquery
GetFileText("C:\logs\app.log")
```

Result:

```text
Combined text of the file with line breaks
```

## Notes

Uses Windows-1252 encoding (1252). For files with other encodings, the content may need additional handling.

Useful for loading text files, log files, or configuration files into Power Query.

## Related Functions

- [ConvertListToText](ConvertListToText)
- [RemoveHTMLTags](RemoveHTMLTags)

## Navigation

- [Back to String Functions](String-Functions)
- [Back to Home](Home)
