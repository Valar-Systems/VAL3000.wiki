Welcome to the VAL3000 wiki!

## Flashing new firmware
**Note:** The USB is connected directly to the ESP32 and uses USB CDC mode. There is **no ** USB to UART bridge, like the CP2102. When flashing the ESP32 for the **first time**, you need to **manually **enter boot/download mode using the Boot and Reset button. Usually, after successfully uploading new firmware, you will never need to do this manually again, the Arduino IDE will automatically do it for you.

To enter download mode, you need to **press and hold** BOOT button then **press and release** the RESET button, then **release **the BOOT button.

To use the Serial Monitor in Arduino, set **Tools-> USB CDC on Boot->Enabled**

## Additional Firmware
Simple firmware for this device can be found in the firmware folder. It's a good place to begin and get familiar with how the TMC2209 works and will have the motor spinning right away.

If you would like more advanced firmware, consider using the [Ropener](https://github.com/Valar-Systems/Ropener) firmware. The Ropener is a smart curtain opener that allows you to open/close curtains via API or Matter integration with Apple Home/Google Home/ Home Assistant.

## Learn more about Stepper Motors
Please consider downloading this [PDF](https://valarsystems.com/products/controlling-trinamic-drivers-pdf?utm_source=copyToPasteBoard&utm_medium=product-links&utm_content=web) for a more advanced guide on programming stepper motor drivers

## Driving the TMC2209
There are two ways to drive the TMC2209

1. STEP/DIR interface
2. Internal Pulse Generator

In short: It's recommended to use the internal pulse generator, otherwise the ESP32 cannot be used for any other function.

Ste


