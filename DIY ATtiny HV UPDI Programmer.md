## Introduction

The updated jtag2updi firmware supports using an ATtiny1604 or ATtiny1614 as a HV UPDI Programmer.  Just use an SOIC-14 breakout board or any ATtiny1604/1614 development board for the host MCU. Use any 5V USB serial adapter complete with RTS or DTR signal for the PC to programmer interface.

This programmer has all the features of the Nano HV UPDI Programmer but doesn't require an Arduino board add-on as the MCU, serial adapter and auto reset circuit make it operate like an Arduino. The power-cycle feature requires an external power switch.

## Pinouts

|                    Click image to enlarge                    |
| :----------------------------------------------------------: |
| [![Click to enlarge](images/ATtiny16x4PinoutSmall.gif)](https://raw.githubusercontent.com/wiki/Dlloydev/jtag2updi/images/ATtiny16x4Pinout.gif)     [![Click to enlarge](images/ATtinyx6Small.gif)	](https://raw.githubusercontent.com/wiki/Dlloydev/jtag2updi/images/ATtinyx6.gif) |
| [![Click to enlarge](images/ATtinyx7Small.gif)](https://raw.githubusercontent.com/wiki/Dlloydev/jtag2updi/images/ATtinyx7.gif) |

## Bill of Materials (example) 

| Item | Qty  | Part Number                                                  | Description                                                  |
| ---- | ---- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| 1    | 1    | [ATtiny1614/1604 dev board](https://www.tindie.com/products/drazzy/attiny16141604-dev-board-arduino-compatible/) | Arduino compatible development/breakout board with optiboot and auto-reset circuit. |
| 2    | 1    | Serial Adapter                                               | Serial adapter (5V) with DTR or RTS                          |
| 3    | 1    | [Arduino Nano HV UPDI Programmer PCB for tinyAVR 0/1](https://www.tindie.com/products/dlloyd/arduino-nano-hv-updi-programmer-for-tinyavr-01/) | Circuit board providing 12V charge pump circuit, HV LED, firmware update jumper (WP), mode select jumper (3 modes) and 3-pin target interface. |
| 4    | 1    | [MIC2005A-1YM5](https://ww1.microchip.com/downloads/en/DeviceDoc/mic20xx.pdf) | High-side power switch, active high enable (requires SOT23-5 adapter) |

## Schematic

None provided as you may want to create your own custom board or prototype. Refer to the schematics and datasheets provided with your chosen components. 


## Assembly and Setup

1. Install [megaTinyCore](https://github.com/SpenceKonde/megaTinyCore/blob/master/Installation.md)

2. In "Tools", select the board with optiboot, chip, port, programmer and configure the UPDI pin as Reset. 

3. Use a HV UPDI Programmer connected directly to PA0, VCC and GND, then burn bootloader.

4. Connect serial port RX and TX signals to the MCU

5. Connect the RTS or DTR signal to an auto-reset circuit.  The output of the auto-reset circuit (which provides a one-shot pulse) connects to PA0. While connected, the firmware can be installed/updated using "Upload". Disconnect this from PA0 to use as a programmer. Use  "Upload Using Programmer"  to write sketch to the target.  Note that on the ATtiny1614/1604 dev board, one end of a jumper wire can be easily soldered to the auto-reset R/C/Diode junction and then the other end connected or disconnected from PA0 as required. 

6. Install the [HV Programmer Firmware](https://github.com/Dlloydev/jtag2updi) 

   ●  Click on the green "Clone or download" button, then select "Download ZIP".

   ●  Unzip this file in a folder on your PC, then load the sketch "jtag2.updi.ino" into the Arduino IDE.

   ●  Connect the auto-reset output to Reset (PA0).

   ●  Select  Sketch > Upload. 

   ●  Disconnect auto-reset from PA0. 

You can now use the ATtiny HV programmer to "Burn Bootloader" or to "Upload Using Programmer" from the Arduino IDE.  Make sure to choose the appropriate board, chip and port setting for the target.

## Programmer Mode

| Prog Mode | PA1 Volts        | PA0 Configurations | HV Pulse | Power Cycle |
| --------- | ---------------- | ------------------ | -------- | ----------- |
| UPDI      | GND (0-1.9V)     | UPDI               | NO       | NO          |
| HV        | Divider (2-3.9V) | UPDI, RESET        | YES      | NO          |
| PCHV      | VCC (4-5V)       | UPDI, RESET, GPIO  | YES      | YES         |
