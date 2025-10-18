# Main Flight Computer - Revision 1.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/43380fe0-f1ec-4844-bfb9-b4f434f44403" width="600px"></kbd></p>&nbsp;

This PCB can be found with tag [MFC-R1](https://github.com/RockSat-X/RSXVT2026/releases/tag/MFC-R1).

---

# Errata.

> [!IMPORTANT]
> This PCB has yet to be ordered, assembled, and evaluated completely.
> More erratas are to be expected, and documentation will be written to compensate for these issues.

### Buzzer.

The resistor values for the buzzer is still to be determined.
When deviating from the schematic,
make sure to use a large enough resistance to not overdraw the STM32H533VET6 and not to damage the selected buzzer.

### LEDs.

The resistor values for the LEDs are still being fine-tuned.
The current resistor values in the schematic can be deviated if the LEDs are deemed too bright or too dim.

### Primary Pin-Out Connector.

The connector is oriented in a way that is visually inconsistent.
Be aware of this discrepancy when making electrical connections.

---

# Overview.

### Mechanical.

The PCB is 6cm x 6cm and uses four M3 mounting holes.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/ae337c60-8646-467f-b140-dd2b27478f44" width="600px"></kbd></p>&nbsp;

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/6f71a638-a185-498d-a45f-e60f2ae4fe32" width="600px"></kbd></p>&nbsp;

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/85de5ecd-c384-4072-b444-c1f0160eeef5" width="600px"></kbd></p>&nbsp;

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/05f01fc8-d4e7-4d39-82b7-22b6fa7395b6" width="600px"></kbd></p>&nbsp;

For a 3D model, please go to the MFC-R1 tag and export a 3D model using KiCad with `MainFlightComputer.kicad_pcb`.

### Primary pin-out connector.

> [!WARNING]
> For the schematic and the physical connector's pin-out to be visually matching,
> the PCB has to be oriented up-right.
> This was an oversight (see errata).

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/74c84325-95a4-42d9-9af1-1c86c6dc8f52" height="600px"></kbd></p>&nbsp;

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/e3bfc84c-10e1-46a5-a03d-6ca35fb7a302" width="600px"></kbd></p>&nbsp;

### LEDs.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/f801e482-dae9-4b3f-86d2-60dbecf14793" width="600px"></kbd></p>&nbsp;

The `SERIAL` `TX`/`RX` LEDs indicate the data transfer between the STM32H533VET6 and the USB-UART bridge:

- When the `TX` LED is shining, this means the MCU is transmitting UART serial data.
- When the `RX` LED is shining, this means the MCU is receiving UART serial data.

The `D1` LED is an active-low RGB LED controlled by firmware.
The pin-outs for the LED in the schematic:

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/4c9d0fee-8a48-4629-9310-b54f5b1abde7" width="600px"></kbd></p>&nbsp;

The `3.3V` LED indicates there exists a +3.3V supply on the PCB.

The `VBUS` LED indicates there exists +5V supply from the USB connector.

### Buttons.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/6eb6d08c-fb62-4c67-86c5-d94a075c414d" width="600px"></kbd></p>&nbsp;

The `RESET` button resets the STM32H533VET6.

The active-low `USER` button is optionally used by the firmware.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/dd27da5a-a011-4d0b-bd09-53285ebc8f01" width="600px"></kbd></p>&nbsp;

### USB Connector.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/b9504df9-08fd-4c34-8bd9-48e26dc8b93e" width="600px"></kbd></p>&nbsp;

The vertical connector is Micro-USB, so a cable like the one depicted below is required for getting serial data.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/99d14825-2971-4e72-84da-79b22cdf7ae1" width="600px"></kbd></p>&nbsp;

The USB connector can also be a way to power the PCB (see the `VBUS` jumper).

### Debug Connector.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/a6454dd5-79ab-4f03-b130-42732c7dc60c" width="600px"></kbd></p>&nbsp;

The debug connector uses a 1.25mm Molex PicoBlade connector.

In anticipation of the Nucleo-64 ST-Link debug shield not being available, this PCB revision has pads to allow for the soldering of jumpers for the pins of the debug connector.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/798c6e26-8822-43cc-a869-56f6f2c89cb7" width="600px"></kbd></p>&nbsp;

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/8a66e9a3-de6a-4739-8a26-f40b0de93bb7" width="600px"></kbd></p>&nbsp;

### Jumpers for `BOOT0`, `VBUS`, and `QUIET`/`LOUD`.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/1fb9683c-e765-4752-add6-612e53eafc88" width="600px"></kbd></p>&nbsp;

For the `BOOT0` jumper:

- Shorting the middle pin and the top pin (denoted `1`) will set the MCU's `BOOT0` pin to +3.3V.
- Shorting the middle pin and the bottom pin (denoted `1`) will set the MCU's `BOOT0` pin to 0V.
- Having no jumper on this connector will leave the `BOOT0` pin floating.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/5a1dc43d-9e83-4303-97dd-e057536184e4" width="600px"></kbd></p>&nbsp;

For the `VBUS` jumper:

- Shorting the two pins will allow the USB connector to supply power to the PCB.
- Leaving the two pins open will prevent the PCB from using USB power.

The jumper is `JP3` in the schematic:

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/374730e2-0c71-4c19-b8f9-21c7293bb605" width="600px"></kbd></p>&nbsp;

For the `QUIET`/`LOUD` jumper:

- Shorting the middle pin with the top pin (denoted `QUIET`) will have buzzer be in series with a "large" resistance.
- Shorting the middle pin with the bottom pin (denoted `LOUD`) will have the buzzer in series with a "small" resistance.
- Having no jumper on this connector will leave the buzzer disabled (i.e. muted).

The jumper is `JP2` in the schematic:

> [!WARNING]
> The buzzer has some design issues. Please see the errata section.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/1cf2a59a-20f4-46aa-99b5-875d04bda014" width="600px"></kbd></p>&nbsp;

### Pull-ups / pull-downs.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/7d6a8aa1-fa5d-4f22-a281-0985f38c8c1b" height="600px"></kbd></p>&nbsp;

The columns of unlabeled resistors are intended to be optional pull-ups/pull-downs for certain peripheral pin-outs.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/9b245989-b863-4ea1-a966-1ad938c205ee" height="600px"></kbd></p>&nbsp;

If these are left unplaced, no pull-up/pull-down will be done.
These footprints exist to be entirely a precautionary measure in the event that they are necessary.

### Buzzer.

> [!WARNING]
> The buzzer has some design issues. Please see the errata section.

The PCB can be assembled with the `AST1109MLTRQ` buzzer:

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/0b07f263-0e68-4b5c-a24e-56566f5881aa" width="600px"></kbd></p>&nbsp;

or the PCB can be assembled with the `WT-1205` buzzer:

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/c293a002-6f15-422e-accd-d81d929ffabd" width="600px"></kbd></p>&nbsp;

It is intended that they cannot be both placed at the same time. See the design section for more information.

### uSD Series Resistors.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/65a3a23e-91e6-4fd7-ac2e-1eda7a8ecb78" width="600px"></kbd></p>&nbsp;

The resistors depicted in the picture above are series resistors going into the uSD card.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/cdbedf15-0ddd-4e7c-8133-b6e3d87e6fb6" width="600px"></kbd></p>&nbsp;

It is safe to not place any resistors and instead short the connection if needed. See the design section for more information.

---

# Design.