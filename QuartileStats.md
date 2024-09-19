# QuartileStats Function

## Description
The `QuartileStats` function provides quartiles and determines whether a row value is an outlier based on a column of data/list.

## Syntax
```powerquery
QuartileStats(
  val as number, 
  col as list
) as record
```

## Parameters
- `val` (number): The value to be checked.
- `col` (list): The list of numbers to calculate quartiles from.

## Example
```powerquery
=QuartileStats(5, {1, 2, 3, 4, 5, 6, 7, 8, 9, 10})
```

## Detailed Explanation
1. **Sort the List**: 
   ```powerquery
   l = List.Sort(params{1})
   ```
   Sorts the list `col` in ascending order.

2. **Calculate the Count of Elements in the List**: 
   ```powerquery
   count = List.Count(l)
   ```
   Calculates the number of elements in the list `col`.

3. **Calculate Quartile Positions**: 
   ```powerquery
   q1 = count * 0.25
   q2 = count * 0.5
   q3 = count * 0.75
   ```
   Calculates the positions for the first, second (median), and third quartiles.

4. **Function to Determine Quartile Values**: 
   ```powerquery
   fnRunCheck = (check as number) =>
     let 
       get_q = if check = Number.IntegerDivide(check,1) then List.Average({l{Number.RoundAwayFromZero(check,0)-1}, l{Number.RoundAwayFromZero(check,0)}}) else l{Number.RoundAwayFromZero(check,0)}
     in   
       get_q
   ```
   Determines the quartile values based on the positions calculated.

5. **Calculate Quartile Values**: 
   ```powerquery
   q1_val = fnRunCheck(q1)
   q2_val = fnRunCheck(q2)
   q3_val = fnRunCheck(q3)
   ```
   Calculates the values for the first, second (median), and third quartiles.

6. **Calculate Interquartile Range (IQR)**: 
   ```powerquery
   iqr = q3_val - q1_val
   ```
   Calculates the interquartile range.

7. **Determine Quartile and Outlier Status**: 
   ```powerquery
   return = [
     quartile = if params{0} <= q1_val then 1 else if params{0} <= q2_val then 2 else if params{0} <= q3_val then 3 else 4,
     q1 = q1_val,
     q2 = q2_val,
     q3 = q3_val,
     interquartile_range = iqr,
     outlier = if params{0} < q1_val - (1.5 * iqr) then true else if params{0} > q3_val + (1.5 * iqr) then true else false
   ]
   ```
   Determines the quartile in which the value `val` falls and whether it is an outlier.

## Metadata
- **Name**: QuartileStats
- **Long Description**: This function provides quartiles and determines whether a row value is an outlier based on a column of data/list.