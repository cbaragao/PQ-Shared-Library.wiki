# Corr Function

## Description
The `Corr` function takes a table and generates a Correlation Matrix table.

## Syntax
```powerquery
Corr(t as table) as table
```

## Parameters
- `t` (table): The input table containing numerical columns.

## Example
```powerquery
= pqmath.Corr(Source)
```

### Result
```powerquery
Correlation matrix table based on number columns in table passed in.
```

## Detailed Explanation
1. **Transform Columns to Numbers**: 
   ```powerquery
   x1 = List.Transform(x, each Number.From(_))
   y1 = List.Transform(y, each Number.From(_))
   ```
   Converts the elements of the input lists `x` and `y` to numbers.

2. **Calculate Sums and Squares**: 
   ```powerquery
   sum_x = List.Sum(x1)
   sum_y = List.Sum(y1)
   sum_x_sq = List.Accumulate(x1, 0, (state, current) => Number.From(state) + Number.Power(Number.From(current), 2))
   sum_y_sq = List.Accumulate(y1, 0, (state, current) => Number.From(state) + Number.Power(Number.From(current), 2))
   ```
   Calculates the sum and sum of squares for the lists `x1` and `y1`.

3. **Calculate Sum of Products**: 
   ```powerquery
   sum_xy = let l = List.Zip({x1, y1}), tx = List.Transform(l, each _{0} * _{1}), sum = List.Sum(tx) in sum
   ```
   Calculates the sum of the products of corresponding elements in `x1` and `y1`.

4. **Calculate Correlation Coefficient**: 
   ```powerquery
   n = List.Count(x1)
   r = ((n * sum_xy) - (sum_x * sum_y)) / Number.Sqrt((n * sum_x_sq - Number.Power(sum_x, 2)) * (n * sum_y_sq - Number.Power(sum_y, 2)))
   ```
   Computes the correlation coefficient `r`.

5. **Generate Variable Pairs**: 
   ```powerquery
   vars = Table.RenameColumns(Table.TransformColumnTypes(Table.FromList(Table.SelectRows(Table.Schema(params{0}), each _[Kind] = "number")[Name]), {"Column1", type text}), {"Column1", "Vars"})
   add_vars = Table.AddColumn(vars, "variables", each vars)
   expand_vars = Table.ExpandTableColumn(add_vars, "variables", {"Vars"}, {"Vars.1"})
   rename = Table.RenameColumns(expand_vars, {{"Vars", "Var1"}, {"Vars.1", "Var2"}})
   sel = Table.SelectRows(Table.TransformColumnTypes(rename, {{"Var2", type text}}), each _[Var1] <> _[Var2])
   ```
   Creates pairs of numerical variables from the input table.

6. **Calculate Correlations for Variable Pairs**: 
   ```powerquery
   corr = Table.AddColumn(sel, "Corr", each correlation(Table.ToList(Table.TransformColumnTypes(Table.SelectColumns(params{0}, [Var1]), {[Var1], type text})), Table.ToList(Table.TransformColumnTypes(Table.SelectColumns(params{0}, [Var2]), {[Var2], type text}))))
   ```
   Adds a column with the correlation coefficient for each pair of variables.

7. **Sort and Pivot the Table**: 
   ```powerquery
   sort = Table.Sort(corr, {{"Var1", Order.Ascending}, {"Var2", Order.Ascending}})
   pivot = Table.Pivot(sort, List.Distinct(sort[Var2]), "Var2", "Corr")
   ```
   Sorts the table and pivots it to create the correlation matrix.

8. **Transform Column Types and Replace Nulls**: 
   ```powerquery
   numcols = Table.SelectRows(Table.Schema(pivot), each _[Kind] <> "text")[Name]
   types = Table.TransformColumnTypes(pivot, List.Zip({numcols, List.Repeat({type number}, List.Count(numcols))}))
   replace_ones = Table.ReplaceValue(types, null, 1, Replacer.ReplaceValue, numcols)
   ```
   Ensures all columns are of type number and replaces null values with 1.

9. **Reorder Columns**: 
   ```powerquery
   reorder = Table.ReorderColumns(replace_ones, List.Combine({{"Var1"}, replace_ones[Var1]}))
   ```
   Reorders the columns to match the original order.

## Metadata
- **Name**: Corr
- **Long Description**: This function takes a table and generates a Correlation Matrix table.
- **Examples**: 
  - **Description**: This provides a correlation matrix based on table `t`.
  - **Code**: `=Corr(Source)`
  - **Result**: `Correlation matrix table based on number columns in table passed in.`