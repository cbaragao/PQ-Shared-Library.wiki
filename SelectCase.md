# SelectCase

Home > [Utility Functions](Utility-Functions) > SelectCase

## Summary

Evaluates a value against a list of alternating predicate functions and results, returning the first matching result or a default value. Implements switch/case pattern matching in Power Query.

## Syntax

```powerquery
SelectCase(value as any, l as list, default as any) as any
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| value | any | Yes | The value to test against the predicates. |
| l | list | Yes | A list alternating between predicate functions and result values: {predicate1, result1, predicate2, result2, ...}. |
| default | any | Yes | The value to return if no predicates match. |

## Returns

The result value paired with the first predicate that evaluates to 	rue for the input value. Returns default if no predicates match.

## Example

```powerquery
SelectCase(5, {each _ < 10, "Less than 10", each _ >= 10, "10 or more"}, "No match")
```

Result:

```text
"Less than 10"
```

```powerquery
SelectCase(15, {each _ < 10, "Less than 10", each _ >= 10, "10 or more"}, "No match")
```

Result:

```text
"10 or more"
```

```powerquery
SelectCase("test", {each _ = 123, "Is number", each _ = true, "Is boolean"}, "Unknown type")
```

Result:

```text
"Unknown type"
```

## Notes

The list must contain an even number of elements: predicates at even indices (0, 2, 4…), results at odd indices (1, 3, 5…).

## Related Functions

- [SelectDynamicList](SelectDynamicList)
- [GetFunctionMetadata](GetFunctionMetadata)

## Navigation

- [Back to Utility Functions](Utility-Functions)
- [Back to Home](Home)
