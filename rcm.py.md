# rcm.py

This module provides a function for creating a remote message box on a specified computer using the `win32api` and `win32con` libraries.

## Function

### `create_remote_message_box(computer_name, message, title)`

Creates a message box on a remote computer.

#### Parameters

- `computer_name` (str): The name of the remote computer where the message box should be displayed.

- `message` (str): The message to be displayed in the message box.

- `title` (str): The title of the message box.

#### Return Value

This function does not return any value.

#### Example Usage

```python
import win32api
import win32con

def create_remote_message_box(computer_name, message, title):
    win32api.MessageBox(win32con.NULL, message, title, win32con.MB_OK | win32con.MB_ICONINFORMATION, 0, computer_name)
```

To create a remote message box on a computer named "MyComputer" with a message "Hello World!" and title "Information", you can call the `create_remote_message_box` function as follows:

```python
create_remote_message_box("MyComputer", "Hello World!", "Information")
```

Note: Make sure you have the `win32api` and `win32con` libraries installed before using this function.
