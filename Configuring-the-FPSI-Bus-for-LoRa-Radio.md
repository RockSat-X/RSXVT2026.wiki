# SPI

A part of initializing the LoRa radio for the ESP32-S3 is configuring the SPI pins for the board. The reason for this is because the ESP32-S3 has a fully matrix-routable GPIO system, so any SPI signal can be assigned to almost any GPIO pin. However, the Wio-SX1262 has pre-mapped pins, so they need to be configured them accordingly. *Note that this is only specific to the ESP32S3 and other ESP models typically come with physically configured GPIO pins for the SPI. Also, there is a software issue where desktops/pcs can initialize the LoRa without this fspi fix but laptops can't without it so I would encourage trying to initialize LoRa before using this first.*

The following pin assignments must be made for the ESP32 and SX1262 to communicate through the SPI bus.

<img width="327" height="155" alt="image" src="https://github.com/user-attachments/assets/586032eb-05dc-4643-b6b3-4ab00e289672" />


## Initializing FSPI
1. Include the SPI Library through `#include <SPI.h>`.
2. Create an instance of the SPI Class and call the free SPI (FSPI) controller peripheral (the SPI holds multiple controllers) `SPIClass fspi(FSPI)`.
3. Include the fspi as the last parameter when initializing the LoRa radio packet module `static SX1262 packet_lora_radio = new Module(41, 39, 42, 40, fspi)` or you can add it using `packet_lora_radio.setSPI(fspi)`.
4. Finally, start the SPI using `fspi.begin(36, 37, 35, 41)`. This assigns the SX1262 signals (SCK, MISO, MOSI, and NSS) to specific GPIO pins of the ESP32S3.
5. Optional: To check if the radio is being configured correctly, you can check if `packet_lora_radio.begin() == RADIOLIB_ERR_NONE`.

*Note that the CS (NSS) pin number must match between the lora packet module and fspi.begin or you will get errors. In this example both are mapped to GPIO 41*

***
