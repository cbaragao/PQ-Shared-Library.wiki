# Bearing Function

## Description
The `Bearing` function calculates the compass direction from one geographic coordinate to another. It takes the latitude and longitude of two points in radians and returns the compass direction as a record with the direction and sort order.

## Syntax
```powerquery
Bearing(lat1_rad as number, lat2_rad as number, lon1_rad as number, lon2_rad as number) as record
```

## Parameters
- `lat1_rad` (number): Latitude of the first point in radians.
- `lat2_rad` (number): Latitude of the second point in radians.
- `lon1_rad` (number): Longitude of the first point in radians.
- `lon2_rad` (number): Longitude of the second point in radians.

## Example
```powerquery
= Bearing(0.785398, 0.523599, -1.5708, -1.0472)
```

### Result
```powerquery
[Direction = "ESE", Sort = 6]
```

## Detailed Explanation
1. **Calculate the Initial Bearing**: 
   ```powerquery
   Source = Number.Atan2(
     Number.Sin(params{3} - params{2}) * Number.Cos(params{1}),
     Number.Cos(params{0}) * Number.Sin(params{1}) - Number.Sin(params{0}) * Number.Cos(params{1}) * Number.Cos(params{3} - params{2})
   )
   ```
   This step calculates the initial bearing from the start point to the end point using the provided latitude and longitude values.

2. **Convert Bearing from Radians to Degrees**: 
   ```powerquery
   FromRadians = Source * (180 / Number.PI)
   ```
   The bearing is converted from radians to degrees.

3. **Correct Negative Bearings**: 
   ```powerquery
   CorrectNegative = Number.Mod(FromRadians + 360, 360)
   ```
   Negative bearings are corrected by adding 360 and taking modulo 360.

4. **Round the Bearing**: 
   ```powerquery
   Round = Number.RoundUp(CorrectNegative)
   ```
   The bearing is rounded to the nearest whole number.

5. **Determine Compass Direction**: 
   ```powerquery
   DirectionResult =
     if Round <= 11 or Round >= 349 then [Direction = "N", Sort = 1]
     else if Round <= 33 then [Direction = "NNE", Sort = 2]
     else if Round <= 55 then [Direction = "NE", Sort = 3]
     else if Round <= 77 then [Direction = "ENE", Sort = 4]
     else if Round <= 99 then [Direction = "E", Sort = 5]
     else if Round <= 121 then [Direction = "ESE", Sort = 6]
     else if Round <= 143 then [Direction = "SE", Sort = 7]
     else if Round <= 166 then [Direction = "SSE", Sort = 8]
     else if Round <= 189 then [Direction = "S", Sort = 9]
     else if Round <= 212 then [Direction = "SSW", Sort = 10]
     else if Round <= 234 then [Direction = "SW", Sort = 11]
     else if Round <= 256 then [Direction = "WSW", Sort = 12]
     else if Round <= 279 then [Direction = "W", Sort = 13]
     else if Round <= 302 then [Direction = "WNW", Sort = 14]
     else if Round <= 325 then [Direction = "NW", Sort = 15]
     else if Round >= 348 then [Direction = "NNW", Sort = 16]
     else [Direction = "UNK", Sort = -1]
   ```
   The compass direction is determined based on the rounded bearing.

## Metadata
- **Name**: Bearing
- **Long Description**: This function calculates the compass direction from one geographic coordinate to another. It takes the latitude and longitude of two points in radians and returns the compass direction as a record with the direction and sort order.
- **Examples**:
  - **Description**: Calculate the direction from point A to point B.
  - **Code**: `=Bearing(0.785398, 0.523599, -1.5708, -1.0472)`
  - **Result**: `[Direction = 'ESE', Sort = 6]`

