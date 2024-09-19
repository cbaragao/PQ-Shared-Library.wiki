# Benford Function

## Description
The `Benford` function provides a Benford analysis for (up to) the first three digits of a number.

## Syntax
```powerquery
Benford(num as number) as record
```

## Parameters
- `num` (number): The number to be analyzed.

## Example
```powerquery
= Benford(12345)
```

### Result
```powerquery
[Digit_One = 0.3010, Digit_Two = 0.1761, Digit_Three = 0.1249]
```

## Detailed Explanation
1. **Calculate the Length of the Number**: 
   ```powerquery
   len = Text.Length(Text.From(params{0}))
   ```
   This step calculates the length of the number.

2. **Extract the First, Second, and Third Digits**: 
   ```powerquery
   first  = if len >=1 then Number.From(Text.ToList(Text.From(params{0})){0}) else null, 
   second = if len >= 2 then Number.From(Text.ToList(Text.From(params{0})){1}) else null, 
   third  = if len >=3 then Number.From(Text.ToList(Text.From(params{0})){2}) else null
   ```
   The first, second, and third digits are extracted from the number.

3. **Calculate the Benford Probabilities**: 
   ```powerquery
   d1 = try Number.Log10(1 + (1 / first)) otherwise null, 
   d2 = try Number.Log10(1 + (1 / ((10 * first) + second))) otherwise null, 
   d3 = try Number.Log10(1 + (1 / ((100 * first) + (10 * second) + third))) otherwise null
   ```
   The Benford probabilities for the first, second, and third digits are calculated.

4. **Return the Result**: 
   ```powerquery
   return = [Digit_One = d1, Digit_Two = d2, Digit_Three = d3]
   ```
   The result is returned as a record containing the probabilities for the first, second, and third digits.

## Metadata
- **Name**: Benford
- **Long Description**: This provides a Benford analysis for (up to) the first three digits of a number.