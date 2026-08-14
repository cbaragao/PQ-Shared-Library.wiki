# GetErlangC

Home > [Math Functions](Math-Functions) > GetErlangC

## Summary

Calculates the probable number of agents needed to meet a required service level in a call center or contact center environment using the Erlang C formula.

## Syntax

```powerquery
GetErlangC(number_of_calls as number, period_of_minutes as number, average_handling_time as number, required_service_level as number, target_answer_time as number, maximum_occupancy as number, shrinkage as number) as record
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| number_of_calls | number | Yes | Total number of calls in the period. |
| period_of_minutes | number | Yes | Length of the time period in minutes. |
| average_handling_time | number | Yes | Average call handling time in seconds. |
| required_service_level | number | Yes | Target service level as a decimal (e.g., `0.80` for 80%). |
| target_answer_time | number | Yes | Target time to answer calls in seconds. |
| maximum_occupancy | number | Yes | Maximum allowed agent occupancy as a decimal (e.g., `0.85` for 85%). |
| shrinkage | number | Yes | Agent shrinkage factor as a decimal (e.g., `0.30` for 30% breaks/training). |

## Returns

A `record` with four fields:
- `Agents` (number): Minimum number of agents required.
- `Service_Level` (number): Achieved service level at the calculated agent count.
- `Occupancy` (number): Agent occupancy percentage.
- `Shrinkage` (number): Adjusted headcount accounting for shrinkage.

## Example

```powerquery
GetErlangC(100, 30, 180, 0.8, 20, 0.85, 0.30)
```

Result:

```text
[Agents = 14, Service_Level = 0.888350019, Occupancy = ..., Shrinkage = ...]
```

## Notes

Uses the Erlang C probability of waiting formula and iterates agent counts until the required service level is achieved.

Occupancy is capped at `maximum_occupancy` when the calculated occupancy would exceed it.

## Related Functions

- [GetConfidenceInterval](GetConfidenceInterval)

## Navigation

- [Back to Math Functions](Math-Functions)
- [Back to Home](Home)
