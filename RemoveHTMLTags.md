# RemoveHTMLTags

Home > [String Functions](String-Functions) > RemoveHTMLTags

## Summary

Removes HTML tags from a text string and extracts the plain text content.

## Syntax

```powerquery
RemoveHTMLTags(htmlString as text, optional culture as text) as text
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| htmlString | text | Yes | The HTML string to strip tags from. |
| culture | text | No | Culture string for text conversion. Defaults to "en-US". |

## Returns

A 	ext string containing the plain text content extracted from the HTML. Returns an empty string if htmlString is 
ull or empty.

## Example

```powerquery
RemoveHTMLTags("<p>Hello, <b>world</b>!</p>")
```

Result:

```text
Hello, world!
```

```powerquery
RemoveHTMLTags("<div><h1>Title</h1><p>Content here</p></div>")
```

Result:

```text
TitleContent here
```

## Notes

Uses Html.Table with the :root CSS selector to extract text content. No whitespace is inserted between adjacent block elements — text is concatenated directly.

## Related Functions

- [RemoveChars](RemoveChars)
- [GetFileText](GetFileText)

## Navigation

- [Back to String Functions](String-Functions)
- [Back to Home](Home)
