Welcome to the pylamine wiki!

## Goals

1. Robust library for interop with Calamine from Python.
2. [Undecided] Add methods for writing to Excel.
3. Default is a minimum state package for optimal Excel de-serialization for reading with IO buffers.

## Basic usage

**NOTE: `pylamine` is favoring iteration over API stability.**

To read `CalamineRow`s from Excel files in Python:

```python
from pylamine import get_sheet_data

data = get_sheet_data("path.xlsx", sheet=0)
```

To read `CalamineRow`s from Excel files in Python with sheet names:

```python
from pylamine import get_sheet_data

data = get_sheet_data("path.xlsx", sheet="Sheet1")
```

To read sheet names from Excel files:

```python
from pylamine import get_sheet_names

sheet_names = get_sheet_names("path.xlsx")
```

To read all *sheets* from Excel files:

```python
from pylamine import get_sheets

sheets = get_sheets("path.xlsx")
sheets
```
```
[("Sheet1", [["a", "b", "c"]])
```

Note that `v0.1.x` focuses on `CalamineRow`s. In future versions `pylamine` will use more columnar-friendly formats.