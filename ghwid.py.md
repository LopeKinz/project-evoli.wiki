

---

# ghwid.py

`ghwid.py` is a module used to retrieve the Hardware ID (HWID) of a system.

## Usage

To use `ghwid.py`, follow these steps:

1. Import the `subprocess` module:

    ```python
    import subprocess
    ```

2. Import the `HWID` class from `ghwid`:

    ```python
    from ghwid import HWID
    ```

3. Call the `grab()` method of the `HWID` class to retrieve the HWID:

    ```python
    hwid = HWID.grab()
    ```

    This will return the HWID as a string.

### Example

Here's an example that demonstrates how to use `ghwid.py`:

```python
import subprocess
from ghwid import HWID

hwid = HWID.grab()
print(hwid)
```

Output:

```
<HWID>
```

---

