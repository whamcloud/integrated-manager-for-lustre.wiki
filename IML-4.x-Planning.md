# Tech Debt / Architecture

- libzfs2 bindings
- liblustreapi bindings
- zed / libzfs info via device-scanner
- removing the device_mapper code which parses cli output and instead derive info from device_scanner
- abstract info from zed events to maintain the persistent zpool map for use in the agent device plug-in
- gather initial state of zpool map through libzfs bindings

# Features