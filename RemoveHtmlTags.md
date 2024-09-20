# RemoveHtmlTags

## Description
The `RemoveHtmlTags` function removes HTML tags from a given text string and extracts the plain text content. It takes an HTML string as input and returns the text content.

## Syntax
```m
RemoveHtmlTags(STRING as text) as text
```

## Parameters
- `STRING` (text): The HTML string from which to remove tags.

## Example
### Description
Remove HTML tags from a string.

### Code
```m
=RemoveHtmlTags("<p>Hello, <b>world</b>!</p>")
```

### Result
```
Hello, world!
```

## Metadata
- **Name**: RemoveHtmlTags
- **Long Description**: This function removes HTML tags from a given text string and extracts the plain text content. It takes an HTML string as input and returns the text content.
- **Examples**:
  - **Description**: Remove HTML tags from a string.
  - **Code**: `=RemoveHtmlTags("<p>Hello, <b>world</b>!</p>")`
  - **Result**: `Hello, world!`