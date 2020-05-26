

## Introduction

The tinyAVR® 0 series and 1-series are programmed through the Unified Program and Debug Interface (UPDI) that uses the UPDI/reset pin on the target (ATtiny). If the target MCU doesn't have a bootloader, a UPDI programmer would be required to upload the sketches. If the UPDI pin is configured as Reset, a HV Programmer would be needed to provide a 12V pulse that temporarily enables UPDI mode (until the next POR). If the UPDI pin is configured as GPIO, then a power cycle followed by a 12V pulse is required. This will also temporarily enable UPDI mode until the next POR which reloads the original (or re-programmed) fuse settings.

This HV programmer will allow using the additional configuration settings for the UPDI pin without the fear of getting locked out from the MCU. Your application could use this pin for other purposes, but make sure to disconnect any load on the UPDI pin prior to programming. 

![![alt text](https://raw.githubusercontent.com/wiki/Dlloydev/jtag2updi/images/NanoHVprog.jpg "Click to enlarge image")](images/NanoHVprog.jpg)


### **Bill of Materials**

| Item | Qty  | Part Number or Value | Description                         |
| ---- | ---- | -------------------- | ----------------------------------- |
| 1    | 1    | ---                  | Solderless Breadboard               |
| 2    | 1    | A000005              | Arduino Nano (or UNO or Pro Mini)   |
| 3    | 1    | LTC1262CN8           | 5V to 12V Converter, 30mA           |
| 4    | 1    | SFH615A-3            | Optoisolator, 100-200% CTR          |
| 5    | 1    | 1N5817               | Schottky Diode, 20V, 1A             |
| 6    | 1    | 470Ω                 | Resistor                            |
| 7    | 1    | 1KΩ                  | Resistor                            |
| 8    | 2    | 0.22μF               | Capacitor                           |
| 9    | 2    | 4.7μF                | Capacitor                           |
| 10   | 1    | SP3T Switch          | Mode selector (can use jumper wire) |

### Schematic

![![alt text](https://raw.githubusercontent.com/wiki/Dlloydev/jtag2updi/images/Nano_HV_Programmer_Schematic.png "Click to enlarge image")](images/Nano_HV_Programmer_Schematic.png)


### Assembly and Setup

1. Connect the Hardware (everything except the 4.7μF capacitor on the reset pin)

2. Install [megaTinyCore](https://github.com/SpenceKonde/megaTinyCore/blob/master/Installation.md)

3. Install the [HV Programmer Firmware](https://github.com/Dlloydev/jtag2updi) 
   
   ●  Click on the green "Clone or download" button, then select "Download ZIP".
   
   ●  Unzip this file in a folder on your PC, then load the sketch "jtag2.updi.ino" into the Arduino IDE.
   
   ●  From the IDE, select Tools > Board > "Arduino Nano". 
   
   ●  Then select Tools > Port > (serial port used by the Nano).
   
   ●  Then select  Sketch > Upload. 
   
4. Connect the 4.7μF capacitor to the Nano's reset pin. This will disable the auto-reset circuit and protect the firmware from being overwritten.

5. From the IDE, select Tools > Programmer > "jtag2updi (megaTinyCore)". 

You can now use the Nano HV programmer to burn "bootloader" or to "upload using programmer" from the Arduino IDE.  Make sure to choose the appropriate board, chip and other settings for the tinyAVR® target.

### Functional Description


**Programmer Mode Selection:**

| A7 Switch | Prog Mode | PA0 Configurations | HV Pulse | Power Cycle |
| --------- | --------- | ------------------ | -------- | ----------- |
| GND       | OFF       | UPDI               | NO       | NO          |
| 3.3V      | HV        | UPDI, RESET        | YES      | NO          |
| 5V        | PCHV      | UPDI, RESET, GPIO  | YES      | YES         |

**Status Led Operation:**

Red and yellow LEDs are ON when in programming mode.  On startup, the yellow LED will indicate overload status.

**OVL Sense:**

On startup, the OVL sense analog input (A6) will be checked. If the voltage on A0-A5 (target power) has dipped below 90% (4.5V), then the yellow LED will indicate overload status by blinking at 4Hz. The user will then need to correct the problem and press reset to clear.

**UPDI Mode:**

This mode would be used when the UPDI pin is configured as UPDI or for any target device that isn't HV tolerant.  

**HV Mode:**

This mode applies the 12V UPDI enable sequence (HV pulse) at the start of the programming sequence. This temporarily reconfigures the UPDI/Reset pin to UPDI mode which will remain in this state until the next POR. This allows programming to occur when the pin is configured as Reset. A power on reset (POR) needs to occur for any fuse setting changes to take effect.

**PCHV Mode:**

Power Cycle High Voltage mode (PCHV) will initiate a power cycle and HV pulse at the start of the programming sequence. At the end of the sequence, a second power cycle will occur which causes any new fuse setting to take effect. The power cycle OFF duration has been set to 10ms. This mode would be used when the UPDI/Reset pin is configured as Reset or GPIO.

**Hardware Status:**

No known issues. 