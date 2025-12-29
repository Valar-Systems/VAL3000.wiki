Welcome to the VAL3000 wiki!

## Flashing new firmware
**Note:** The USB is connected directly to the ESP32 and uses USB CDC mode. There is **no ** USB to UART bridge, like the CP2102. When flashing the ESP32 for the **first time**, you need to **manually **enter boot/download mode using the Boot and Reset button. Usually, after successfully uploading new firmware, you will never need to do this manually again, the Arduino IDE will automatically do it for you.

To enter download mode, you need to **press and hold** BOOT button then **press and release** the RESET button, then **release **the BOOT button.

To use Serial Monitor in Arduino, set Tools-> USB CDC on Boot->Enabled