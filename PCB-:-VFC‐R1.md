# Vehicle Flight Computer - Revision 1.

**Designed by Phuc Doan.**

**Tag: [VFC-R1.2](https://github.com/RockSat-X/RSXVT2026/releases/tag/VFC-R1.2).**

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/13db5863-fb79-4c40-8c70-e296bc598ef8" width="600px"></kbd></p>&nbsp;

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/9f5ae530-38af-41d1-881d-4c4f565e0582" width="600px"></kbd></p>&nbsp;

> [!IMPORTANT]
> This PCB has yet to be ordered, assembled, and evaluated completely.
> More erratas are to be expected, and documentation will be written to compensate for these issues.


---

# Erratas.

> [!CAUTION]
>
> The ribbon I/O connector for this revision (`FFC2B28-24-G`) worked, but is not very mechanically strong.
> The cable can be inserted and locked into place, but the depth of insertion is not very deep.
> Furthermore, the locking mechanism is made of a small piece of plastic, which I myself broke.
>
> For future revisions, a larger ribbon connector should be used.

> [!CAUTION]
> <p align="center"><kbd><img src="https://github.com/user-attachments/assets/d8fa8a47-7440-4b7a-a938-1c7246bd3716" width="600px"></kbd></p>&nbsp;
>
> The pin-out for the S8050 is wrong on the PCB.
> This is due to the fact that KiCad's symbol for the S8050 was for the TO-92 footprint,
> but the SOT-23 footprint used on the PCB has a different pin numbering order.
>
> The transistor should not be placed as it's also completely unnecessary for the `AST1109MLTRQ` since it draws so little current.
> The `R16` and `R17` resistors are also too large.
> For future revisions,
> the two resistors should be 0 ohms (short) and 1000 ohms.

> [!CAUTION]
>  <p align="center"><kbd><img src="https://github.com/user-attachments/assets/d26b483b-488a-4aea-a022-6782ac7228a5" width="600px"></kbd></p>&nbsp;
>
> The uSD connector could potentially short power and ground when unlatched.
> This does not pose a flight risk, but can be a risk during development.
>
> This can be fixed by taping the top of the connector so it won't be conductive.

> [!CAUTION]
> <p align="center"><kbd><img src="https://github.com/user-attachments/assets/e72444dc-11f3-4dfc-9413-d5cc774d2f8f" width="600px"></kbd></p>&nbsp;
>
> The series resistors are not helpful and should be omitted.
>
> More importantly, a pull-up resistor for the `CMD` and `DAT0` should be accounted for in the next revision.
> As of now, using the MCU's GPIO's internal pull-up resistor is sufficient.

> [!CAUTION]
> <p align="center"><kbd><img src="https://github.com/user-attachments/assets/945bd84b-ecf2-428d-becc-27fafc41ed40" width="600px"></kbd></p>&nbsp;
>
> LED is too bright. Use larger resistor such as 10,000 ohms instead.


---

> [!IMPORTANT]
> # Revision 1.1: Missing vehicle interface I2C lines.
>
> `VFC-R1` did not account for the vehicle interface I2C lines.
> `VFC-R1.1` was a quick patch to fix this.








---

> [!IMPORTANT]
> # Revision 1.2: USB-C receptacle `12401548E4#2A` was obsolete and was also misrouted.
>
> The USB-C receptacle used for the USB-UART bridge was designed for the `12401548E4#2A`, but this has since been out of production.
>
> More critically, the D- and D+ data lines of the receptacle was swapped with the MCP2221A IC's inputs. This has been now addressed in `USB_UART_Bridge (V9)` and in `VFC-R1.2`.
>
> <p align="center"><kbd><img src="https://github.com/user-attachments/assets/d8adedca-4dc4-4e5b-82a7-ec85687e1882" width="600px"></kbd></p>&nbsp;








# Mechanical.

The PCB is 5cm x 5cm and is designed to have the `VehicleMiscellaneousBoard` stacked above it.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/034a881e-4070-44f8-927f-3d3d0f8657ee" width="600px"></kbd></p>&nbsp;

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/d82e77ba-15b4-439a-9446-269ca7c054ca" width="600px"></kbd></p>&nbsp;

The components on the bottom of the board is placed so that they'll be accessible through the CONSat's frame.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/3d57ed5f-170d-458d-b0d4-9ecdd22559d6" width="600px"></kbd></p>&nbsp;


# Stack Connector.

The following is the stack connector as of `VFC-R1.2` that is meant to interface with `VehicleMiscellaneousBoard`.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/a826894e-fa2e-43de-8963-20ecfe99b8eb" height="600px"></kbd></p>&nbsp;

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/a4853cc5-816e-428b-9400-60da9534985e" width="600px"></kbd></p>&nbsp;






# I/O Connector.

The I/O connector (`FFC2B28-24-G`) is meant to provide power and data signals to/from the `VehiclePowerDistributionSystem`. Left-most pin in the first picture is pin 1.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/dac83741-593a-4ec4-a66a-40fedce06c9c" width="600px"></kbd></p>&nbsp;

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/2d3d5394-f0fe-49a9-b52a-9af17c022e17" width="600px"></kbd></p>&nbsp;






# STM32 Debug Connector.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/185a3910-9816-46e2-a436-8919ea09366f" width="600px"></kbd></p>&nbsp;

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/7378e8e2-4e20-40fa-bc20-b68ac69af9aa" width="600px"></kbd></p>&nbsp;

The button, when pushed, sets BOOT0 to +3.3V; otherwise BOOT0 is set to GND.






# Jumpers.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/631c570d-2a38-48a3-8d1b-aad4b6fd9f0b" width="600px"></kbd></p>&nbsp;

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/74432fd9-97a4-4676-9935-712755673f85" width="600px"></kbd></p>&nbsp;

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/edf98ccb-c570-485b-a205-76e38103bf91" width="600px"></kbd></p>&nbsp;

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/85adb8b0-97cb-4eae-a24a-62b00391f4da" width="600px"></kbd></p>&nbsp;





# LEDs and Reset Button.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/e3679827-85a8-4454-8e20-b1267490c5be" width="600px"></kbd></p>&nbsp;

- `D3` is RX activity of the USB-UART bridge.
- `D4` is TX activity of the USB-UART bridge.
- `D2` is indication of +3.3V supply.
- `D1` is indication of VBUS supply.
- `D5` is user LED controlled by the STM32H533VET6.
- `SW2` resets the STM32H533VET6 microcontroller.