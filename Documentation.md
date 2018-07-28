
## Consts

```c++
#define RIING_SUCCESS 0xfc 
#define RIING_FAILURE 0xfe 
```
***
```c++
enum riing::rgb::mode {
    FLOW = 0,
    SPECTRUM = 4,
    RIPPLE = 8,
    BLINK = 12,
    PULSE = 16,
    WAVE = 20,
    BY_LED = 24,
    FULL = 25
};
```
***
```c++
enum riing::rgb::speed {
    SLOW = 3,
    NORMAL = 2,
    FAST = 1,
    EXTREME = 0
};
```

## Structs

```c++
struct riing::rgb::color { 
    uint8_t r; 
    uint8_t g; 
    uint8_t b; 
};
```
***
```c++
struct riing::firmware_version {
    uint8_t major;
    uint8_t minor;
    uint8_t patch;
};
```
***
```c++
struct riing::fan::fan_data { 
    uint8_t id; 
    uint8_t unknown; 
    uint8_t speed; 
    uint16_t rpm; 
};
```
* **id** -> fan id
* **unknown** -> always 0xFF
* **speed** -> range[0, 100]
* **rpm** -> fan rpm


## Functions
#### `vector<hid_device*> riing::get_controllers(); `
Returns a vector of detected riing plus controllers.
***

#### `firmware_version riing::get_firmware_version(hid_device* controller);`
Returns **firmware_version** struct.
***

#### `bool riing::save_profile(hid_device* controller);`
Saves current rgb and speed settings of each fan to the controller.

Used when the computer is booting.

Returns true on success.
***

#### `bool riing::internal::riing_init(hid_device* controller);`
##### _Internal_

Initializes the controller.
Called for each controller in `get_controllers()`

Returns true on success.
***

#### `void riing::internal::write_bytes(hid_device* controller, vector<uint8_t> bytes);`
##### _Internal_

Write **bytes** to the controller.
***

#### `array<uint8_t, 64> riing::internal::read_bytes(hid_device* controller);`
##### _Internal_

Read 64 bytes from the controller.
***

#### `fan_data riing::fan::get_fan_data(hid_device* controller, uint8_t fan); `
Returns **fan_data** struct.
***

#### `bool riing::fan::set_fan_speed(hid_device* controller, uint8_t fan, uint8_t speed);`
Sets fan speed. If speed is 0, stops fan from spinning.

* **fan** -> range[1, 5]
* **speed** -> range[0, 100]

Returns true on success.
***

#### `bool riing::fan::set_fan_pwm(hid_device* controller, uint8_t fan, uint8_t pwm);`
##### Unknown effect.

* **fan** -> range[1, 5]
* **pwm** -> range[0, 10]

Returns true on success.
***

#### `bool riing::rgb::set_rgb_mode(hid_device* controller, uint8_t fan, uint8_t mode_byte, vector<color> led_colors = {});`
Sets rgb mode.

* **fan** -> range[1, 5]
* **mode_byte** -> range[0, 25]
* **led_colors** -> vector of **led_color** struct where each color corresponds to a led. Maximum of 12 colors.

Returns true on success.
***

#### `bool riing::rgb::set_rgb_mode_flow(hid_device* controller, uint8_t fan, speed speed);`
Sets rgb mode to *FLOW*.

* **fan** -> range[1, 5]
* **speed** -> *riing::rgb::speed* enum

Returns true on success.
***

#### `bool riing::rgb::set_rgb_mode_spectrum(hid_device* controller, uint8_t fan, speed speed);`
Sets rgb mode to *SPECTRUM*.

* **fan** -> range[1, 5]
* **speed** -> *riing::rgb::speed* enum

Returns true on success.
***

#### `bool riing::rgb::set_rgb_mode_ripple(hid_device* controller, uint8_t fan, speed speed, color led_color);`
Sets rgb mode to *RIPPLE*.

* **fan** -> range[1, 5]
* **speed** -> *riing::rgb::speed* enum
* **led_color** -> Color of ripple effect.

Returns true on success.
***

#### `bool riing::rgb::set_rgb_mode_blink(hid_device* controller, uint8_t fan, speed speed, vector<color> led_colors);`
Sets rgb mode to *BLINK*.

* **fan** -> range[1, 5]
* **speed** -> *riing::rgb::speed* enum
* **led_colors** -> vector of **led_color** struct where each color corresponds to a led. Maximum of 12 colors.

Returns true on success.
***

#### `bool riing::rgb::set_rgb_mode_pulse(hid_device* controller, uint8_t fan, speed speed, vector<color> led_colors);`
Sets rgb mode to *PULSE*.

* **fan** -> range[1, 5]
* **speed** -> *riing::rgb::speed* enum
* **led_colors** -> vector of **led_color** struct where each color corresponds to a led. Maximum of 12 colors.

Returns true on success.
***

#### `bool riing::rgb::set_rgb_mode_wave(hid_device* controller, uint8_t fan, speed speed, vector<color> led_colors);`
Sets rgb mode to *WAVE*.

* **fan** -> range[1, 5]
* **speed** -> *riing::rgb::speed* enum
* **led_colors** -> vector of **led_color** struct where each color corresponds to a led. Maximum of 12 colors.

Returns true on success.
***

#### `bool riing::rgb::set_rgb_by_led(hid_device* controller, uint8_t fan, vector<color> led_colors);`
Sets individual fan led colors.

* **fan** -> range[1, 5]
* **speed** -> *riing::rgb::speed* enum
* **led_colors** -> vector of **led_color** struct where each color corresponds to a led. Maximum of 12 colors.

Returns true on success.
***

#### `bool riing::rgb::set_rgb_full(hid_device* controller, uint8_t fan, color led_color);`
Sets fan leds to single color.

* **fan** -> range[1, 5]
* **speed** -> *riing::rgb::speed* enum
* **color** -> desired color

Returns true on success.
***

#### `bool riing::rgb::set_rgb_off(hid_device* controller, uint8_t fan);`
Sets all leds to off.

* **fan** -> range[1, 5]

Returns true on success.
***