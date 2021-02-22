# Smarthome Bridge API Specification

## General Info

### Timestamps

All timestamps are delivered in the `%Y-%m-%d %H:%M:%S`-format

### Json Schemas

All Json representations in this documentation are generated from the json schemas used for checking the actual incoming and outgoing requests. You can see them here: https://github.com/johannesgrothe/Smarthome_Bridge/tree/master/json_schemas

***

## System

***

### Root

Sends back some example paths to get actual information from

| Type | Path |
|:----:| ----:|
| None | /    |

#### Request

##### URL Parameters

None

##### Dynamic Parameters

None

##### Request Schema

```json
{}
```

#### Response

##### Response Schema

```json
{
    "status": "<string>"
}
```

***

### Read Bridge Information

Reads information about the bridge

| Type | Path  |
|:----:| -----:|
| GET  | /info |

#### Request

##### URL Parameters

None

##### Dynamic Parameters

None

##### Request Schema

```json
{}
```

#### Response

##### Response Schema

```json
{
    "bridge_name": "<string>",
    "client_count": "<uint>",
    "connector_count": "<uint>",
    "gadget_count": "<uint>",
    "git_version": "Optional<string>",
    "pipenv_version": "Optional<string>",
    "platformio_version": "Optional<string>",
    "python_version": "Optional<string>",
    "running_since": "<string>",
    "software_branch": "Optional<string>",
    "software_commit": "Optional<string>"
}
```

***

### Read Serial Ports

Reads all of the serial ports available to the bridge

| Type | Path                     |
|:----:| ------------------------:|
| GET  | /system/get_serial_ports |

#### Request

##### URL Parameters

None

##### Dynamic Parameters

None

##### Request Schema

```json
{}
```

#### Response

##### Response Schema

```json
{
    "serial_port_count": "<uint>",
    "serial_ports": [
        "<string>"
    ]
}
```

***

### Read Bridge Configs

Reads the names of the stored client configs from the bridge

| Type | Path            |
|:----:| ---------------:|
| GET  | /system/configs |

#### Request

##### URL Parameters

None

##### Dynamic Parameters

None

##### Request Schema

```json
{}
```

#### Response

##### Response Schema

```json
{
    "config_names": [
        "<string>"
    ]
}
```

***

### Read Config

Reads the config with the selected name from the bridge

| Type | Path                          |
|:----:| -----------------------------:|
| GET  | /system/configs/<config_name> |

#### Request

##### URL Parameters

| Param       | Description                |
|:-----------:| --------------------------:|
| config_name | Name of the config to read |

##### Dynamic Parameters

None

##### Request Schema

```json
{}
```

#### Response

##### Response Schema

```json
{
    "config_names": [
        "<string>"
    ]
}
```

***

## Gadgets

***

### Read Gadget Information

Reads information for all the gadgets from the bridge

| Type | Path     |
|:----:| --------:|
| GET  | /gadgets |

#### Request

##### URL Parameters

None

##### Dynamic Parameters

None

##### Request Schema

```json
{
    "gadget_count": "<uint>",
    "gadgets": [
        {
            "characteristics": [
                {
                    "max": "<int>",
                    "min": "<int>",
                    "step": "<uint>",
                    "type": "<uint>",
                    "value": "<int>"
                }
            ],
            "name": "<string>",
            "type": "<int>"
        }
    ]
}
```

#### Response

##### Response Schema

```json
{}
```

***

## Clients

***

### Read Client Information

Reads information for all the clients from the bridge

| Type | Path     |
|:----:| --------:|
| GET  | /clients |

#### Request

##### URL Parameters

None

##### Dynamic Parameters

None

##### Request Schema

```json
{}
```

#### Response

##### Response Schema

```json
{
    "client_count": "<uint>",
    "clients": [
        {
            "boot_mode": "<uint>",
            "created": "<string>",
            "is_active": "<boolean>",
            "last_connected": "<string>",
            "name": "<string>",
            "sw_branch": "Optional<string>",
            "sw_uploaded": "Optional<string>",
            "sw_version": "Optional<string>"
        }
    ]
}
```

