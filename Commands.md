### Initialize:
Bytes -> [0xfe, 0x33]

Returns -> 
* [0xfc] (Success)
* [0xfe] (Failure)
 
***

### Get Firmware Version:
Bytes -> [0x33, 0x50]

Returns -> 
* [major, minor, patch]
* [0xfe] (Failure)

***

### Save Profile:
Bytes -> [0x32, 0x53]

Returns -> 
* [0xfc] (Success)
* [0xfe] (Failure)
 
***

### Set Speed:
Bytes -> [0x32, 0x51, port, 0x01, speed]

* port -> port id on controller
* speed -> range[0, 100]

Returns -> 
* [0xfc] (Success)
* [0xfe] (Failure)

***

### Get Data:
Bytes -> [0x33, 0x51, port]
* port -> port id on controller

Returns -> 
* [id, unknown, speed, rpm_l, rpm_h]
* [0xfe] (Failure)

***

### Set Pwm:
Bytes -> [0x32, 0x51, port, 0x02, pwm_h, pwm_l]
* port -> port id on controller
* pwm -> range[400, 1500]

Returns -> 
* [0xfc] (Success)
* [0xfe] (Failure)

***

### Set Rgb:
Bytes -> [0x32, 0x52, port, mode, \<color\>]
* port -> port id on controller
* mode ->
     ```
     speed:
     EXTREME  = 0x00
     FAST     = 0x01
     NORMAL   = 0x02 
     SLOW     = 0x03

     FLOW     = 0x00 + speed
     SPECTRUM = 0x04 + speed
     RIPPLE   = 0x08 + speed
     BLINK    = 0x0c + speed
     PULSE    = 0x10 + speed
     WAVE     = 0x14 + speed

     BY_LED   = 0x18
     FULL     = 0x19
* color ->
     ```
     RIPPLE   = [g, r, b]
     FULL     = [g, r, b]

     BLINK    = [g, r, b] x A
     PULSE    = [g, r, b] x A
     WAVE     = [g, r, b] x A
     BY_LED   = [g, r, b] x A
     
     where A is number of LEDs on the device
Returns -> 
* [0xfc] (Success)
* [0xfe] (Failure)