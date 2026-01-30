# Vehicle Miscellaneous Board - Revision 1.

**Designed by Phuc Doan.**

**Tag: [VMISC-R1.1](https://github.com/RockSat-X/RSXVT2026/releases/tag/VMISC-R1.1).**

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/1a9933cb-2d43-40d2-a587-c00c0746b85f" width="600px"></kbd></p>&nbsp;

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/1c76367a-3373-43f6-adc8-a4e8cf946cef" width="600px"></kbd></p>&nbsp;


---

# Erratas.

> [!CAUTION]
>
> Originally, the ESP32 was to be communicated via SPI,
> but due to conflicts with the LoRa module,
> UART is used instead.
> However, the pin-out and routing did not account for this change.
>
> As a temporary fix,
> `vn100_uart_tx` can be used for the UART-RX pin of the ESP32-XIAO-S3,
> as `vn100_uart_tx` is no longer used for its original purpose.

---

> [!IMPORTANT]
> # Revision 1.1.
>
> The first revision of `VFC-R1` did not account for the vehicle interface I2C lines,
> and because there was no space to have a connector for that, the stack connector
> had to be used so the connector can be placed in `VMISC-R1.1`.

---





# Mechanical.

The PCB is 5cm x 5cm with two M3 mounting holes. Two rows of 17 pin headers secures the other side and is meant to mount atop of the `VehicleFlightComputer` PCB. To ensure there's enough space between the two PCBs, a male and an extended female header can be used together.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/0627021b-8f33-4ce5-b2e6-27431806cd6d" width="600px"></kbd></p>&nbsp;

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/18a1b25e-7b0b-47a3-b69f-ad4ab5e9e213" width="600px"></kbd></p>&nbsp;



# Stack Connector.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/ce3a5677-6d06-4fdf-85f7-d5940ee34047" height="600px"></kbd></p>&nbsp;

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/fc042de3-0169-4c1c-8d57-c04ac2e598a5" width="600px"></kbd></p>&nbsp;





# VN-100 Connector.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/71e4d2f3-6bf6-4380-9d79-21af1f5a0b4c" width="600px"></kbd></p>&nbsp;

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/25a6ba44-d613-4492-a1aa-82a187b1cc4e" width="600px"></kbd></p>&nbsp;









# XIAO-ESP32.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/fc6db75d-5d53-4cb2-8bca-b0f4a689a38a" width="600px"></kbd></p>&nbsp;

The XIAO-ESP32 should be soldered onto the PCB directly so that the `VehicleFlightComputer` can reset the ESP32, but if needed, through-hole pins can be used instead.



# Miscellaneous Connector.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/77e5eb0c-7d0a-460d-a47a-ebf98c2524c9" height="600px"></kbd></p>&nbsp;

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/441ffa72-0478-4bc5-92ef-2a63190b95c2" width="600px"></kbd></p>&nbsp;

The miscellaneous connector is used for connecting the vehicle interface I2C lines (introduced in `VMISC-R1.1`). Future revisions may use the remaining unused pins.