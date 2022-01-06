Note that the documentation for the Xplained evaluation boards has no information regarding high voltage tolerance of the programming pin. As shipped, all programming pins (UPDI or DBG) are NOT 12V tolerant.

This  example shows additional clarification on disconnecting mEDBGon the  [ATtiny416 Xplained Nano](http://ww1.microchip.com/downloads/en/DeviceDoc/50002683A.pdf) evaluation board. ([Schematic](http://ww1.microchip.com/downloads/en/DeviceDoc/ATtiny416_Xplained_Nano_Schematics.pdf))



![mEDBG2](images/mEDBG2.gif)



![mEDBG1](images/mEDBG1.gif)



![mEDBG3](images/mEDBG3.gif)

### Note:

- [x] If using **HV Mode** on your HV UPDI Programmer, at minimum, you'll only need to remove the R200 jumper.

- [x] If using **PCHV Mode**, this provides a target power cycle, therefore Power disconnect (VCC jumper) and complete mEDBG disconnect (R200, R201 and R203 jumpers)  needs to be removed.
- [x] Now the target / HV UPDI Programmer connections can be made to VCC, GND and UPDI/PA0.