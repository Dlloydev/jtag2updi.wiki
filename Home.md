## HV UPDI Programmers for tinyAVR® 0-1 series MCUs and Arduino

### What are HV UPDI Programmers?

The tinyAVR® [0 series](https://www.microchip.com/design-centers/8-bit/avr-mcus/device-selection/attiny1607) and [1-series](https://www.microchip.com/design-centers/8-bit/avr-mcus/device-selection/attiny3217) are programmed through the Unified Program and Debug Interface (UPDI) that uses the UPDI/reset pin. This pin is both multi-functional and high voltage tolerant. If configured as Reset or GPIO, a 12V enable sequence is needed to place it in UPDI mode to allow programming.

The HV UPDI programmers here are open source hardware and work with the [megaTinyCore](https://github.com/SpenceKonde/megaTinyCore)  , [DxCore](https://github.com/SpenceKonde/DxCore) or [megaCoreX](https://github.com/MCUdude/MegaCoreX) and the [Arduino IDE](https://www.arduino.cc/en/Main/Software). They're low cost, easy to use and don't interfere with the normal workflow in Arduino.

### What makes this special?

A HV programmer will open up possibilities for utilizing the UPDI/Reset/GPIO pin (PA0) in your design for various purposes, while alleviating the fear of getting locked out from the MCU.
