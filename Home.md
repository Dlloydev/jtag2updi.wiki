## HV UPDI Programmers for tinyAVR® 0-1 series MCUs and Arduino

### What are HV UPDI Programmers?

The tinyAVR® 0 series and 1-series are programmed through the Unified Program and Debug Interface (UPDI) that uses the UPDI/reset pin. Since pin is multi-functional and high voltage tolerant, if configured as Reset would require a 12V enable sequence on the pin to place it in UPDI mode and allow programming. If configured as an output, a strict enable sequence is required within 8.8ms after a power on reset (POR). Within this time, the pin will not yet be configured by the fuse setting and will accept the HV pulse.

![](images/updi_enable_sequence.png)

The HV UPDI programmers (here) are open source hardware designed to work with tinyAVR® [0-series](https://www.microchip.com/design-centers/8-bit/avr-mcus/device-selection/attiny1607) and [1-series](https://www.microchip.com/design-centers/8-bit/avr-mcus/device-selection/attiny3217) MCUs,  [megaTinyCore](https://github.com/SpenceKonde/megaTinyCore) and the [Arduino IDE](https://www.arduino.cc/en/Main/Software). Low cost and easy to use without interfering with the normal workflow in the Arduino IDE. The Arduino Serial Monitor is used as normal for debugging sketches and more.

### What makes this special?

At the time of writing, there doesn't exist dedicated HV UPDI programming hardware designed for these tinyAVRs while using the Arduino IDE.  This type of programmer will open up possibilities for utilizing the UPDI/Reset/GPIO pin in your design for various purposes, while alleviating the fear of getting locked out from the MCU.

## Options:

### 1.  [Building your own Arduino HV UPDI programmer](https://github.com/Dlloydev/jtag2updi/wiki/Arduino-Nano-HV-UPDI-Programmer)

### 2.  tinyProgHV

Small HV UPDI programmer in a USB enclosure, programmer MCU is tinyAVR 0-series  

*In development ...*

### 3.  tinyProgHV-LC

Smaller HV UPDI programmer PCB, programmer MCU is  tinyAVR 0-series, serial CH340N, lower cost

*Future development ...*