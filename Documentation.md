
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
struct riing::device::device_data { 
    uint8_t id; 
    uint8_t unknown; 
    uint8_t speed; 
    uint16_t rpm; 
};
```
* **id** -> port id
* **unknown** -> always 0xff?
* **speed** -> range[0, 100]
* **rpm** -> rpm


## Functions
#### `vector<hid_device*> riing::get_controllers(); `
Returns a vector of detected riing plus controllers.
***

#### `firmware_version riing::get_firmware_version(hid_device* controller);`
Returns **firmware_version** struct.
***

#### `bool riing::save_profile(hid_device* controller);`
Saves current rgb and speed settings of each device to the controller.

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

#### `device_data riing::device::get_data(hid_device* controller, uint8_t port); `
Returns **device_data** struct.
***

#### `bool riing::device::set_speed(hid_device* controller, uint8_t port, uint8_t speed);`
Sets device speed.

* **port** -> port id on controller
* **speed** -> range[0, 100]

Returns true on success.
***

#### `bool riing::device::set_pwm(hid_device* controller, uint8_t port, uint8_t pwm);`
##### Unknown effect.

* **port** -> port id on controller
* **pwm** -> range[0, 10]

Returns true on success.
***

#### `bool riing::device::set_rgb(hid_device* controller, uint8_t port, uint8_t mode_byte, color led_color = {});`
Sets rgb mode.

* **port** -> port id on controller
* **mode_byte** -> range[0, 25]
* **led_color** -> color of the selected rgb mode.

Returns true on success.
***

#### `bool riing::device::set_rgb(hid_device* controller, uint8_t port, uint8_t mode_byte, vector<color> led_colors);`
Sets rgb mode.

* **port** -> port id on controller
* **mode_byte** -> range[0, 25]
* **led_colors** -> vector of **led_color** struct where each color corresponds to a led. LED count depends on the device.

Returns true on success.
***