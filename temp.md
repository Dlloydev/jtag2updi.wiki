

<details>

<summary><h3>Servo Library Comparison</h3></summary>

- Both libraries use the same header filename: `Servo.h`
- All common methods in both libraries have identical names.
- With the Servo Library for Arduino, each servo is instantiated, whereas only one instance is used with the ESP32 ESP32S2 AnalogWrite library to control up to 16 servos. Therefore, the `write()` method in the ESP32 ESP32S2 AnalogWrite library has a pin parameter to select the attached servo.

#### Comparison Table

- superscript values represent the number of available overload functions .
- With the ESP32 ESP32S2 AnalogWrite library, both `Servo.h` and `pwmWrite.h` have access to all methods. Choose **one** header only that best suits your application. Note that `Servo.h`uses a Servo class that translates method names to match the Servo Library for Arduino. Each header gives full access to the libraries features.

</details>





### Servo Library Comparison

- Both libraries use the same header filename: `Servo.h`
- All common methods in both libraries have identical names.
- With the Servo Library for Arduino, each servo is instantiated, whereas only one instance is used with the ESP32 ESP32S2 AnalogWrite library to control up to 16 servos. Therefore, the `write()` method in the ESP32 ESP32S2 AnalogWrite library has a pin parameter to select the attached servo.

#### Comparison Table

- superscript values represent the number of available overload functions .
- With the ESP32 ESP32S2 AnalogWrite library, both `Servo.h` and `pwmWrite.h` have access to all methods. Choose **one** header only that best suits your application. Note that `Servo.h`uses a Servo class that translates method names to match the Servo Library for Arduino. Each header gives full access to the libraries features.

| Library: | [Servo Library for Arduino](https://github.com/arduino-libraries/Servo) | [ESP32 ESP32S2 AnalogWrite](https://github.com/Dlloydev/ESP32-ESP32S2-AnalogWrite) | [ESP32 ESP32S2 AnalogWrite](https://github.com/Dlloydev/ESP32-ESP32S2-AnalogWrite) |
| -------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| Header   | Servo.h                                                      | Servo.h                                                      | pwmWrite.h                                                   |
| Includes | ServoTimers.h                                                | pwmWrite.h                                                   | driver/ledc.h                                                |
| Methods  | attach() **^2^**                                             | attach() **^10^**                                            | attachServo() **^10^**                                       |
|          | write()                                                      | write() **^2^**                                              | writeServo() **^2^**                                         |
|          | writeMicroseconds()                                          | writeMicroseconds()                                          | n/a                                                          |
|          | read()                                                       | read()                                                       | read()                                                       |
|          | attached()                                                   | attached()                                                   | attached()                                                   |
|          | detach()                                                     | detach()                                                     | detach()                                                     |
|          | attachedPin()                                                | attachedPin()                                                | attachedPin()                                                |
|          | readMicroseconds()                                           | readMicroseconds()                                           | readMicroseconds()                                           |
|          |                                                              | writePwm() **^4^**                                           | write() **^4^**                                              |
|          |                                                              | detached()                                                   | detached()                                                   |
|          |                                                              | attachInvert()                                               | attachInvert()                                               |
|          |                                                              | firstFreeCh()                                                | firstFreeCh()                                                |
|          |                                                              | pause()                                                      | pause()                                                      |
|          |                                                              | resume()                                                     | resume()                                                     |
|          |                                                              | printDebug()                                                 | printDebug()                                                 |
|          |                                                              | setFrequency()                                               | setFrequency()                                               |
|          |                                                              | setResolution()                                              | setResolution()                                              |
|          |                                                              | tone()                                                       | tone()                                                       |
|          |                                                              | note()                                                       | note()                                                       |















## Using pwm.write()

Using this function is very easy as much is done transparently. Initializing a pin with `pinMode` is not required as attaching the pin to a channel and setting up the timer resource is automatic.  The various parameters available are: 

| Parameter       | Default | Description                                |
| --------------- | ------- | ------------------------------------------ |
| pin             | 255     | no pin attached                            |
| frequency       | 1000    | pwm frequency (Hz)                         |
| resolution      | 8       | bit width                                  |
| duty            | 0       | duty cycle                                 |
| phase           | 0       | phase shift                                |
| returned value: | 0       | returns configured timer frequency (float) |

### Prototypes:

```c++
float write(int8_t pin, int32_t duty, float frequency, uint8_t resolution, uint32_t phase);
float write(int8_t pin, int32_t duty, float frequency, uint8_t resolution);
float write(int8_t pin, int32_t duty, float frequency);
float write(int8_t pin, int32_t duty);
```

### Examples

Beginning of sketch:

```c++
#include <pwmWrite.h>    // include header file
const byte ledPin = 5;   // led connected to pin 5
Pwm pwm = Pwm();         // create an object
```

Syntax: 

```c++
pwm.write()
```

Then in setup() or loop() as desired. Unspecified parameters will be at default:

```c++
pwm.write(ledPin, 127);   // 50% duty, default 1000 Hz, default 8-bit, default 0 phase shift
```

```c++
pwm.write(ledPin, 127, 5000);   // 50% duty, 5000 Hz, default 8-bit, default 0 phase shift
```

```c++
pwm.write(ledPin, 63, 500, 8);   // 25% duty, 500 Hz, 8-bit, default 0 phase shift
```

```c++
pwm.write(ledPin, 255, 500, 10, 255);   // 25% duty, 500 Hz, 10-bit, 25% phase shift
```





