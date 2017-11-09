# Tech Debt / Architecture

- libzfs2 bindings
- liblustreapi bindings
- zed / libzfs info via device-scanner
- removing the device_mapper code which parses cli output and instead derive info from device_scanner
- abstract info from zed events to maintain the persistent zpool map for use in the agent device plug-in
- gather initial state of zpool map through libzfs bindings
- to avoid having to issue zfs userspace commands and instead use libzfs bindings and zpool maps

# Features

- avoid having to import and export zpools during device scans using device_scanner zpool maps and inter-agent communication
- Use a TSDB for collecting + displaying stats.