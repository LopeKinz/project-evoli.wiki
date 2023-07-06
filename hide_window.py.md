
# hide_window.py

This module provides a function to hide the console window in Windows.

## Usage

To use this module, you need to import it and call the `Hide()` function.

```python
from hide_window import Hide

Hide()
```

## Requirements

This module requires the following dependencies:

- `win32console`
- `win32gui`

You can install these dependencies using the following command:

```bash
pip install pywin32
```

## Function

### Hide()

This function hides the console window in Windows. It uses the `win32console` and `win32gui` libraries to achieve this.

```python
Hide()
```

This function has no parameters.

#### Example

```python
from hide_window import Hide

Hide()
```

This example demonstrates how to import the `hide_window` module and call the `Hide()` function to hide the console window.
