# Vehicle Flight Computer - Revision 1.

**Designed by Phuc Doan.**

**Tag: [VFC-R1.1](https://github.com/RockSat-X/RSXVT2026/releases/tag/VFC-R1.1).**

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/0fc9e556-c526-4b94-8e8e-5538e8b8c385" width="600px"></kbd></p>&nbsp;

> [!IMPORTANT]
> This PCB has yet to be ordered, assembled, and evaluated completely.
> More erratas are to be expected, and documentation will be written to compensate for these issues.

---

> [!CAUTION]
> # Errata: USB-C receptacle `12401548E4#2A` is obsolete and is misrouted.
>
> <p align="center"><kbd><img src="https://github.com/user-attachments/assets/7a9f032f-ed6e-4fe7-a5fc-695670869d11" width="600px"></kbd></p>&nbsp;
>
> The USB-C receptacle used for the USB-UART bridge was designed for the `12401548E4#2A`, but this has since been out of production.
>
> More critically, the D- and D+ data lines of the receptacle was swapped with the MCP2221A IC's inputs. This has been now addressed in `USB_UART_Bridge (V9)`, but `VFC-R1.1` will have the faulty routing.
>
> <p align="center"><kbd><img src="https://github.com/user-attachments/assets/d8adedca-4dc4-4e5b-82a7-ec85687e1882" width="600px"></kbd></p>&nbsp;
>
> Assembled `VFC-R1.1` PCBs should not place components for the USB-UART bridge subcircuit.
> If evaluation of the USB-UART bridge subcircuit is needed, pads `VBUS`, `GND`, `D+`, and `D-` should be carefully soldered and connected to a stripped USB cable with the other end being a male USB-A.

---

> [!IMPORTANT]
> # Revision 1.1.
>
> `VFC-R1` did not account for the vehicle interface I2C lines.
> `VFC-R1.1` was a quick patch to fix this.







# Mechanical.

**:warning:TODO:warning:**





# Stack Connector.

**:warning:TODO:warning:**

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/a826894e-fa2e-43de-8963-20ecfe99b8eb" height="600px"></kbd></p>&nbsp;

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/8378efa4-074b-4596-902c-47afbf26323b" width="600px"></kbd></p>&nbsp;






# I/O Connector.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/dac83741-593a-4ec4-a66a-40fedce06c9c" width="600px"></kbd></p>&nbsp;

**:warning:TODO:warning:**



# STM32 Debug Connector.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/185a3910-9816-46e2-a436-8919ea09366f" width="600px"></kbd></p>&nbsp;

**:warning:TODO:warning:**




# Jumpers.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/631c570d-2a38-48a3-8d1b-aad4b6fd9f0b" width="600px"></kbd></p>&nbsp;

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/edf98ccb-c570-485b-a205-76e38103bf91" width="600px"></kbd></p>&nbsp;

**:warning:TODO:warning:**




# LEDs and Reset Button.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/e3679827-85a8-4454-8e20-b1267490c5be" width="600px"></kbd></p>&nbsp;

**:warning:TODO:warning:**
