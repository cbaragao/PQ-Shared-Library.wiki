# Switch

## Description
The `Switch` function evaluates a value against a list of functions and returns the corresponding result. It takes a value, a list of functions and results, and a default value. If the value matches a function, the corresponding result is returned; otherwise, the default value is returned.

## Syntax
```m
Switch(value as any, l as list, default as any) as any
```

## Parameters
- `value` (any): The value to be evaluated.
- `l` (list): A list of functions and corresponding results.
- `default` (any): The default value to return if no match is found.

## Example
### Description
Evaluate a value against a list of functions and return the corresponding result.

### Code
```m
=Switch(5, {each _ < 10, "Less than 10", each _ >= 10, "10 or more"}, "No match")
```

### Result
```
"Less than 10"
```

### Description
Evaluate a value against a list of functions and return the default value if no match is found.

### Code
```m
=Switch(15, {each _ < 10, "Less than 10", each _ >= 10, "10 or more"}, "No match")
```

### Result
```
"10 or more"
```

## Metadata
- **Name**: Switch
- **Long Description**: This function evaluates a value against a list of functions and returns the corresponding result. It takes a value, a list of functions and results, and a default value. If the value matches a function, the corresponding result is returned; otherwise, the default value is returned.
- **Examples**:
  - **Description**: Evaluate a value against a list of functions and return the corresponding result.
  - **Code**: `=Switch(5, {each _ < 10, "Less than 10", each _ >= 10, "10 or more"}, "No match")`
  - **Result**: `"Less than 10"`
  - **Description**: Evaluate a value against a list of functions and return the default value if no match is found.
  - **Code**: `=Switch(15, {each _ < 10, "Less than 10", each _ >= 10, "10 or more"}, "No match")`
  - **Result**: `"10 or more"`