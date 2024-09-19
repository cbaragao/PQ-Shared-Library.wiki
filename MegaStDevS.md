# MegaStDevSample Function

## Description
The `MegaStDevSample` function operates on a list and calculates different means and uses those means as part of a sample standard deviation calculation.

## Syntax
```powerquery
MegaStDevSample(
  l as list
) as record
```

## Parameters
- `l` (list): The list of numbers for which to calculate the various standard deviations.

## Example
```powerquery
=pqmath.MegaStDevSample({1, 5, 10, 20, 22})
```

### Result
```powerquery
[arithmetic = 9.18, trimmed = 9.18, geometric = 10.32, winsor = 9.18, harmonic= 12.83]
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

5. **Function to Manually Calculate Standard Deviation for a Sample Population**: 
   ```powerquery
   fnStDevSample = 
     (lst as list, rcd as text, degrees as number) =>
     let 
       stdev = Number.Sqrt(
                  List.Sum(
                    List.Transform(
                      lst, 
                      each Record.Field(_,rcd)
                    )
                  )
                  / degrees
                )
     in   
       stdev
   ```
   Manually calculates the standard deviation for a sample population.

6. **Calling the Functions**: 
   ```powerquery
   count = List.Count(params{0}),
   arith = List.Average(params{0}),
   trim = fnGetTrimmed(params{0}),
   geom = fnGetGeomAvg(params{0}, count),
   wins = fnGetWinsorAvg(params{0}),
   harm = fnGetHarmonicAvg(params{0}, count),
   dof = count -1,
   loop = 
     List.Generate(
       ()=>[
         i = 0, 
         a = Number.Power(params{0}{0} - arith, 2),
         t = Number.Power(params{0}{0} - trim, 2),
         g = Number.Power(params{0}{0} - geom, 2),
         w = Number.Power(params{0}{0} - wins, 2),
         h = Number.Power(params{0}{0} - harm, 2)    
       ], 
       each [i] <= dof, 
       each [
         i=[i]+1,
         a = Number.Power(params{0}{[i]+1} - arith, 2),
         t = Number.Power(params{0}{[i]+1} - trim, 2),
         g = Number.Power(params{0}{[i]+1} - geom, 2),
         w = Number.Power(params{0}{[i]+1} - wins, 2),
         h = Number.Power(params{0}{[i]+1} - harm, 2)    
       ])
   ```
   Calls each of the functions to calculate the respective standard deviations.

7. **Return as a Record**: 
   ```powerquery
   [
     arithmetic = List.StandardDeviation(params{0}),
     trimmed = fnStDevSample(loop, "t", dof), 
     geometric = fnStDevSample(loop, "g", dof), 
     winsor = fnStDevSample(loop, "w", dof), 
     harmonic = fnStDevSample(loop, "h", dof),
     usage = "Arithmetic: Standard deviation for sample population based on arithmetic mean #(lf)" &
             "Trimmed: Consider using when you want to minimize standard error in a dataset with small deviations from normality #(lf)" &
             "Geometric: Consider when numbers are positive, exponential, and meant to be multiplied together. Example: Average growth rate, interest rates. #(lf)" &
             "Winsor: Consider using when outliers are present and you want to limit their effect #(lf)" &
             "Harmonic: Consider using on ratios or fractions, like miles per hour #(lf)"
   ]
   ```
   Returns the calculated standard deviations as a record.

## Metadata
- **Name**: MegaStDevSample
- **Long Description**: This function operates on a list and calculates different means and uses those means as part of a sample standard deviation calculation.
- **Examples**: 
  - **Description**: This provides the different values for an example list.
  - **Code**: `= MegaStDevSample({1, 5, 10, 20, 22})`
  - **Result**: `[arithmetic = 9.18, trimmed = 9.18, geometric = 10.32, winsor = 9.18, harmonic= 12.83]`
