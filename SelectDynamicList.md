# SelectDynamicList

Home > [Utility Functions](Utility-Functions) > SelectDynamicList

## Summary

Dynamically selects items from a list based on selection criteria, supporting both individual item selection and range selection using colon notation.

## Syntax

```powerquery
SelectDynamicList(l as list, selections as list) as list
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| l | list | Yes | The source list to select from. |
| selections | list | Yes | A list of selection criteria (text). Use item values for individual selection or "start:end" notation for ranges. |

## Returns

A list containing the selected items in the order they were specified in selections.

## Example

```powerquery
SelectDynamicList({"A", "B", "C", "D", "E"}, {"A", "C:E"})
```

Result:

```text
{"A", "C", "D", "E"}
```

```powerquery
SelectDynamicList({1, 2, 3, 4, 5, 6, 7, 8}, {"1", "3:5", "8"})
```

Result:

```text
{1, 3, 4, 5, 8}
```

## Notes

Range selection uses "start:end" notation where start and nd are the item values (not indices).

Items are matched using ordinal (case-sensitive) comparison.

## Related Functions

- [SelectCase](SelectCase)
- [NewBatches](NewBatches)

## Navigation

- [Back to Utility Functions](Utility-Functions)
- [Back to Home](Home)
