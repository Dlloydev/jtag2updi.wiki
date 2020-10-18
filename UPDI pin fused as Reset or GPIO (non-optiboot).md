### Manually changing the reset pin configuration for non-optiboot definitions:



<p align="center"><b>
CAUTION: This procedure assumes you are using a HV UPDI programmer. </b></p>
<p align="center">
<img src=https://user-images.githubusercontent.com/63488701/89702420-295e3c80-d90f-11ea-841a-b82ef96e2c96.jpg>
</p>



1. In "Tools", select the desired options for your board, chip, etc. (non-optiboot)

2. Run "Burn Bootloader"

3. Copy the avrdude command line (the line just above avrdude: Version 6.3-20190619)

4. Paste in your text editor

5. Now you'll need to edit the hex value for fuse5, its parameter will look like this **-Ufuse5:w:0xC7:m** (hex)
    or this **-Ufuse5:w:0b11000100:m** (binary)

6. Edit the fuse5 value to the one you've chosen from the table below

7. Copy the new avrdude command line

8. Open the Command Prompt, paste and enter (this runs avrdude and updates the fuses)

    

| Fuse5 Hex | Fuse5 Binary | PA0 Configuration | Save EEPROM  |
| --------- | ------------ | ----------------- | ------------ |
| C5        | 11000101     | UPDI              | retained     |
| C9        | 11001001     | Reset             | retained     |
| C1        | 11000001     | GPIO              | retained     |
| C4        | 11000100     | UPDI              | not retained |
| C8        | 11001000     | Reset             | not retained |
| C0        | 11000000     | GPIO              | not retained |

Upload this sketch to verify the new PA0 configuration:

```
#define LED_PIN PIN7_bm
#define LED_PORT PORTA

void setup() {
  LED_PORT.DIRSET = LED_PIN;
}

void loop() {
  if ((FUSE.SYSCFG0 & FUSE_RSTPINCFG_gm) == RSTPINCFG_UPDI_gc) {                     // UPDI mode
    ((millis() >> 7) & 15) ? LED_PORT.OUTCLR = LED_PIN : LED_PORT.OUTSET = LED_PIN;  // LED blinks at 0.5Hz
  }
  else if ((FUSE.SYSCFG0 & FUSE_RSTPINCFG_gm) == RSTPINCFG_RST_gc) {                 // Reset mode
    ((millis() >> 5) & 15) ? LED_PORT.OUTCLR = LED_PIN : LED_PORT.OUTSET = LED_PIN;  // LED blinks at 2Hz
  }
  else if ((FUSE.SYSCFG0 & FUSE_RSTPINCFG_gm) == RSTPINCFG_GPIO_gc) {                // GPIO mode
    ((millis() >> 3) & 15) ? LED_PORT.OUTCLR = LED_PIN : LED_PORT.OUTSET = LED_PIN;  // LED blinks at 8Hz
  }
  else {                                                                             // Invalid setting
    LED_PORT.OUTSET = LED_PIN;                                                       // LED remains ON
  }
}
```