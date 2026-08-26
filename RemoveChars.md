# RemoveChars

Home > [String Functions](String-Functions) > RemoveChars

## Summary

Removes unwanted characters from a text string based on configurable options for keeping or removing character categories.

## Syntax

```powerquery
RemoveChars(str as text, optional keep_upper as logical, optional keep_lower as logical, optional keep_nums as logical, optional keep_specials as logical, optional keep_chars as text) as text
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| str | text | Yes | The input text string to clean. |
| keep_upper | logical | No | Keep uppercase letters (A–Z). Defaults to 	rue. |
| keep_lower | logical | No | Keep lowercase letters (a–z). Defaults to 	rue. |
| keep_nums | logical | No | Keep numeric digits (0–9). Defaults to 	rue. |
| keep_specials | logical | No | Keep special/punctuation characters. Defaults to alse. |
| keep_chars | text | No | Additional specific characters to keep regardless of other settings. Defaults to "". |

## Returns

A 	ext string with only the specified characters retained.

## Example

```powerquery
RemoveChars("H3ll0! Th!s 1s @ t3st.", false, true, true, false, "")
```

Result:

```text
3ll0hs1st3st
```

```powerquery
RemoveChars("User@123!#$%", true, true, true, false, "")
```

Result:

```text
User123
```

## Notes

Special characters are defined as all ASCII values not in the alphanumeric range (0–9, A–Z, a–z).

Use keep_chars to preserve specific characters (e.g., "@.") even when their category would normally be removed.

## Related Functions

- [ConvertToEncodedText](ConvertToEncodedText)
- [ConvertToMaskedText](ConvertToMaskedText)
- [RemoveHTMLTags](RemoveHTMLTags)

## Navigation

- [Back to String Functions](String-Functions)
- [Back to Home](Home)
