Unofficial plugin for Midea. This is implemented by building on the Homebridge platform plugin template and the work done by @georgezhao2010 in the midea_ac_lan project for Home Assistant.

# Supported devices
Currently supports the following devices:

| Device | ID | Docs |
|--------|----|------|
| Air Conditioner | AC | [link](../blob/main/docs/ac.md) |
| Dehumidifier | A1 | [link](../blob/main/docs/a1.md) |
| Electric Water Heater | E2 | [link](../blob/main/docs/e2.md) |
| Gas Water Heater | E3 | [link](../blob/main/docs/e3.md) |

# Plugin Initialization

When the plugin initializes it attempts to find all devices attached to the Local Area Network (LAN) by sending a message to the broadcast address of the subnet for each network interface attached to the Homebridge server.  Midea devices attached to the network will respond and are checked against devices configured in the plugin platform config.json file. Network discovery is repeated multiple times (currently 4 times at interval of 2 seconds between each).

At the end of the discovery process, if there are devices configured in the *devices* array with deviceID that was not discovered, then a warning is noted in the log and the plugin will retry every 60 seconds until the missing device comes online.

# Unsupported devices

If you have a device not supported by the plugin then useful information will be logged as warnings. If you are interested in developing support for a device please contact the authors by opening an [issue](https://github.com/kovapatrik/homebridge-midea-platform/issues).

# Technical Notes

## Network Resiliency

Various strategies are employed in an attempt to handle an unstable network. If a failure occurs at any point while accessing the network or Midea devices then the plugin will attempt to reconnect.  During testing we have observed that if a Midea device is isolated from the public internet, and therefore unable to connect to Midea cloud servers, it will close the internal LAN connection to this plugin after a few minutes.  The plugin is able to recover and reopen this connection.  See *logging* setion below.

## Logging

Device status changes, for example temperature or humidity changes are logged into the Homebridge log as are any warnings or errors.  This includes errors that the plugin can recover from.  If your log is filling up with recoverable errors you can suppress these by setting *logRecoverableErrors* to false.  You can turn on debug log by running Homebridge with debug enabled, in the Homebridge UI you can set this in Homebridge Settings.

By default the plugin does not debug-log all network traffic.  If you are developing support for a new device it may be helpful to turn this on by setting *verbose* to true.

The custom UI settings window performs device discovery on your network.  To enable debug log for this process you must enable *uiDebug* in the settings.  Server side debug will log to the Homebridge log, client side debug will log to the browser javascript console.