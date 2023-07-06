# clip.py

This module provides a function to retrieve the text content from the clipboard on Windows systems.

## Prerequisites

- Python 3.x
- `ctypes` module

## Usage

To use this module, follow the instructions below:

1. Import the module:

   ```python
   import clip
   ```

2. Call the `get_clip()` function to retrieve the text content from the clipboard:

   ```python
   text = clip.get_clip()
   print(text)
   ```

   The `get_clip()` function returns the text content from the clipboard as a string.

## Example

Here's an example that demonstrates the usage of the `get_clip()` function:

```python
import clip

text = clip.get_clip()
print(text)
```

## Notes

- This module is designed to work specifically on Windows systems.
- The `ctypes` module is used to interact with the Windows API functions for clipboard manipulation.
- The function assumes that the clipboard contains plain text (`CF_TEXT` format). If the clipboard data is not in plain text format, the function will not retrieve any data.

Please note that this module is intended for use in Windows environments only.