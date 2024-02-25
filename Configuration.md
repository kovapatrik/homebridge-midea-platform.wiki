# Configuration

The format of the configuration file is as follows:

```json
"platforms": [
        {
            "name": "Midea Platform",
            "platform": "midea-platform",
            "refreshInterval": 30,
            "heartbeatInterval": 10,
            "verbose": false,
            "logRecoverableErrors": true,
            "uiDebug": false,
            "devices": [
                {
                    "type": "dehumidifier",
                    "name": "Dehumidifier",
                    "id": "123456789012345",
                    "advanced_options": {
                        "ip": "192.168.100.1",
                        "token": "ABCDEF1234567890",
                        "key": "1234567890ABCDEF",
                        "verbose": false,
                        "logRecoverableErrors": true
                    },
                    "<device_options>": {
                        "device_option": "value"
                    }
                }
            ]
        }
    ]
```

## Platform Properties

- **name** *(required)*: Platform name, set to 'Midea Platform'.
- **platform** *(required)*: Platform identifier, set to 'midea-platform'.
- **refreshInterval** *(optional)*: Frequency in seconds that the plugin will query a device for status. The plugin maintains a cache of device status so that it can respond quickly to state requests from HomeKit without having to send a request to the Midea device.  Many Midea devices will automatically notify the plugin of any status change (e.g. temperature or humidity) but the plugin will also regularly request status from each device at the interval specified. The default is 30 seconds, the maximum is 86400 (24 hours). Setting value to 0 (zero) disables polling and updates will only be noted if devices sends it automatically.
- **heartbeatInterval** *(optional)*: Frequency in seconds that the plugin will send a heartbeat message to a device to keep the network socket open. The default and minimum is 10 seconds, you can increase this up to a maximum of 120 (2 minutes). If you see socket closed error messages in the log reduce this value.
- **verbose** *(optional)*: Enables more verbose debug logging.  This requires that Homebridge is run with debug mode enabled and will add additional network traffic details to the log. Default is false. See *logging* section below.
- **logRecoverableErrors** *(optional)*: Enables logging of recoverable warning or error messages.  Default is true.  See *logging* and *network resiliency* sections below.
- **uiDebug** *(optional)*: Debug data for the custom UI device discovery process will be logged to the Homebridge log and Javascript console.  Default is false.
- **devices** *(required)*: Array of device settings, see below.

### **devices** is an array of objects that allow settings or overrides for each device and contains the following fields:
- **type** *(required)*: Must be set to one of the supported devices.
- **name** *(optional)*: This replaces the name set by the Midea device and is displayed in the Homebridge accessories page. Entries in the log are prefixed with this name to assist in identifying the source of information being logged.
- **id** *(required)*: ID to identify specific device.  This will be filled in by the device discovery process in the Settings window but uou can also find this from the Homebridge log during plugin initialization or in the Homebridge Config UI X by clicking on an accessory settings and copying the *Product Data* field.
- **advanced_options** *(required)*: Object with settings specific for this device:
  - **ip** *(optional)*: IP address of device on your local LAN. Required if the device is not on the same LAN subnet as your Homebridge server.
  - **token** *(optional)*: Device login token. Required for protocol version 3 devices.
  - **key** *(optional)*: Device login key. Specifying a token/key pair will override any values previously cached by the plugin. Required for protocol version 3 devices.
  - **verbose** *(optional)*: Override global setting for this one device.
  - **logRecoverableErrors** *(optional)*: Override global setting for this one device.
- **<device_options>** *(optional)*: Object with name and options that are device type specific.  See *device notes* below.