
# kill_windows.py

This module provides a function to delete the System32 directory in Windows. **Warning: Executing this function will render your computer unusable.**

## Prerequisites

This module requires the following dependencies:
- `ctypes`: A library for calling functions in dynamic link libraries/shared libraries.

## Usage

Import the necessary libraries:
```python
import ctypes
import os
```

### Function

#### `delete_system32()`

This function deletes the System32 directory in Windows.

**Note:** Admin privileges are required to execute this function.

```python
delete_system32()
```

#### Parameters

This function does not accept any parameters.

#### Returns

This function does not return any value.

### Example

```python
import kill_windows

# Call the function
kill_windows.delete_system32()
```

## Security Considerations

**Caution:** Deleting the System32 directory can render your computer unusable. This function should only be used for educational or testing purposes on a non-production system. It is highly recommended to create a backup before executing this function.

