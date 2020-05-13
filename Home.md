## HV UPDI Programmers for tinyAVR® 0-1 series MCUs and Arduino

The [Source Code](https://github.com/Dlloydev/jtag2updi) was cloned from https://github.com/ElTangas/jtag2updi, then updated to add some new features for HV programming using the Arduino IDE. Some initial development experiences have been noted [here](https://forum.arduino.cc/index.php?topic=669577.0).

#### What are HV UPDI Programmers?

The tinyAVR® 0 series and 1-series are programmed through the Unified Program and Debug Interface (UPDI) that uses the UPDI/reset pin. Since pin is multi-functional and high voltage tolerant, if configured as Reset would require a 12V enable sequence on the pin to place it in UPDI mode and allow programming. If configured as an output, a strict enable sequence just after a power on reset (POR) is required to protect the pin.

![](images/updi_enable_sequence.png)

The HV UPDI programmers (here) are open source hardware designed to work with tinyAVR® [0-series](https://www.microchip.com/design-centers/8-bit/avr-mcus/device-selection/attiny1607) and [1-series](https://www.microchip.com/design-centers/8-bit/avr-mcus/device-selection/attiny3217) MCUs,  [megaTinyCore](https://github.com/SpenceKonde/megaTinyCore) and the [Arduino IDE](https://www.arduino.cc/en/Main/Software). Low cost and easy to use without interfering with the normal workflow in the Arduino IDE. The Arduino Serial Monitor is used as normal for debugging sketches and more.

#### What makes this special?

At the time of writing, there doesn't exist dedicated HV UPDI programming hardware designed for these tinyAVRs while using the Arduino IDE.  This type of programmer will open up possibilities for utilizing the UPDI/Reset/GPIO pin in your design for various purposes, while alleviating the fear of getting locked out from the MCU.

### Options:

#### 1.  [Building your own HV UPDI programmer](https://github.com/Dlloydev/jtag2updi/wiki/Arduino-Nano-HV-UPDI-Programmer)

![](images/Protocol.png)

#### 2.  tinyProgHV

Small HV UPDI programmer in a USB enclosure, using an ATtiny1604 for the programmer MCU

*... in development*

#### 3.  tinyProgHV-LC

Smaller HV UPDI programmer PCB, using an ATtiny1604 for the programmer MCU, CH330N for serial, even lower cost

*... still in my mind*