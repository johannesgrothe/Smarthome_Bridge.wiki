# Smarthome API Specification

Documentation for the smarthome systems API endpoints

-----

## Table of Contents

[Write System Config](#write-system-config)

[Write Event Config](#write-event-config)

[Write Gadget Config](#write-gadget-config)

[Write Complete Config to Client](#write-complete-config-to-client)

[Delete Config](#delete-config)

[Client Heartbeat](#client-heartbeat)

[Read Bridge Info](#read-bridge-info)

[Read Clients Info](#read-clients-info)

[Read Gadgets Info](#read-gadgets-info)

[Sync Gadget](#sync-gadget)

[Update Gadget](#update-gadget)

[Sync Client](#sync-client)

-----

### Write System Config

Write a system config to the client

Option            | Value
----------------- | -----------------
Broadcast Allowed | No
Sender            | Bridge, Toolkit
Receiver          | Client
HTTP Method       | No HTTP Allowed

`
config/system/write
`

#### Request

Config received by the Client

Schema: [api_client_write_system_config.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_client_write_system_config.json)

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

Schema: [default_message.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/default_message.json)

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

`
config/event/write
`

#### Request

Config received by the Client

Schema: [api_client_write_event_config.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_client_write_event_config.json)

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

Schema: [default_message.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/default_message.json)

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

`
config/gadget/write
`

#### Request

Config received by the Client

Schema: [api_client_write_gadget_config.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_client_write_gadget_config.json)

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

Schema: [default_message.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/default_message.json)

```json
{
  "ack": "<boolean>",
  "status": "<string>"
}
```

-----

### Write Complete Config to Client

Write a complete config to a client connected to the bridge

Option                   | Value
------------------------ | ------------------------
Broadcast Allowed        | No
Sender                   | Web Application, Toolkit
Receiver                 | Bridge
HTTP Method              | POST

`
config/write
`

#### Request

Config to write to the client

Schema: [api_client_write_config.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_client_write_config.json)

```json
{
  "config": {
    "description": "<string>",
    "events": {
      "events": [
        {
          "codes": [
            "<uint>"
          ],
          "event_id": "<string>"
        }
      ]
    },
    "gadgets": {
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
    },
    "name": "<string>",
    "system": {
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
}
```

#### Response

Response acknowledging the successful writing of the Config

Schema: [default_message.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/default_message.json)

```json
{
  "ack": "<boolean>",
  "status": "<string>"
}
```

-----

### Delete Config

Deletes all configuration files from a client

Option                   | Value
------------------------ | ------------------------
Broadcast Allowed        | No
Sender                   | Web Application, Toolkit
Receiver                 | Bridge, Client
HTTP Method              | POST

`
config/delete
`

#### Request

Client ID is only needed when sent to bridge to identify client to delete config from

Schema: [api_client_delete_config.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_client_delete_config.json)

```json
{
  "client_id": "Optional<string>"
}
```

#### Response

Response acknowledging the successful deleting of the config

Schema: [default_message.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/default_message.json)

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

`
heartbeat
`

#### Request

Config received by the Client

Schema: [bridge_heartbeat_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/bridge_heartbeat_request.json)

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

`
info/bridge
`

#### Request

No request payload needed

Schema: [api_empty_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_empty_request.json)

```json
{}
```

#### Response

Every bit of relevant meta information about the bridge

Schema: [api_get_info_response.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_get_info_response.json)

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

`
info/clients
`

#### Request

No request payload needed

Schema: [api_empty_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_empty_request.json)

```json
{}
```

#### Response

Json containing information about all clients currently known to the bridge

Schema: [api_get_all_clients_response.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_get_all_clients_response.json)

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

`
info/gadgets
`

#### Request

No request payload needed

Schema: [api_empty_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_empty_request.json)

```json
{}
```

#### Response

Json containing information about all gadgets currently known to the bridge

Schema: [api_get_all_gadgets_response.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_get_all_gadgets_response.json)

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

### Sync Gadget

 TODO NOT NEEDED ANYMORE
 Syncs a gadget with the bridge

Option            | Value
----------------- | -----------------
Broadcast Allowed | Yes
Sender            | Client
Receiver          | Bridge
HTTP Method       | No HTTP Allowed

`
sync/gadget
`

#### Request

Sync information for the bridge

Schema: [api_gadget_sync_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_gadget_sync_request.json)

```json
{
  "gadget": {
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
}
```

#### Response

No response is expected

-----

### Update Gadget

Updates the mutable characteristics of a gadget

Option                  | Value
----------------------- | -----------------------
Broadcast Allowed       | Yes
Sender                  | Client, Web Application
Receiver                | Bridge
HTTP Method             | POST

`
update/gadget
`

#### Request

Information to update the gadget with

Schema: [api_gadget_update_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_gadget_update_request.json)

```json
{
  "characteristics": [
    {
      "step_value": "<int>",
      "type": "<uint>"
    }
  ],
  "id": "<string>",
  "name": "<string>"
}
```

#### Response

No response is expected

-----

### Sync Client

Syncs a client with the bridge

Option            | Value
----------------- | -----------------
Broadcast Allowed | Yes
Sender            | Client
Receiver          | Bridge
HTTP Method       | No HTTP Allowed

`
sync/client
`

#### Request

Sync information for the client

Schema: [api_client_sync_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_client_sync_request.json)

```json
{
  "client": {
    "boot_mode": "<int>",
    "port_mapping": {
      "<[0-9]+>": "<uint>"
    },
    "runtime_id": "<uint>",
    "sw_branch": "Optional<string>",
    "sw_commit": "Optional<string>",
    "sw_uploaded": "Optional<string>"
  },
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

#### Response

No response is expected

-----

