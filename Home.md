## HV UPDI Programmers for tinyAVR® 0-1 series MCUs and Arduino

### What are HV UPDI Programmers?

The tinyAVR® [0 series](https://www.microchip.com/design-centers/8-bit/avr-mcus/device-selection/attiny1607) and [1-series](https://www.microchip.com/design-centers/8-bit/avr-mcus/device-selection/attiny3217) are programmed through the Unified Program and Debug Interface (UPDI) that uses the UPDI/reset pin. This pin is both multi-functional and high voltage tolerant. If configured as Reset or GPIO, a 12V enable sequence is needed to place it in UPDI mode to allow programming.

The HV UPDI programmers here are open source hardware and work with the [megaTinyCore](https://github.com/SpenceKonde/megaTinyCore)  and the [Arduino IDE](https://www.arduino.cc/en/Main/Software). They're low cost, easy to use and don't interfere with the normal workflow in Arduino.

### What makes this special?

A HV programmer will open up possibilities for utilizing the UPDI/Reset/GPIO pin (PA0) in your design for various purposes, while alleviating the fear of getting locked out from the MCU.

## Compare

| HV UPDI Programmer                 | 1.  [Arduino Nano](https://github.com/Dlloydev/jtag2updi/wiki/Arduino-Nano-HV-UPDI-Programmer) | 2.  [DIY ATmega4809](https://github.com/Dlloydev/jtag2updi/wiki/DIY-ATmega4809-HV-UPDI-Programmer) | 3.  [DIY ATtiny](https://github.com/Dlloydev/jtag2updi/wiki/DIY-ATtiny-HV-UPDI-Programmer) | 4.  [DIY Nano](https://github.com/Dlloydev/jtag2updi/wiki/DIY-HV-UPDI-Programmer) |
| ---------------------------------- | :----------------------------------------------------------: | :----------------------------------------------------------: | :----------------------------------------------------------: | :----------------------------------------------------------: |
| **Feature**                        |                  ![](images/NanoHVpcb.jpg)                   |            ![](images/ATmega0_28pinSmall200.gif)             |           ![](images/ATtiny16x4PinoutSmall200.gif)           |               ![](images/NanoHVbreadboard.jpg)               |
| Target Voltage                     |                              5V                              |                              5V                              |                              5V                              |                              5V                              |
| Programmer's MCU                   |                      ATmega328P (16MHz)                      | ATmega4809, ATmega4808, ATmega3209, ATmega3208, ATmega1609, ATmega1608, ATmega809 or ATmega808 (16MHz) | ATtiny1604, 1614, 1606, 1616, 3216, 1607, 1617 or 3217 (16MHz) |                      ATmega328P (16MHz)                      |
| MCU Board Required                 |                      Yes (Arduino Nano)                      |                              No                              |                              No                              |                      Yes (Arduino Nano)                      |
| Operating Modes                    |                        UPDI, HV, PCHV                        |                        UPDI, HV, PCHV                        |                        UPDI, HV, PCHV                        |                        UPDI, HV, PCHV                        |
| Max Target Current for Power Cycle |                       PORTC (60-80 mA)                       |     PORTD (60-80 mA) or external High Side Power Switch      |             High Side Power Switch, User Defined             |                       PORTC (60-80 mA)                       |
| 5V to 12V Converter                |                 Dickson Charge Pump, (10mA)                  |                         User defined                         |                         User defined                         | [LTC1262CN8](https://www.analog.com/media/en/technical-documentation/data-sheets/1262fa.pdf) (30mA) |

