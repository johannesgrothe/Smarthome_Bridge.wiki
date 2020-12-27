# Smarthome Bridge API Specification

The API of the Bridge can be found at localhost:4999

## General Info

### Timestamps

All timestamps are delivered in the `%Y-%m-%d %H:%M:%S`-format

## Get Info

### Bridge

##### Request

| Type | Path    |
|:----:| -------:|
| GET  | `/info` |

##### Response

```json
{
  "bridge_name": string,
  "software_commit": string,
  "software_branch": string,
  "running_since": string,
  "gadget_count": int,
  "connector_count": int,
  "client_count": int,
}
```

### Gadgets

##### Request

| Type | Path       |
|:----:| ----------:|
| GET  | `/gadgets` |

##### Response

```json
{
  "gadget_count": int,
  "gadgets": [
       {
          "type": uint,
          "name": string,
          "characteristics": [
            {
               "type": uint,
               "min": int,
               "max": int,
               "step": int,
               "value": int
            },
            ...
          ]
       },
       ...
   ]
}
```

### Connectors

##### Request

| Type | Path          |
|:----:| -------------:|
| GET  | `/connectors` |

##### Response

```json
{
  "connector_count": int,
  "connectors": [
       {
          "type": uint
       },
       ...
   ]
}
```

### Clients

##### Request

| Type | Path       |
|:----:| ----------:|
| GET  | `/clients` |

##### Response

```json
{
  "client_count": int,
  "clients": [
       {
          "name": string,
          "is_active": bool,
          "last_connected": ulong,
          "boot_mode": int,
          "sw_uploaded": string,
          "sw_commit": string,
          "sw_branch": string
          "port_mapping": {
            "<int>": uint,
            ...
          }
       },
       ...
   ]
}
```

## Write Settings

### Restart Client

##### Request

| Type | Path                             |
|:----:| --------------------------------:|
| POST | `/clients/<client_name>/restart` |

##### Payload

```json
{}
```

##### Response

HTTP-Statuscode

### Write Client Config

##### Request

| Type | Path                                  |
|:----:| -------------------------------------:|
| POST | `/clients/<client_name>/write_config` |

##### Payload

Config to write

```json
{}
```

##### Response

HTTP-Statuscode