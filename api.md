# Smarthome Bridge API Specification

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

| Type | Path       |
|:----:| ----------:|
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
          "gadgets": [string]
       },
       ...
   ]
}
```