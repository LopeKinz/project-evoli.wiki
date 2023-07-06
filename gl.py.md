# gl.py

This module provides a function to retrieve the latitude and longitude of the current device's IP address using the `geocoder` library.

## Usage

To use this module, you need to import it and call the `get_location()` function.

### Importing the module

```python
import geocoder
import gl
```

### Retrieving the location

```python
location = gl.get_location()
latitude, longitude = location
print(f"Latitude: {latitude}")
print(f"Longitude: {longitude}")
```

The `get_location()` function uses the `geocoder.ip()` method to get the IP-based geolocation of the current device. It returns a tuple containing the latitude and longitude values.

Note that you need to have the `geocoder` library installed to use this module. You can install it using the following command:

```shell
pip install geocoder
```

## Example

Here's an example of how you can use the `gl` module to retrieve the current location:

```python
import gl

location = gl.get_location()
latitude, longitude = location

print(f"Latitude: {latitude}")
print(f"Longitude: {longitude}")
```

Output:

```
Latitude: 37.7749
Longitude: -122.4194
```

In this example, the latitude is `37.7749` and the longitude is `-122.4194`. The actual values may vary depending on the device's IP address and geolocation data.

Please make sure you have an active internet connection for accurate results.