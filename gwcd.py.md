## File: gwcd.py

This file contains a module that can be imported to retrieve a list of connected devices using the ARP (Address Resolution Protocol) command. The module uses the `subprocess` and `json` libraries to execute the command and parse the output.

### Function: get_connected_devices()

This function retrieves a list of connected devices by executing the `arp -a` command and parsing the output. It returns the devices in JSON format.

#### Parameters

This function does not accept any parameters.

#### Return Value

The function returns a JSON-formatted string containing a list of connected devices. Each device is represented as a dictionary with the following keys:

- `ip`: The IP address of the device.
- `mac`: The MAC address of the device.

#### Example Usage

```python
import gwcd

connected_devices = gwcd.get_connected_devices()
print(connected_devices)
```

This example demonstrates how to use the `get_connected_devices()` function to retrieve a list of connected devices and print the result.

Please note that the module requires the `subprocess` and `json` libraries to be installed and accessible in the Python environment.
