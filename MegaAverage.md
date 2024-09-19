# MegaAverage Function

## Description
The `MegaAverage` function operates on a list and calculates the arithmetic mean, median, trimmed mean, geometric mean, winsorized mean, and harmonic mean.

## Syntax
```powerquery
MegaAverage(
  l as list
) as record
```

## Parameters
- `l` (list): The list of numbers for which to calculate the various averages.

## Example
```powerquery
=MegaAverage({1, 5, 20, 40, 80, 200})
```

### Result
```powerquery
[arithmetic = 57.67, median = 30, trimmed = 29.2, geometric = 20, winsor = 52.83, harmonic= 4.64]
```

## Detailed Explanation
1. **Function for Trimmed Average**: 
   ```powerquery
   fnGetTrimmed = 
     (lst as list)=>
     let
       Percentile = List.Percentile(lst, {0.25, 0.75}, [PercentileMode=PercentileMode.ExcelInc]),
       IQR = Percentile{1} - Percentile{0},
       Upper = Percentile{1} + (1.5 * IQR),
       Lower = Percentile{0} - (1.5 * IQR),
       Select = List.Select(lst, each _ < Upper and _ > Lower),
       Trimmed =  List.Average(Select)
     in
       Trimmed
   ```
   Calculates the trimmed average by removing outliers.

2. **Function for Geometric Average**: 
   ```powerquery
   fnGetGeomAvg = 
     (lst as list, n as number)=>
     let
       log = List.Transform(lst, each Number.Ln(_)),
       log_avg = Number.Exp(List.Sum(log)/ n )
     in  
       log_avg
   ```
   Calculates the geometric average by taking the natural log of each number, averaging them, and then applying the exponential function.

3. **Function for Winsorized Average**: 
   ```powerquery
   fnGetWinsorAvg = 
     (lst as list)=>
     let 
       pcntl = List.Percentile(lst, {0.05, 0.95}, [PercentileMode=PercentileMode.ExcelInc]),
       replace = List.Transform(lst, each if _ < pcntl{0} then pcntl{0} else if _ > pcntl{1} then pcntl{1} else _),
       winsor_avg = List.Average(replace)
     in   
       winsor_avg
   ```
   Calculates the winsorized average by replacing outliers with the nearest values within the 5th and 95th percentiles.

4. **Function for Harmonic Mean**: 
   ```powerquery
   fnGetHarmonicAvg = 
     (lst as list, n as number)=>
     let 
       reciprocals = List.Transform(lst, each 1/_),
       sum_reciprocals = List.Sum(reciprocals),
       harmonic = n / sum_reciprocals
     in   
       harmonic
   ```
   Calculates the harmonic mean by taking the reciprocals of each number, summing them, and then dividing the count by this sum.

5. **Calling the Functions**: 
   ```powerquery
   count = List.Count(params{0}),
   arith = List.Average(params{0}),
   med = List.Median(params{0}),
   trim = fnGetTrimmed(params{0}),
   geom = fnGetGeomAvg(params{0}, count),
   wins = fnGetWinsorAvg(params{0}),
   harm = fnGetHarmonicAvg(params{0}, count)
   ```
   Calls each of the functions to calculate the respective averages.

6. **Return as a Record**: 
   ```powerquery
   [
     arithmetic = arith, 
     median = med, 
     trimmed = trim, 
     geometric = geom, 
     winsor = wins, 
     harmonic = harm,
     usage = "Median: Consider when the data is skewed and there are outliers present  #(lf)" &
             "Trimmed: Consider using when you want to minimize standard error in a dataset with small deviations from normality #(lf)" &
             "Geometric: Consider when numbers are positive, exponential, and meant to be multiplied together. Example: Average growth rate, interest rates. #(lf)" &
             "Winsor: Consider using when outliers are present and you want to limit their effect #(lf)" &
             "Harmonic: Consider using on ratios or fractions, like miles per hour #(lf)"
   ]
   ```
   Returns the calculated averages as a record.

## Metadata
- **Name**: MegaAverage
- **Long Description**: This function operates on a list and calculates the arithmetic mean, median, trimmed mean, geometric mean, winsorized mean, and harmonic mean.
- **Examples**: 
  - **Description**: This provides the different values for an example list.
  - **Code**: `=MegaAverage({1, 5, 20, 40, 80, 200})`
  - **Result**: `[arithmetic = 57.67, median = 30, trimmed = 29.2, geometric = 20, winsor = 52.83, harmonic= 4.64]`