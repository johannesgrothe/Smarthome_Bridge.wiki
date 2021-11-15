# Smarthome ESP32 Communication Specification

## Serial Communication Frame Structure

`!r_p[<path: string>]_b[<body: json>]_\r\n`

## Body Structure

```json
{
  "sender": string,
  "receiver": string,
  "session_id": uint,
  "payload": {}
}
```

`sender` is the identifier of the sender of the request.

`receiver` is the identifier of the receiver of the request.

`session_id` is an id used to amtch responses to requests sent prior.