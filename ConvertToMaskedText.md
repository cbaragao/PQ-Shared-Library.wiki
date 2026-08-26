# ConvertToMaskedText

Home > [String Functions](String-Functions) > ConvertToMaskedText

## Summary

Masks characters strictly between two boundary positions in a string of text while preserving everything outside them, including the boundary characters themselves.

## Syntax

```powerquery
ConvertToMaskedText(string as text, mask as text, start as function, end as function, optional start_occurrence as number, optional end_occurrence as number) as text
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| string | text | Yes | The input text string to mask. |
| mask | text | Yes | The text used to replace each masked character, one-for-one. Typically a single character, though any text value is accepted. |
| start | function | Yes | A predicate function evaluated against each individual character to find the start boundary (e.g. `each _ = "@"`). |
| end | function | Yes | A predicate function evaluated against each individual character to find the end boundary (e.g. `each _ = "."`). |
| start_occurrence | number | No | Which match of `start` is used as the start boundary. Defaults to `Occurrence.First`. |
| end_occurrence | number | No | Which match of `end` is used as the end boundary. Defaults to `Occurrence.Last`. |

## Returns

A `text` string with characters strictly between the start and end boundaries replaced by `mask`. If either boundary isn't found, or the boundaries are the same position or adjacent, the original text is returned unchanged.

## Example

```powerquery
ConvertToMaskedText("john.smith@contoso.com", "*", each _ = "@", each _ = ".")
```

Result:

```text
john.smith@*******.com
```

```powerquery
ConvertToMaskedText("INV-2025-00123", "*", each _ = "-", each _ = "-")
```

Result:

```text
INV-****-00123
```

```powerquery
ConvertToMaskedText("Customer(12345)Name", "*", each _ = "(", each _ = ")")
```

Result:

```text
Customer(*****)Name
```

## Notes

`start` and `end` are predicate functions evaluated against each individual character (not substrings), so they can detect single characters like `@`, `.`, `(`, `)`, or `-`, but not multi-character patterns.

The start and end boundaries are found independently: `start_occurrence` selects which match of `start` is used, and `end_occurrence` selects which match of `end` is used, so an unqualified call masks between the first character matching `start` and the last character matching `end`.

## Related Functions

- [RemoveChars](RemoveChars)
- [SplitAndValidate](SplitAndValidate)

## Navigation

- [Back to String Functions](String-Functions)
- [Back to Home](Home)
