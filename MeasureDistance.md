# MeasureDistance

Home > [Geo Functions](Geo-Functions) > MeasureDistance

## Summary

Calculates the distance between two geographic coordinates using the Haversine formula.

## Syntax

```powerquery
MeasureDistance(lat1 as number, lon1 as number, lat2 as number, lon2 as number, optional measure as number) as number
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| lat1 | number | Yes | Latitude of the first point in decimal degrees. |
| lon1 | number | Yes | Longitude of the first point in decimal degrees. |
| lat2 | number | Yes | Latitude of the second point in decimal degrees. |
| lon2 | number | Yes | Longitude of the second point in decimal degrees. |
| measure | number | No | Unit of measurement: omit or `0` for kilometers, `1` for miles. Defaults to kilometers. |

## Returns

A `number` representing the distance between the two points, rounded to 4 decimal places.

## Example

```powerquery
MeasureDistance(34.0522, -118.2437, 40.7128, -74.0060)
```

Result:

```text
3935.7463
```

```powerquery
MeasureDistance(34.0522, -118.2437, 40.7128, -74.0060, 1)
```

Result:

```text
2446.9457
```

## Notes

Input coordinates must be in **decimal degrees** (e.g., `34.0522` for Los Angeles). The function internally converts them to radians for the Haversine calculation.

## Related Functions

- [MeasureBearing](MeasureBearing)

## Navigation

- [Back to Geo Functions](Geo-Functions)
- [Back to Home](Home)
