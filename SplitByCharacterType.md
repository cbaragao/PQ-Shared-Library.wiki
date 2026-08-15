# SplitByCharacterType

Home > [String Functions](String-Functions) > SplitByCharacterType

## Summary

Tokenizes a text value into a list of records representing consecutive runs of Alpha (A-Z, a-z), Numeric (0-9), and Special (all other characters with code points 0 to 255) characters. Classification is ASCII/Latin-1 based and optimized for common business data patterns (invoice numbers, product codes, IDs, emails, URLs) rather than full Unicode script support.

## Syntax

```powerquery
SplitByCharacterType(string as text) as list
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| string | text | Yes | The text value to tokenize. |

## Returns

A list of records, each with:
- Value (text): The token text for that run of characters.
- Type (text): "Alpha", "Numeric", "Special", or "Unknown" (produced only when a token starts with a character outside the recognized code point range, such as extended Unicode).

Splitting occurs at every transition between the three character types using repeated passes of `Splitter.SplitTextByCharacterTransition`.

## Example

```powerquery
SplitByCharacterType("INV-2025-00123")
```

Result:

```text
{[Value = "INV", Type = "Alpha"], [Value = "-", Type = "Special"], [Value = "2025", Type = "Numeric"], [Value = "-", Type = "Special"], [Value = "00123", Type = "Numeric"]}
```

```powerquery
SplitByCharacterType("user@example.com")
```

Result:

```text
{[Value = "user", Type = "Alpha"], [Value = "@", Type = "Special"], [Value = "example", Type = "Alpha"], [Value = ".", Type = "Special"], [Value = "com", Type = "Alpha"]}
```

## Notes

Character classification only covers code points 0 to 255 (ASCII/Latin-1); characters outside that range are classified as "Unknown".

## Related Functions

- [SplitAndValidate](SplitAndValidate)

## Navigation

- [Back to String Functions](String-Functions)
- [Back to Home](Home)
