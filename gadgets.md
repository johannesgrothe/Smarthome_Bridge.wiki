# Gadgets

## Supported Gadgets
- doorbell
- fan
- gadget
- lamp
- sensor_temperature
- wallswitch

more inbound...

### sensor_temperature:
characteristics: 
- hummidity:    int
- temperature:  int

!UWAGA! DHT22 data pin should not be on D4!

## Gadget Identifiers

| Identifier | Content                 |
|:---------- |:-----------------------:|
| 0          | No Gadget / Err_Type    |
| 1          | sh_lamp_neopixel_basic  |
| 2          | sh_lamp_basic           |
| 3          | sh_fan_westinghouse_ir  |
| 4          | sh_lamp_westinghouse_ir |
| 5          |                         |

## Gadget Types

| Identifier | Content              |
|:---------- |:--------------------:|
| 0          | No Gadget / Err_Type |
| 1          | Lightbulb            |
| 2          | Fan                  |
| 3          | Doorbell             |
| 4          |                      |
| 5          |                      |
