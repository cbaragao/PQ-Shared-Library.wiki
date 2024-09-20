# ReadFileToText

## Description
The `ReadFileToText` function reads the contents of a file and combines all lines into a single text string, separated by line feeds. It takes the file path as input and returns the combined text.

## Syntax
```m
ReadFileToText(filepath as text) as text
```

## Parameters
- `filepath` (text): The path to the file to be read.

## Example
### Description
Read the contents of a text file and combine all lines.

### Code
```m
=ReadFileToText("C:\\path\\to\\file.txt")
```

### Result
```
Combined text of the file
```

## Metadata
- **Name**: ReadFileToText
- **Long Description**: This function reads the contents of a file and combines all lines into a single text string, separated by line feeds. It takes the file path as input and returns the combined text.
- **Examples**:
  - **Description**: Read the contents of a text file and combine all lines.
  - **Code**: `=ReadFileToText("C:\\path\\to\\file.txt")`
  - **Result**: Combined text of the file