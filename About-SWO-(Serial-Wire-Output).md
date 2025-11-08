# About SWO.

The Serial Wire Debug involves the pins on the ST-LINK/V2-1 part of the board (upper part of board under SWD in the MCU figure).

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/95a73daf-2383-4700-8669-3ba02f57d721" width="600px"></kbd></p>&nbsp;

The pins are labeled in the table below and are used to program/debug the STM32.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/9d0bbb0f-0dd7-4c70-9f15-92a12dd526e6" width="600px"></kbd></p>&nbsp;

The specific pin we want to focus on is the SWO pin (Serial Wire Output)
which provides trace output for debugging and is the 6th pin in the SWD channel.
It allows communication between the board and debugger interface
so you can receive constant feedback from the microcontroller.
Think of it as a way for the board to communicate to you in real time without interrupting the program.

To configure the ST-LINK, put the jumpers on the two sets of pins highlighted in the MCU diagram.
This will allow you to program the board using the ST-LINK.
Other than that, you will want to put jumpers on the middle and leftmost pins of JP5 to connect the board’s power to U5V (USB 5 volt).
You will also want to apply a jumper on JP6 so that the board isn’t measuring current and actually powered on.

From there,
you can configure the SWO pin so that you can communicate with the STM32 during code execution and debugging.
When you pair this with the `printf` function,
which must be implemented into your code with the library stdio.h,
we can easily read what is going on with the board by having messages be sent over the SWO.
This is useful for knowing which code sections are running,
being able to see what values the board is reading,
and debugging.

# SWO Demonstration.

This is what the port/pin configuration of the SWO wire should look like.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/339d46a7-663c-4a00-920b-18cd83c80300" width="600px"></kbd></p>&nbsp;

Enabling the SWO wire:
1. Go to Pinout & Configuration in the STM32CubeIDE and open System Core.
2. Select SYS in the System Core menu and set Debug to Trace Asynchronous SW. This will set the 3 pins PB3, PA14 and PA13 to connect to the debugger.
3. In Clock configuration, make sure that the system clock is correct (80MHz).
4. Press generate code and go to debugger configuration.
5. Select enable serial wire viewer and make sure the clock is 80MHz. Also check your SWD settings so that the debug probe is set to ST-LINK.

Debugging with the SWV Console:
1. Select Debug after enabling the serial wire.
2. Go to Window, Show View, SWV, and select SWV ITM Data Console.
3. Then Select Configure Trace at the top right of the window (the wrench and screwdriver).
4. Deselect everything except for port 0 under ITM Stimulus Ports.
5. Finally select trace port (dark circle) in the console window before stepping through any code so that the Serial Wire knows to begin communicating.

If you want to test out the SWO, you can use [this video](https://www.youtube.com/watch?v=cmUc8uR_s4I&t=74s) I found as practice.
It uses the aforementioned printf() function to make the serial wire message the console with whatever string you write in the function.

Afterwards you should be able to see the printed message in the SWV Console, as shown below.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/a6701c40-25fb-4e9a-8b5a-9f7b8aed7832" width="600px"></kbd></p>&nbsp;