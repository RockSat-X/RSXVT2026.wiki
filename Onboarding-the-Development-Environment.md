To compile, flash, and debug the firmware we develop for this project,
we'll need to set up your development environment.

First, download [Visual Studio Code](https://code.visualstudio.com/Download).

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/4425dcbb-abbf-4409-ab7e-ceeb09d45e1d" width="600px"></kbd></p>&nbsp;


You should be done with ["Onboarding the Git Workflow"](https://github.com/RockSat-X/RSXVT2026/wiki/Onboarding-the-Git-Workflow) by now,
so go ahead and open the repository folder in VSC.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/4e5af3db-666f-494b-adfc-e607b1a901c0" width="600px"></kbd></p>&nbsp;

Once you've opened the repository folder,
go ahead and press `<CTRL-SHIFT-B>` to run build system.
When you do so,
you might get an error like this:

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/ac4cd30e-7c43-4aa2-8d59-7c88f9d6e092" width="600px"></kbd></p>&nbsp;

So go get [Python](https://www.python.org/downloads/)! Version 3.12 or higher should be sufficient.

> [!CAUTION]
> I highly suggest getting Python through their official website and *not through Windows Store*.
> For some reason, if you download Python through Windows Store,
> you can't uninstall it,
> which can lead to dependency headaches.
> <p align="center"><kbd><img src="https://github.com/user-attachments/assets/f89beb55-e5ad-4954-88ef-2ebf35b0debc" width="600px"></kbd></p>&nbsp;



> [!IMPORTANT]
> Make sure to tick `Add python.exe to your PATH`.
> <p align="center"><kbd><img src="https://github.com/user-attachments/assets/919247a0-d052-4a81-8e61-b2cb4af68e2f" width="600px"></kbd></p>&nbsp;


Now go ahead and restart Visual Studio Code.
When you rerun the build system with `<CTRL-SHIFT-B>`,
you might get a different error now:

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/dbd1315e-d6bd-4a32-b03f-095c8582114c" width="600px"></kbd></p>&nbsp;


Now it's the time to download the STM32 toolchain.
It's actually just a simple program we can download called [STM32CubeCLT](https://www.st.com/en/development-tools/stm32cubeclt.html)
(but unfortunately it's behind a login-wall, so get ready to waste 10 minutes setting that up).
Version 1.19.0 or higher should be sufficient.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/2bcaa930-e955-4725-a49d-0a04f8a1a912" width="600px"></kbd></p>&nbsp;



If you go ahead and restart Visual Studio Code once more,
rerunning the build system with `<CTRL-SHIFT-B>` should be successful!

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/325ddd2f-6bf8-4269-977c-e9e8bd72dd9a" width="600px"></kbd></p>&nbsp;



Now,
if you're someone who has a NUCLEO-H533RE board on hand,
it's time to begin flashing and debugging!
But _**before you plug in your board**_,
let's go over some common issues you might come across.
First,
go to the "Run and Debug" pane and select the following option:

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/f10abfca-2e9e-4cf2-99f8-977cd30ce656" width="600px"></kbd></p>&nbsp;


If you go ahead and run this launch with the green arrow button (or by pressing `F5`),
you might get the following error:

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/95e24883-0a41-4ea2-849b-6b393b462a60" width="600px"></kbd></p>&nbsp;


It is a little bit cryptic,
but this is because the debugger is trying to load the firmware so it knows what it is debugging,
but the issue is... which *firmware*?

As we progress with our project,
we're going to have many different targets to write firmware for.
This would include flight computers, camera subsystems, and so on.
Thus,
before we can even flash any microcontroller and debug it,
we must first specify what our target is.

The way we specify this in Visual Studio Code
is by going to the `.vscode/settings.json` file
and filling out the `TARGET` field
with the name of the target.
For our tutorial,
this will be `"SandboxNucleoH533RE"`.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/b1de5189-1dd9-48e1-8ef9-aa1813c56ab3" width="600px"></kbd></p>&nbsp;



Your Nucleo-H533RE board,
if you have it,
should still be unplugged from your machine.
Let's see what happens if we still try to flash and debug the microcontroller anyways.
Go back to the "Run and Debug" pane and press the green arrow button again or relaunch using `(F5)`.
Note that Visual Studio Code will stall for a while (like five seconds or so) before you get the following error message:

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/3b79578e-ef1b-40a8-8a27-3f4d866039d9" width="600px"></kbd></p>&nbsp;



Close the error box and move to the `TERMINAL` pane.
You might have the error where `pyserial` isn't installed.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/fe943ff5-634c-43f9-9ed0-f7ee8d7dcd61" width="600px"></kbd></p>&nbsp;


To install it,
click on the existing `powershell` terminal and do a `pip install pyserial`.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/f16e8764-ac8f-459a-9ed6-cce365dbe02b" width="600px"></kbd></p>&nbsp;



Alright,
let's go ahead and try relaunching again,
but _**still have the Nucleo-H533RE disconnected**_.
You'll get a similar error message like last time after Visual Studio Code stops stalling after five seconds,
and if you move to the `TERMINAL` pane again,
you'll notice it complains about how there's no ST-Links found (as expected!).

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/1d513baf-6f50-4d4a-bda1-8f97e6222a1c" width="600px"></kbd></p>&nbsp;


Let's go back to that `powershell` terminal again
and run `python ./cli.py stlinks`.
It should report that there's no ST-Links once more.
Now it's the time to plug in your NUCLEO-H533RE!
If you rerun the command again,
you should see your NUCLEO board pop up!

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/740a420d-327c-4882-ba33-420c7192ff5e" width="600px"></kbd></p>&nbsp;


Alright,
all the pieces have now been put together.
Now it's time to finally flash and debug your microcontroller!
If all has been going well,
you should be at the very first statement of the `main` function.
If you see something like this,
congratulations!

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/b80979f7-b636-4d33-857a-6b31aee59f94" width="600px"></kbd></p>&nbsp;



Now let's step into the `SYSTEM_init` procedure.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/b2760b8b-3315-4ca9-bb16-b070990433d6" width="600px"></kbd></p>&nbsp;


The procedure `SYSTEM_init` is where the microcontroller gets most of initialization routine done.
Feel free to step over each statement and take in the debugging experience.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/7191e2c8-5124-4b5f-9dad-ef46caf20fea" width="600px"></kbd></p>&nbsp;


You can go ahead and just let the microcontroller run from here on out.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/fd95cb13-213c-4db3-a6ee-604ebebdbf75" width="600px"></kbd></p>&nbsp;



When you want to stop the debugging session in Visual Studio Code,
just terminate; the MCU will keep chugging on.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/d853aa08-b9ed-4dad-92ef-4a1cbe6a68a3" width="600px"></kbd></p>&nbsp;



If you would like the serial output of the MCU,
go back to that `powershell` terminal and run `python ./cli.py talk`.
You might get another dependency error;
just do as say.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/929acdac-1629-4a4f-a597-6442e4744029" width="600px"></kbd></p>&nbsp;



With `python ./cli.py talk`,
you can see data sent from the MCU.
You can also go ahead and type to send characters for the MCU to receive.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/548bfff6-da4e-4330-bbd2-643654b701e7" width="600px"></kbd></p>&nbsp;

You are now able to build, flash, and debug an STM32 microcontroller!