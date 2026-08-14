# MeasureBearing

Home > [Geo Functions](Geo-Functions) > MeasureBearing

## Summary

Calculates the compass direction from one geographic coordinate to another using initial bearing calculations.

## Syntax

```powerquery
MeasureBearing(lat1_rad as number, lat2_rad as number, lon1_rad as number, lon2_rad as number) as record
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| lat1_rad | number | Yes | Latitude of the starting point in radians. |
| lat2_rad | number | Yes | Latitude of the destination point in radians. |
| lon1_rad | number | Yes | Longitude of the starting point in radians. |
| lon2_rad | number | Yes | Longitude of the destination point in radians. |

## Returns

A `record` with two fields:
- `Direction` (text): Compass direction abbreviation (e.g., `"N"`, `"NE"`, `"ESE"`).
- `Sort` (number): Sort order for the direction (1=N through 16=NNW).

## Example

```powerquery
MeasureBearing(0.785398, 0.523599, -1.5708, -1.0472)
```

Result:

```text
[Direction = "ESE", Sort = 6]
```

## Notes

Input coordinates must be in **radians**, not degrees. Convert degrees to radians by multiplying by `Number.PI / 180`.

Supports 16 compass directions: N, NNE, NE, ENE, E, ESE, SE, SSE, S, SSW, SW, WSW, W, WNW, NW, NNW.

## Related Functions

- [MeasureDistance](MeasureDistance)

## Navigation

- [Back to Geo Functions](Geo-Functions)
- [Back to Home](Home)
