# Z Function

## Description
The `Z` function provides lookup capabilities on the Standard Table for Z Scores. It can be used to find the z-score or the confidence level based on the type of test specified.

## Syntax
```powerquery
Z(
  test_type as text, 
  value as number
) as record
```

## Parameters
- `test_type` (text): The type of test being performed. It can be:
  - `t`: Two-tailed test
  - `l`: Left-tailed test
  - `r`: Right-tailed test
  - `z`: Lookup based on z-score
- `value` (number): The confidence level or the z-score to be looked up.

## Example
```powerquery
=Z("r", 0.95)
```

## Detailed Explanation
1. **Define the Standard Normal Distribution Table**: 
   ```powerquery
   standard = Table.FromRecords(
     {
       [z = -3.99, area_left = 0.00003, area_right = 0.99997, position = "below mean"],
       [z = -3.98, area_left = 0.00003, area_right = 0.99997, position = "below mean"],
       [z = -3.97, area_left = 0.00004, area_right = 0.99996, position = "below mean"],
       [z = -3.96, area_left = 0.00004, area_right = 0.99996, position = "below mean"],
       ...
     },
     type table [z = number, area_left = number, area_right = number, position = text]
   )
   ```
   Defines the standard normal distribution table with z-scores and corresponding areas.

2. **Check the Test Type**: 
   ```powerquery
   v = if params{0} <> "z" then Number.RoundAwayFromZero(1 - params{1}, 3) else params{1}
   ```
   Adjusts the value based on the test type.

3. **Lookup Values Based on Test Type**: 
   ```powerquery
   get_values =
     if params{0} = "r" then
       Table.ToRecords(Table.LastN(Table.SelectRows(standard, each Number.RoundAwayFromZero([area_right], 3) = v), 1))
     else if params{0} = "l" then
       Table.ToRecords(Table.FirstN(Table.SelectRows(standard, each Number.RoundAwayFromZero([area_left], 3) = v), 1))
     else if params{0} = "t" then
       Table.SelectRows(standard, each Number.RoundAwayFromZero([area_left], 3) = Number.RoundAwayFromZero(v / 2, 3) or Number.RoundAwayFromZero([area_right], 3) = Number.RoundAwayFromZero(v / 2, 3))
     else
       Table.SelectRows(standard, each [z] = v)
   ```
   Looks up the values based on the specified test type.

4. **Return the Result**: 
   ```powerquery
   return = [
     z = z_score,
     area_left = area_left,
     area_right = area_right,
     position = if z_score < 0 then "below mean" else "above mean"
   ]
   ```
   Returns the z-score, area to the left, area to the right, and the position relative to the mean.

## Metadata
- **Name**: Z
- **Long Description**: This function provides lookup capabilities on the Standard Table for Z Scores. The second value is either the confidence level you are looking for or the z-score you are looking up.
- **Examples**: 
  - **Description**: The test types can be the following: `t` = two-tailed test; `l` = left-tailed test; `r` = right-tailed test; `z` = lookup based on z score
  - **Code**: `Z("r", 0.95)`
  - **Result**: `[z=1.64, area_left = 0.9495, area_right=0.0505, position= above mean]`