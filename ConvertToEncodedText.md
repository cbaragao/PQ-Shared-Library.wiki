# ConvertToEncodedText

Home > [String Functions](String-Functions) > ConvertToEncodedText

## Summary

Encodes a text string by converting each character to its 3-digit ASCII number representation.

## Syntax

```powerquery
ConvertToEncodedText(str as text) as text
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| str | text | Yes | The text string to encode. |

## Returns

A 	ext string where each character is replaced by its 3-digit ASCII number (e.g., 'A' → "065", space → "032").

## Example

```powerquery
ConvertToEncodedText("Hello")
```

Result:

```text
072101108108111
```

```powerquery
ConvertToEncodedText("A")
```

Result:

```text
065
```

## Notes

Each character is always padded to exactly 3 digits. The encoded output length equals 3 * length of input string.

## Related Functions

- [ConvertListToText](ConvertListToText)
- [RemoveChars](RemoveChars)

## Navigation

- [Back to String Functions](String-Functions)
- [Back to Home](Home)
