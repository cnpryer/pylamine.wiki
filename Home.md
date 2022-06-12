Welcome to the pylamine wiki!

## Goals

1. Robust library for interop with Calamine from Python.
2. [Undecided] Add methods for writing to Excel.
3. Default is a minimum state package for optimal Excel de-serialization for reading with IO buffers.

## Pre-`v0.2.0`

To read `CalamineRow`s from Excel files in Python:

```python
from pylamine import get_sheet_data


data = get_sheet_data("path.xlsx", sheet=0)
```