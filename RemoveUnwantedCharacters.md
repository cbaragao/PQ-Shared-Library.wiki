# RemoveUnwantedCharacters

## Description
The `RemoveUnwantedCharacters` function removes unwanted characters from a text string based on specified options. It can keep or remove uppercase letters, lowercase letters, numbers, special characters, and additional specified characters.

## Syntax
```m
RemoveUnwantedCharacters(
    str as text, 
    optional keep_upper as logical, 
    optional keep_lower as logical, 
    optional keep_nums as logical, 
    optional keep_specials as logical, 
    optional keep_chars as text
) as text
```

## Parameters
- `str` (text): The text string from which to remove unwanted characters.
- `keep_upper` (optional logical): If true, keeps uppercase letters.
- `keep_lower` (optional logical): If true, keeps lowercase letters.
- `keep_nums` (optional logical): If true, keeps numbers.
- `keep_specials` (optional logical): If true, keeps special characters.
- `keep_chars` (optional text): Additional characters to keep, specified as a text string.

## Example
### Description
Remove all characters except lowercase letters and numbers.

### Code
```m
=RemoveUnwantedCharacters("H3ll0! Th!s 1s @ t3st.", false, true, true, false, "")
```

### Result
```
3ll0Ths1st3st
```

## Metadata
- **Name**: RemoveUnwantedCharacters
- **Long Description**: This function removes unwanted characters from a text string based on specified options. It can keep or remove uppercase letters, lowercase letters, numbers, special characters, and additional specified characters.
- **Examples**:
  - **Description**: Remove all characters except lowercase letters and numbers.
  - **Code**: `=RemoveUnwantedCharacters("H3ll0! Th!s 1s @ t3st.", false, true, true, false, "")`
  - **Result**: `3ll0Ths1st3st`