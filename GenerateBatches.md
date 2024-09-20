# GenerateBatches

## Description
The `GenerateBatches` function generates batches based on the input parameters: batch size, total size, and base value. It returns a table with the batch ranges and an index column.

## Syntax
```m
GenerateBatches(batch as number, total as number, base as number) as table
```

## Parameters
- `batch` (number): The size of each batch.
- `total` (number): The total size to be divided into batches.
- `base` (number): The starting value for the batches.

## Example
### Description
Generate batches with a batch size of 10, total size of 100, and base value of 1.

### Code
```m
=GenerateBatches(10, 100, 1)
```

### Result
```
#table({"run", "from", "to"}, {{1, 1, 10}, {2, 11, 20}, {3, 21, 30}, {4, 31, 40}, {5, 41, 50}, {6, 51, 60}, {7, 61, 70}, {8, 71, 80}, {9, 81, 90}, {10, 91, 100}})
```

## Metadata
- **Name**: GenerateBatches
- **Long Description**: This function generates batches based on the input parameters: batch size, total size, and base value. It returns a table with the batch ranges and an index column.
- **Examples**:
  - **Description**: Generate batches with a batch size of 10, total size of 100, and base value of 1.
  - **Code**: `=GenerateBatches(10, 100, 1)`
  - **Result**: `#table({"run", "from", "to"}, {{1, 1, 10}, {2, 11, 20}, {3, 21, 30}, {4, 31, 40}, {5, 41, 50}, {6, 51, 60}, {7, 61, 70}, {8, 71, 80}, {9, 81, 90}, {10, 91, 100}})`