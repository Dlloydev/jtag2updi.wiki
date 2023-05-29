

<details>

<summary><h3>Servo Library Comparison</h3></summary>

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
| Methods  | attach() <sup><b> 2</b></sup>                                | attach() **^10^**                                            | attachServo() **^10^**                                       |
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

</details>

