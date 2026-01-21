# ST-Link Shield - Revision 1.

**Designed by Phuc Doan.**

**Tag : [STS-R1](https://github.com/RockSat-X/RSXVT2026/releases/tag/STS-R1).**

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/b9d97118-4528-4516-9347-21e9c31f779b" width="600px"></kbd></p>&nbsp;

<p align="center">
<kbd><img src="https://github.com/user-attachments/assets/a50724e0-625b-4d5c-ba97-b202557fd82a" width="300px"></kbd>
<kbd><img src="https://github.com/user-attachments/assets/e60edda5-04dd-4dcf-b3c0-230f3fd738ca" width="300px"></kbd>
</p>&nbsp;


<p align="center"><kbd><img src="https://github.com/user-attachments/assets/b8a93391-c595-42a9-86dd-e88405db2607" width="600px"></kbd></p>&nbsp;

> [!TIP]
> No known issues with the ST-Link Shield PCB.




# Usage.

The purpose of this shield is to make it convenient to debug and program STM32 MCUs.
In particular, the debug connector has pins to supply the target with power, SWD interface (including SWO), and a UART serial channel.
The Nucleo-64 ST-Link has all of these things in place already,
but this shield makes it so the user does not have to fiddle around with jumper wires to set up the connection;
only a single cable is needed.

There are many other ST-Link debuggers on the market,
but none could do all the things I want (e.g. doesn't provide the target with power).

> [!WARNING]
> As mentioned, the shield can provide the debug target power,
> but the maximum current draw according to the user guide for Nucleo-64 boards (UM1724)
> is **300mA**.
> If the target gets close to drawing this limit,
> an external power supply is needed.
> Use additional +3.3V and GND pins for this.




# Mechanical.

The PCB is 44mm x 25mm with 2.4mm pin-sockets below to act as the securing mount to the Nucleo-64 ST-Link debugger.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/ecae09d7-2da8-4c0e-9c94-74a12c5ef3c2" width="600px"></kbd></p>&nbsp;

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/8e070956-4511-4c70-9bf0-8e0643dc15b6" width="600px"></kbd></p>&nbsp;





# Debug Connector.

The debug connector uses a 1.25mm Molex PicoBlade connector.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/ebf817c8-1790-4e0c-820a-75ae7b26ec3b" width="600px"></kbd></p>&nbsp;

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/0a156b61-dae0-4800-9824-8953469dd42e" width="600px"></kbd></p>&nbsp;



# Reset Button.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/fc60d9a7-ee78-4072-a561-3d49deed8806" width="600px"></kbd></p>&nbsp;

The `RESET` button puts the debug target into reset when pressed.



# Power Pins.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/64755caa-29ff-447e-9dd7-578235bf804b" height="600px"></kbd></p>&nbsp;

The additional 2.4mm pins for +3.3V and GND are given to make measurements easier.
These can also be where an external power-supply be connected.


# Power LED.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/fd73d33d-91aa-47fb-b52a-b6622b507549" width="600px"></kbd></p>&nbsp;

The `+3.3V` LED indicates the existence of a power supply.