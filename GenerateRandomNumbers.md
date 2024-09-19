# GenerateRandomNumbers Function

## Description
The `GenerateRandomNumbers` function generates a list of random numbers up to a specified maximum value. It takes the sample size, seed, and maximum value as inputs and returns a sorted list of distinct random numbers.

## Syntax
```powerquery
GenerateRandomNumbers(
  sample as number, 
  seed as number, 
  max as number
) as list
```

## Parameters
- `sample` (number): The number of random numbers to generate.
- `seed` (number): The seed value for the random number generator.
- `max` (number): The maximum value for the random numbers.

## Example
```powerquery
=GenerateRandomNumbers(10, 12345, 100)
```

### Result
```powerquery
{7, 17, 26, 51, 74, 77, 80, 83}
```

## Detailed Explanation
1. **Calculate the Number of Zeros Needed**: 
   ```powerquery
   len = Text.Length(Text.From(params{2})) - 1
   ```
   Determines the number of zeros needed based on the maximum value.

2. **Generate Zeros as Text**: 
   ```powerquery
   zeros = Text.Repeat("0", len)
   ```
   Generates a string of zeros.

3. **Append Zeros and Convert to Number**: 
   ```powerquery
   places = Number.FromText("1" & zeros)
   ```
   Appends the zeros after a 1 and converts the result to a number.

4. **Generate Random Numbers**: 
   ```powerquery
   generate = 
     List.Select(
       List.Sort(
         List.Distinct(
           List.Transform(
             List.Random(params{0}, params{1}), 
             each Number.RoundAwayFromZero(_ * places, 0)
           )
         ), 
         Order.Ascending
       ), 
       each _ <= params{2}
     )
   ```
   - **List.Random**: Generates a list of random numbers.
   - **List.Transform**: Converts the random numbers to integers.
   - **List.Distinct**: Ensures the numbers are distinct.
   - **List.Sort**: Sorts the numbers in ascending order.
   - **List.Select**: Selects numbers less than or equal to the maximum value.

## Metadata
- **Name**: GenerateRandomNumbers
- **Long Description**: This function generates a list of random numbers up to a specified maximum value. It takes the sample size, seed, and maximum value as inputs and returns a sorted list of distinct random numbers.
- **Examples**: 
  - **Description**: Generate a list of random numbers up to 100.
  - **Code**: `=GenerateRandomNumbers(10, 12345, 100)`
  - **Result**: `{7, 17, 26, 51, 74, 77, 80, 83}`