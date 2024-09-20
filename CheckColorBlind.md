# CheckColorBlind

## Description
The `CheckColorBlind` function returns a table of results applying different levels of severity for protanomaly, deuteranomaly, and tritanomaly color blindness.

## Syntax
```m
CheckColorBlind(HEX as text) as table
```

## Parameters
- `HEX` (text): The hex value of the color to be checked.

## Example
### Description
This provides a table of results for the color red.

### Code
```m
CheckColorBlind("#FF0000")
```

### Result
```
Severity	Protanomaly	Deuteranomaly	Tritanomaly
------------------------------------------------------------
0		#FF0000		#FF0000		#FF0000
0.1		#DA0701		#DD0D01		#EC0502
0.2		#BB0D01		#C21702		#E40803
0.3		#A11202		#AC2002		#E70703
0.4		#891502		#9A2802		#F20403
0.5		#751802		#8C2E03		#FF0202
0.6		#621A02		#7F3403		#FF0800
0.7		#521B02		#753A03		#FF0F01
0.8		#421C02		#6C3F03		#FF1401
0.9		#341D01		#644303		#FF1600
1		#271D01		#5E4703		#FF1401
...
```

## Metadata
- **Name**: CheckColorBlind
- **Long Description**: This function returns a table of results applying different levels of severity for protanomaly, deuteranomaly, and tritanomaly color blindness.
- **Examples**:
  - **Description**: This provides a table of results for the color red.
  - **Code**: `CheckColorBlind("#FF0000")`
  - **Result**: 
    ```
    Severity	Protanomaly	Deuteranomaly	Tritanomaly
    ------------------------------------------------------------
    0		#FF0000		#FF0000		#FF0000
    0.1		#DA0701		#DD0D01		#EC0502
    0.2		#BB0D01		#C21702		#E40803
    0.3		#A11202		#AC2002		#E70703
    0.4		#891502		#9A2802		#F20403
    0.5		#751802		#8C2E03		#FF0202
    0.6		#621A02		#7F3403		#FF0800
    0.7		#521B02		#753A03		#FF0F01
    0.8		#421C02		#6C3F03		#FF1401
    0.9		#341D01		#644303		#FF1600
    1		#271D01		#5E4703		#FF1401

