# CalculateDistance Function

## Description
The `CalculateDistance` function calculates the distance between two geographic coordinates using the Haversine formula. It takes the latitude and longitude of two points and returns the distance in kilometers by default, or in miles if specified.

## Syntax
```powerquery
CalculateDistance(lat1 as number, lon1 as number, lat2 as number, lon2 as number, optional measure as number) as number
```

## Parameters
- `lat1` (number): Latitude of the first point.
- `lon1` (number): Longitude of the first point.
- `lat2` (number): Latitude of the second point.
- `lon2` (number): Longitude of the second point.
- `measure` (optional number): Unit of measurement (1 for miles, default is kilometers).

## Example
```powerquery
= CalculateDistance(34.0522, -118.2437, 40.7128, -74.0060)
```

### Result
```powerquery
3935.7463
```

## Example (Miles)
```powerquery
= CalculateDistance(34.0522, -118.2437, 40.7128, -74.0060, 1)
```

### Result
```powerquery
2446.9457
```

## Detailed Explanation
1. **Calculate the Difference in Latitude and Longitude**: 
   ```powerquery
   dLat = (params{2} - params{0}) * Number.PI / 180.0,
   dLon = (params{3} - params{1}) * Number.PI / 180.0
   ```
   This step calculates the difference in latitude and longitude in radians.

2. **Convert Latitudes to Radians**: 
   ```powerquery
   latitude1 = params{0} * Number.PI / 180.0,
   latitude2 = params{2} * Number.PI / 180.0
   ```
   The latitudes are converted to radians.

3. **Apply the Haversine Formula**: 
   ```powerquery
   a = (Number.Power(Number.Sin(dLat / 2), 2) + 
        Number.Power(Number.Sin(dLon / 2), 2) * 
        Number.Cos(latitude1) * Number.Cos(latitude2))
   ```
   The Haversine formula is applied to calculate the distance.

4. **Determine the Radius of the Earth**: 
   ```powerquery
   r = if params{4} = 1 then 3961 else 6371
   ```
   The radius of the Earth is determined based on the unit of measurement (3961 miles or 6371 kilometers).

5. **Calculate the Distance**: 
   ```powerquery
   c = 2 * Number.Asin(Number.Sqrt(a)),
   result = Number.RoundAwayFromZero(r * c, 4)
   ```
   The distance is calculated and rounded to 4 decimal places.

## Metadata
- **Name**: CalculateDistance
- **Long Description**: This function calculates the distance between two geographic coordinates using the Haversine formula. It takes the latitude and longitude of two points and returns the distance in kilometers by default, or in miles if specified.
- **Examples**:
  - **Description**: Calculate the distance between two points in kilometers.
  - **Code**: `=CalculateDistance(34.0522, -118.2437, 40.7128, -74.0060)`
  - **Result**: `3935.7463`
  - **Description**: Calculate the distance between two points in miles.
  - **Code**: `=CalculateDistance(34.0522, -118.2437, 40.7128, -74.0060, 1)`
  - **Result**: `2446.9457`