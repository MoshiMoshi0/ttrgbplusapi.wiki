
## Consts

```c++
#define RIING_SUCCESS 0xfc 
#define RIING_FAILURE 0xfe 
```

## Structs

```c++
struct led_color { 
    uint8_t r; 
    uint8_t g; 
    uint8_t b; 
};
```
***
```c++
struct firmware_version {
    uint8_t major;
    uint8_t minor;
    uint8_t patch;
};
```
***
```c++
struct fan_data { 
    uint8_t id; 
    uint8_t unknown_0; 
    uint8_t speed; 
    uint16_t rpm; 
    uint8_t unknown_1; 
    uint8_t unknown_2; 
};
```
* **id** -> fan id
* **unknown_0** -> always 0xFF
* **speed** -> range[0, 100]
* **rpm** -> fan rpm
* **unknown_1** -> always 0x00
* **unknown_2** -> always 0x00


## Functions
#### `vector<hid_device*> get_controllers(); `
Returns a vector of detected riing controllers.
***

#### `uint8_t riing_init(hid_device* handle);`
##### _Internal_ | _Unknown effect_

Called for each controller in `get_controllers()`

Returns status byte.
***

#### `firmware_version get_firmware_version(hid_device* handle);`
Returns **firmware_version** struct.
***

#### `fan_data get_fan_data(hid_device* handle, uint8_t fan); `
Returns **fan_data** struct.
***

#### `uint8_t set_fan_speed(hid_device* handle, uint8_t fan, uint8_t speed);`
Sets fan speed. If speed is 0, stops fan from spinning.

* **fan** -> range[1, 5]
* **speed** -> range[0, 100]

Returns status byte.
***

#### `uint8_t switch_pwm(hid_device* handle, uint8_t fan, uint8_t pwm);`
##### Unknown effect.

* **fan** -> range[1, 5]
* **pwm** -> range[0, 10]

Returns status byte.
***

#### `uint8_t set_rgb_off(hid_device* handle, uint8_t fan);`
Sets all leds to off.

* **fan** -> range[1, 5]

Returns status byte.
***

#### `uint8_t set_rgb_mode_flow(hid_device* handle, uint8_t fan, uint8_t flow_speed);`
Sets flow/rainbow mode on fan.

* **fan** -> range[1, 5]
* **flow_speed** -> range[0, 3]

Returns status byte.
***

#### `uint8_t set_rgb_by_led(hid_device* handle, uint8_t fan, vector<led_color> led_colors);`
Sets individual fan led colors.

* **fan** -> range[1, 5]
* **led_colors** -> vector of **led_color** struct where each color corresponds to a led. Maximum of 12 colors.

Returns status byte.
***

#### `uint8_t set_rgb_full(hid_device* handle, uint8_t fan, led_color color);`
Sets fan leds to single color.

* **fan** -> range[1, 5]
* **color** -> desired color

Returns status byte.
***

#### `void write_bytes(hid_device* handle, vector<uint8_t> bytes);`
##### _Internal_

Write **bytes** to the controller.
***

#### `array<uint8_t, 64> read_bytes(hid_device* handle);`
##### _Internal_

Read 64 bytes from the controller.