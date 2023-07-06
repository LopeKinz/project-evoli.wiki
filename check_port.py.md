# `check_port.py`

## Description

This module provides a `PortChecker` class that can be used to check if a port is open on a specified IP address. It uses the `socket` module to establish a TCP connection to the IP address and port.

## Usage

```python
from bypass import PortChecker

# Check if port 80 is open on IP address 127.0.0.1
ip_address = "127.0.0.1"
port_number = 80
result = PortChecker.is_open(ip_address, port_number)
print(result)
```

## Class: `PortChecker`

### Method: `is_open(ip:str, port:str) -> bool`

Checks if a port is open on an IP address.

#### Arguments

- `ip` (str): The IP address to check.
- `port` (int): The port number to check.

#### Returns

- `bool`: `True` if the port is open, `False` otherwise.

## Example

```python
from bypass import PortChecker

ip_address = "127.0.0.1"
port_number = 80
result = PortChecker.is_open(ip_address, port_number)
print(result)
```

This will output `True` if the port 80 is open on the IP address 127.0.0.1, otherwise it will output `False`.