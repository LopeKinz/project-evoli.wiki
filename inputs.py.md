
# inputs.py

This is a module for blocking and unblocking user input on Windows using the ctypes library.

## Usage

To use this module, you need to import it in your Python code. Here's how you can import it:

```python
import inputs
```

## Functions

### block()

The `block()` function blocks user input on the Windows operating system. It checks if the current user has administrative privileges and then blocks the input if the user is an admin.

#### Parameters

This function does not accept any parameters.

#### Return Value

- If the user is an admin and the input is successfully blocked, it returns the string "Blocked".
- If the user is not an admin, it returns the string "No Admin".

#### Example

```python
result = inputs.block()
print(result)  # Output: "Blocked" or "No Admin"
```

### unblock()

The `unblock()` function unblocks user input on the Windows operating system. It checks if the current user has administrative privileges and then unblocks the input if the user is an admin.

#### Parameters

This function does not accept any parameters.

#### Return Value

- If the user is an admin and the input is successfully unblocked, it returns the string "Unblocked".
- If the user is not an admin, it returns the string "No Admin".

#### Example

```python
result = inputs.unblock()
print(result)  # Output: "Unblocked" or "No Admin"
```

## Notes

- This module uses the `ctypes` library, so make sure it is installed before using this module.
- This module is specifically designed for Windows operating systems.
- Administrative privileges are required to block or unblock user input.

