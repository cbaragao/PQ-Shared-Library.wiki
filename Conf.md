# Conf Function

## Description
The `Conf` function takes parameters and provides the confidence interval range.

## Syntax
```powerquery
Conf(z as number, stdev as number, population as number, optional mode as text) as record
```

## Parameters
- `z` (number): The z-score.
- `stdev` (number): The standard deviation.
- `population` (number): The population size.
- `mode` (optional text): The mode, either "s" for sample or "p" for population. Defaults to "s" if not provided.

## Example
```powerquery
= Conf(1.75, 4, 5000, null)
```

### Result
```powerquery
[positive = 0.09900485, negative = -0.09900485]
```

## Detailed Explanation
1. **Check Optional Parameter and Default to "s" for Sample**: 
   ```powerquery
   m = if params{3} = null then "s" else params{3}
   ```
   This step checks if the optional parameter `mode` is provided. If not, it defaults to "s" for sample.

2. **Adjust Population for Samples**: 
   ```powerquery
   n = if m = "p" then params{2} else params{2} -1
   ```
   If the mode is "p" (population), the population size is used as is. Otherwise, 1 is subtracted from the population size for samples.

3. **Calculate the Confidence Interval**: 
   ```powerquery
   ci = params{0} * (params{1} / Number.Sqrt(n))
   ```
   The confidence interval is calculated using the z-score, standard deviation, and adjusted population size.

4. **Return the Result**: 
   ```powerquery
   [positive = ci, negative = -ci]
   ```
   The result is returned as a record containing the positive and negative confidence interval values.

## Metadata
- **Name**: Conf
- **Long Description**: This takes parameters and provides the confidence interval range.
- **Examples**: 
  - **Description**: Based on z-score, standard deviation, population, and optional mode ("s" for sample, "p" for population), this generates a confidence interval.
  - **Code**: `=Conf(1.75, 4, 5000, null)`
  - **Result**: `[positive=0.09900485, negative=-0.09900485]`