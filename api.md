# Smarthome API Specification

Documentation for the smarthome systems API endpoints

-----

## Table of Contents

[Write System Config](#write_system_config)

[Write Event Config](#write_event_config)

[Write Gadget Config](#write_gadget_config)

[Client Heartbeat](#client_heartbeat)

[Read Bridge Info](#read_bridge_info)

[Read Clients Info](#read_clients_info)

[Read Gadgets Info](#read_gadgets_info)

-----

### Write System Config

Write a system config to the client

Option            | Value
----------------- | -----------------
Broadcast Allowed | No
Sender            | Bridge, Toolkit
Receiver          | Client
HTTP Method       | No HTTP Allowed

#### Request

Config received by the Client

`
config/system/write
`

```json
{
  "config": {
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
  }
}
```

#### Response

Response acknowledging the successful writing of the Config

```json
{
  "ack": "<boolean>",
  "status": "<string>"
}
```

-----

### Write Event Config

Write an event config to the client

Option            | Value
----------------- | -----------------
Broadcast Allowed | No
Sender            | Bridge, Toolkit
Receiver          | Client
HTTP Method       | No HTTP Allowed

#### Request

Config received by the Client

`
config/event/write
`

```json
{
  "config": {
    "events": [
      {
        "codes": [
          "<uint>"
        ],
        "event_id": "<string>"
      }
    ]
  }
}
```

#### Response

Response acknowledging the successful writing of the Config

```json
{
  "ack": "<boolean>",
  "status": "<string>"
}
```

-----

### Write Gadget Config

Write a gadget config to the client

Option            | Value
----------------- | -----------------
Broadcast Allowed | No
Sender            | Bridge, Toolkit
Receiver          | Client
HTTP Method       | No HTTP Allowed

#### Request

Config received by the Client

`
config/gadget/write
`

```json
{
  "config": {
    "gadgets": [
      {
        "events": {
          "<[a-z0-9_]+>": [
            "<uint>"
          ]
        },
        "name": "<string>",
        "ports": {
          "<^port[0-9]+$>": "<uint>"
        },
        "type": "<uint>"
      }
    ]
  }
}
```

#### Response

Response acknowledging the successful writing of the Config

```json
{
  "ack": "<boolean>",
  "status": "<string>"
}
```

-----

### Client Heartbeat

Heartbeat sent periodically by the client

Option            | Value
----------------- | -----------------
Broadcast Allowed | Yes
Sender            | Client
Receiver          | Anybody
HTTP Method       | No HTTP Allowed

#### Request

Config received by the Client

`
heartbeat
`

```json
{
  "runtime_id": "<uint>"
}
```

#### Response

No response is expected

-----

### Read Bridge Info

Reads information about the bridge from the bridge

Option                   | Value
------------------------ | ------------------------
Broadcast Allowed        | Yes
Sender                   | Web Application, Toolkit
Receiver                 | Bridge
HTTP Method              | GET

#### Request

No request payload needed

`
info/bridge
`

```json
{}
```

#### Response

Every bit of relevant meta information about the bridge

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

-----

### Read Clients Info

Reads information about the registered clients from the bridge

Option                   | Value
------------------------ | ------------------------
Broadcast Allowed        | Yes
Sender                   | Web Application, Toolkit
Receiver                 | Bridge
HTTP Method              | GET

#### Request

No request payload needed

`
info/clients
`

```json
{}
```

#### Response

Json containing information about all clients currently known to the bridge

```json
{
  "clients": [
    {
      "boot_mode": "<int>",
      "port_mapping": {
        "<[0-9]+>": "<uint>"
      },
      "runtime_id": "<uint>",
      "sw_branch": "Optional<string>",
      "sw_commit": "Optional<string>",
      "sw_uploaded": "Optional<string>"
    }
  ]
}
```

-----

### Read Gadgets Info

Reads information about the registered gadgets from the bridge

Option                   | Value
------------------------ | ------------------------
Broadcast Allowed        | Yes
Sender                   | Web Application, Toolkit
Receiver                 | Bridge
HTTP Method              | GET

#### Request

No request payload needed

`
info/gadgets
`

```json
{}
```

#### Response

Json containing information about all gadgets currently known to the bridge

```json
{
  "gadgets": [
    {
      "characteristics": [
        {
          "max": "<int>",
          "min": "<int>",
          "percentage_value": "<uint>",
          "step_value": "<uint>",
          "steps": "<uint>",
          "true_value": "<int>",
          "type": "<uint>"
        }
      ],
      "client": "<string>",
      "name": "<string>",
      "type": "<uint>"
    }
  ]
}
```

-----