***

### Restart Client

Restarts the client specified in the url parameter

| Type | Path                           |
|:----:| ------------------------------:|
| POST | /clients/<client_name>/restart |

#### Request

##### URL Parameters

| Param       | Description                                 |
|:-----------:| -------------------------------------------:|
| client_name | Name of the client that should be rebooted. |

##### Dynamic Parameters

None

##### Request Schema

```json
{}
```

#### Response

##### Response Schema

```json
{
    "status": "<string>"
}
```

***

### Flash Software

Flashes the newest software commit of the selected branch to the chip connected to the selected serial port

| Type | Path                   |
|:----:| ----------------------:|
| POST | /system/flash_software |

#### Request

##### URL Parameters

None

##### Dynamic Parameters

| Param       | Description                                        |
|:-----------:| --------------------------------------------------:|
| branch_name | Software-branch shat should be flashed to the chip |
| serial_port | Serial port the chip is connected to               |

##### Request Schema

```json
{}
```

#### Response

##### Response Schema

```json
{
    "status": "<string>"
}
```

***

### Write Config to Network Client

Writes the config contained in the request body to the selected client

| Type | Path                                |
|:----:| -----------------------------------:|
| POST | /clients/<client_name>/write_config |

#### Request

##### URL Parameters

| Param       | Description                               |
|:-----------:| -----------------------------------------:|
| client_name | Name of the client to write the config to |

##### Dynamic Parameters

None

##### Request Schema

```json
{
    "data": {
        "id": "<string>",
        "irrecv_pin": "Optional<uint>",
        "irsend_pin": "Optional<uint>",
        "mqtt_ip": "<string>",
        "mqtt_port": "<uint>",
        "mqtt_pw": "Optional<string>",
        "mqtt_user": "Optional<string>",
        "network_mode": "<uint>",
        "radio_recv_pin": "Optional<uint>",
        "radio_send_pin": "Optional<uint>",
        "wifi_pw": "<string>",
        "wifi_ssid": "<string>"
    },
    "description": "<string>",
    "gadgets": [
        {
            "codes": {},
            "name": "<string>",
            "ports": {},
            "type": "<string>"
        }
    ],
    "name": "<string>"
}
```

#### Response

##### Response Schema

```json
{
    "status": "<string>"
}
```

***

### Write Config to Serial Client

Writes the config contained in the request body to the client connected via serial

| Type | Path                 |
|:----:| --------------------:|
| POST | /system/write_config |

#### Request

##### URL Parameters

None

##### Dynamic Parameters

| Param       | Description                                                              |
|:-----------:| ------------------------------------------------------------------------:|
| serial_port | Can be set to manually select the serial port the client is connected to |

##### Request Schema

```json
{
    "data": {
        "id": "<string>",
        "irrecv_pin": "Optional<uint>",
        "irsend_pin": "Optional<uint>",
        "mqtt_ip": "<string>",
        "mqtt_port": "<uint>",
        "mqtt_pw": "Optional<string>",
        "mqtt_user": "Optional<string>",
        "network_mode": "<uint>",
        "radio_recv_pin": "Optional<uint>",
        "radio_send_pin": "Optional<uint>",
        "wifi_pw": "<string>",
        "wifi_ssid": "<string>"
    },
    "description": "<string>",
    "gadgets": [
        {
            "codes": {},
            "name": "<string>",
            "ports": {},
            "type": "<string>"
        }
    ],
    "name": "<string>"
}
```

#### Response

##### Response Schema

```json
{
    "status": "<string>"
}
```

***

## Connectors

***

### Read Connector Information

Reads information for all the connectors configured on the bridge

| Type | Path        |
|:----:| -----------:|
| GET  | /connectors |

#### Request

##### URL Parameters

None

##### Dynamic Parameters

None

##### Request Schema

```json
{}
```

#### Response

##### Response Schema

```json
{
    "connector_count": "<uint>",
    "connectors": [
        {
            "type": "<uint>"
        }
    ]
}
```