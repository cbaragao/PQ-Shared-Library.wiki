# EncodeText

## Description
The `EncodeText` function takes a text string and encodes it by converting each character to its ASCII number, formatted as a 3-digit string.

## Syntax
```m
EncodeText(str as text) as text
```

## Parameters
- `str` (text): The text string to be encoded.

## Example
### Description
Encode the text 'Hello'.

### Code
```m
=EncodeText("Hello")
```

### Result
```
072101108108111
```

## Metadata
- **Name**: EncodeText
- **Long Description**: This function takes a text string and encodes it by converting each character to its ASCII number, formatted as a 3-digit string.
- **Examples**:
  - **Description**: Encode the text 'Hello'.
  - **Code**: `=EncodeText("Hello")`
  - **Result**: `072101108108111`
