# Pearson Function

## Description
The `Pearson` function calculates the Pearson correlation coefficient between two lists of numbers.

## Syntax
```powerquery
Pearson(
  x as list, 
  y as list
) as number
```

## Parameters
- `x` (list): The first list of numbers.
- `y` (list): The second list of numbers.

## Example
```powerquery
=Pearson({1, 2, 3, 4}, {4, 5, 6, 7})
```

### Result
```powerquery
1
```

## Detailed Explanation
1. **Calculate the Sum of List x**: 
   ```powerquery
   sum_x = List.Sum(params{0})
   ```
   Calculates the sum of all elements in list `x`.

2. **Calculate the Sum of List y**: 
   ```powerquery
   sum_y = List.Sum(params{1})
   ```
   Calculates the sum of all elements in list `y`.

3. **Calculate the Sum of Squares of List x**: 
   ```powerquery
   sum_x_sq = List.Accumulate(params{0}, 0, (state, current) => state + Number.Power(current, 2))
   ```
   Calculates the sum of the squares of each element in list `x`.

4. **Calculate the Sum of Squares of List y**: 
   ```powerquery
   sum_y_sq = List.Accumulate(params{1}, 0, (state, current) => state + Number.Power(current, 2))
   ```
   Calculates the sum of the squares of each element in list `y`.

5. **Calculate the Sum of Products of Corresponding Elements in Lists x and y**: 
   ```powerquery
   sum_xy = 
     let   
       l = List.Zip({params{0}, params{1}}),
       tx = List.Transform(l, each _{0} * _{1}),
       sum = List.Sum(tx)
     in 
       sum
   ```
   Calculates the sum of the products of corresponding elements in lists `x` and `y`.

6. **Calculate the Number of Elements in List x**: 
   ```powerquery
   n = List.Count(params{0})
   ```
   Calculates the number of elements in list `x`.

7. **Calculate the Pearson Correlation Coefficient**: 
   ```powerquery
   Result = ((n * sum_xy) - (sum_x * sum_y)) / 
       Number.Sqrt((n * sum_x_sq - Number.Power(sum_x, 2)) * (n * sum_y_sq - Number.Power(sum_y, 2)))
   ```
   Calculates the Pearson correlation coefficient using the formula:
   \[
   r = \frac{n \sum xy - (\sum x)(\sum y)}{\sqrt{[n \sum x^2 - (\sum x)^2][n \sum y^2 - (\sum y)^2]}}
   \]

## Metadata
- **Name**: Pearson
- **Long Description**: This function calculates the Pearson correlation coefficient between two lists of numbers.
- **Examples**: 
  - **Description**: Calculate the Pearson correlation coefficient for two lists of numbers.
  - **Code**: `=Pearson({1, 2, 3, 4}, {4, 5, 6, 7})`
  - **Result**: `1`