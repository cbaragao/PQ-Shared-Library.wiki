# GetFactors Function

## Description
The `GetFactors` function generates and returns a sorted list of all factors of a given number.

## Syntax
```powerquery
GetFactors(
  num as number
) as list
```

## Parameters
- `num` (number): The number for which to generate factors.

## Example
```powerquery
=GetFactors(28)
```

### Result
```powerquery
{1, 2, 4, 7, 14, 28}
```

## Detailed Explanation
1. **Function to Generate Factors**: 
   ```powerquery
   fnFactors = (x as number) =>
     List.Generate(
       () => [f1 = 1, f2 = x, non_integer = true], 
       each [f1] <= params{0}, 
       each [
         f1     = [f1] + 1, 
         f2     = x / ([f1] + 1), 
         non_integer = Text.Contains(Text.From(x / ([f1] + 1)), ".")
       ]
     )
   ```
   Generates pairs of factors for the given number.

2. **Select Only Integer Factors**: 
   ```powerquery
   sel = List.Select(fnFactors(params{0}), each _[non_integer] = false)
   ```
   Filters out non-integer factors.

3. **Convert the List of Factors to a Table**: 
   ```powerquery
   converted = Table.FromList(sel, Splitter.SplitByNothing(), {"Factors"}, null, ExtraValues.Error)
   ```
   Converts the list of factors to a table.

4. **Expand the Table to Separate Columns for Each Factor**: 
   ```powerquery
   expanded = Table.ExpandRecordColumn(converted, "Factors", {"f1", "f2"}, {"f1", "f2"})
   ```
   Expands the table to have separate columns for each factor.

5. **Combine and Sort the Factors**: 
   ```powerquery
   return = List.Sort(List.Union({expanded[f1], expanded[f2]}), Order.Ascending)
   ```
   Combines and sorts the factors in ascending order.

## Metadata
- **Name**: GetFactors
- **Long Description**: This function generates and returns a sorted list of all factors of a given number.
- **Examples**: 
  - **Description**: Get the factors of 28.
  - **Code**: `=GetFactors(28)`
  - **Result**: `{1, 2, 4, 7, 14, 28}`