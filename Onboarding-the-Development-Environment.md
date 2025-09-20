To compile, flash, and debug the firmware we develop for this project,
we'll need to set up your development environment.

First, download [Visual Studio Code](https://code.visualstudio.com/Download).

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/4425dcbb-abbf-4409-ab7e-ceeb09d45e1d" width="600px"></kbd></p>&nbsp;

> [!CAUTION]
> Make sure to not confuse _**Visual Studio Code**_ with _**Visual Studio**_.
> The latter is purple and bloated.
> There's no need for it.
>
> <p align="center"><kbd><img src="https://github.com/user-attachments/assets/d4d73f1b-3c7c-4619-8521-47f0fd33bc7c" width="600px"></kbd></p>&nbsp;



You should be done with ["Onboarding the Git Workflow"](https://github.com/RockSat-X/RSXVT2026/wiki/Onboarding-the-Git-Workflow) by now,
so go ahead and open the repository folder in VSC.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/4e5af3db-666f-494b-adfc-e607b1a901c0" width="600px"></kbd></p>&nbsp;

Once you've opened the repository folder,
go ahead and press `<CTRL-SHIFT-B>` to run build system.
When you do so,
you might get an error about how **"Python was not found"**.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/ac4cd30e-7c43-4aa2-8d59-7c88f9d6e092" width="600px"></kbd></p>&nbsp;

> [!IMPORTANT]
> If you get any other error,
> this might be due to your installed Python being out-of-date.
> Check which version you're using by opening a shell and running `python.exe --version`.
>
> <p align="center"><kbd><img src="https://github.com/user-attachments/assets/918e3f99-b63a-437a-9b11-0c875328ba4f" width="600px"></kbd></p>&nbsp;

So go get Python version 3.12 or higher.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/dfc165cb-d9b9-43e6-8f35-06d80d50b4ae" width="600px"></kbd></p>&nbsp;

Now go ahead and **restart Visual Studio Code**.
When you rerun the build system with `<CTRL-SHIFT-B>`,
you might get a different error now about how there's some missing programs.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/dbd1315e-d6bd-4a32-b03f-095c8582114c" width="600px"></kbd></p>&nbsp;


Now it's time to download the STM32 toolchain.
It's actually just a simple program we can download called [STM32CubeCLT](https://www.st.com/en/development-tools/stm32cubeclt.html),
but unfortunately it's behind a login-wall, so get ready to waste 10 minutes setting that up.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/2bcaa930-e955-4725-a49d-0a04f8a1a912" width="600px"></kbd></p>&nbsp;



If you go ahead and **restart Visual Studio Code** once more,
rerunning the build system with `<CTRL-SHIFT-B>` should finally be successful!

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/325ddd2f-6bf8-4269-977c-e9e8bd72dd9a" width="600px"></kbd></p>&nbsp;



Now,
if you're someone who has a Nucleo-H533RE or Nucleo-H7S3L8 board on hand,
it's time to begin flashing and debugging!
But _**before you plug in your board**_,
let's go over some common issues you might come across.
First,
go to the **"Run and Debug"** pane
and select `"ST-LINK: Build and flash firmware and stop at main."`
from the drop-down.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/f10abfca-2e9e-4cf2-99f8-977cd30ce656" width="600px"></kbd></p>&nbsp;


If you go ahead and run it using the green arrow button or by pressing `<F5>`,
you might get the following error:

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/bd5aefa4-5874-4ae5-a994-41cae23e6c94" width="600px"></kbd></p>&nbsp;

Go ahead and install the Cortex-Debug extension.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/307050f8-719c-4c9d-8b56-36ffe5890d3c" width="600px"></kbd></p>&nbsp;

Make sure to kill the terminal that might be still running and trying to debug with ST-Link
because Visual Studio Code is very sloppy with how it handles background tasks.
If uncertain, just restart VSC.


<p align="center"><kbd><img src="https://github.com/user-attachments/assets/9d0067d8-c3a8-4ed1-9e96-c46b45900114" width="600px"></kbd></p>&nbsp;

With the Cortex-Debug extension installed,
this should be the next expected error:

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/95e24883-0a41-4ea2-849b-6b393b462a60" width="600px"></kbd></p>&nbsp;


It is a little bit cryptic,
but this is because the debugger is trying to load the firmware so it knows what to show you,
but the issue is... *which firmware should it be loading?*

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
this will be `"SandboxNucleoH533RE"` or `"SandboxNucleoH7S3L8"` depending on what board you have.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/b1de5189-1dd9-48e1-8ef9-aa1813c56ab3" width="600px"></kbd></p>&nbsp;



**Your Nucleo board should still be unplugged from your machine**,
but let's see what happens if we still try to flash and debug the microcontroller anyways.
Go back to the **"Run and Debug"** pane and press the green arrow button again or just press `<F5>`.
Note that Visual Studio Code will stall for a while (like five seconds or so)
before you get an error message about a connection timeout.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/3b79578e-ef1b-40a8-8a27-3f4d866039d9" width="600px"></kbd></p>&nbsp;



Close the error box and move to the `TERMINAL` pane.
You might have the error where `pyserial` isn't installed.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/fe943ff5-634c-43f9-9ed0-f7ee8d7dcd61" width="600px"></kbd></p>&nbsp;


To install it,
click on the existing `powershell` terminal
(or click the plus icon to create one)
and do a `pip install pyserial`.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/f16e8764-ac8f-459a-9ed6-cce365dbe02b" width="600px"></kbd></p>&nbsp;



Alright,
let's go ahead and try relaunching again
but _**still have the Nucleo-H533RE disconnected**_.
You'll get a similar error message like last time
(after Visual Studio Code stops stalling after five seconds)
and if you move to the `TERMINAL` pane again,
you'll notice it complains about how there's no ST-Links found (as expected!).

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/1d513baf-6f50-4d4a-bda1-8f97e6222a1c" width="600px"></kbd></p>&nbsp;


Let's go back to that `powershell` terminal again
and run `python ./cli.py stlinks`.
It should report that there's still no ST-Links,
but if you plug in your Nucleo board
and rerun the command,
you should see your board pop up!

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/740a420d-327c-4882-ba33-420c7192ff5e" width="600px"></kbd></p>&nbsp;


Alright,
all the pieces have now been put together.
Now it's time to finally flash and debug your microcontroller!
If all has been going well,
you should be at the very first statement of the `main` function.
If you see something like this,
congratulations!

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/b80979f7-b636-4d33-857a-6b31aee59f94" width="600px"></kbd></p>&nbsp;

> [!IMPORTANT]
> If you're unlucky,
> the debugger will fail to flash the microcontroller.
>
> <p align="center"><kbd><img src="https://github.com/user-attachments/assets/fa066c93-6b78-4368-9eee-adb2e1ed1865" width="600px"></kbd></p>&nbsp;
>
> Unfortunately,
> _**this is normal**_;
> just restart the debugging session and hopefully the flashing operation is successful next time.


Now let's step into the `SYSTEM_init` procedure.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/b2760b8b-3315-4ca9-bb16-b070990433d6" width="600px"></kbd></p>&nbsp;


The procedure `SYSTEM_init` is where the microcontroller gets most of initialization routine done.
Feel free to step over each statement and take in the debugging experience.

> [!IMPORTANT]
> What I'm saying here and showing in the screenshot is actually slightly outdated.
> If you're using the latest version of the RSXVT2026 repository, the function is now called `STPY_init`
> instead of `SYSTEM_init`. This doesn't change anything for you, however, so don't worry about it.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/7191e2c8-5124-4b5f-9dad-ef46caf20fea" width="600px"></kbd></p>&nbsp;


You can go ahead and just let the microcontroller run from here on out.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/fd95cb13-213c-4db3-a6ee-604ebebdbf75" width="600px"></kbd></p>&nbsp;



When you want to stop the debugging session in Visual Studio Code,
just disconnect from the ST-Link; the MCU will keep chugging on.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/d853aa08-b9ed-4dad-92ef-4a1cbe6a68a3" width="600px"></kbd></p>&nbsp;



If you would like the serial output of the MCU,
go back to that `powershell` terminal and run `python ./cli.py talk`.
You might get another dependency error;
just do as say.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/929acdac-1629-4a4f-a597-6442e4744029" width="600px"></kbd></p>&nbsp;



With `python ./cli.py talk`,
you can see data sent from the MCU.
You can also go ahead and type to send characters for the MCU to receive.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/1d6d5de3-11b1-44e2-9793-e9392ab8934f" width="600px"></kbd></p>&nbsp;

You are now able to build, flash, and debug an STM32 microcontroller!

Your next step from here is to explore the codebase.
In particular, read the comments in `SandboxNucleoBoard.c`.

> [!IMPORTANT]
> I (Phuc Doan) do not use Visual Studio Code.
>
> So if you see weird squiggles or VSC saying `XYZ` is undefined or something,
> I wouldn't know how to fix it.
>
> I have only done the bare-minimum to make sure
> that you can at least build, flash, and debug the code.
>
> Nonetheless, if you do know how to improve the Visual Studio Code experience,
> feel free to make some pull-requests!

> [!NOTE]
> In fact, Visual Studio Code isn't really doing anything particularly special
> besides having pretty makeup.
> Most of the magic is coming from the Python script `cli.py` that's at the root of the repository.
> This Python script is what defines the build system and it's how Visual Studio Code
> can even flash and debug your firmware. 
>
> Since you really don't need VSC,
> you can do something similar to me where
> I use Vim (although I don't suggest it) to edit the source code
> and to invoke the Python script whenever I need to build
> the project.
>
> That's it. No magic there.
>
> For debugging though, the situation is a little bit weirder.
>
> Visual Studio Code uses the GDB debugger under the hood,
> but you can just work with GDB directly in the terminal,
> which is what I do.
> The debugging experience can be made better with TUI mode
> where it gets you closer to having something like a click-and-point GUI.
>
> <p align="center"><kbd><img src="https://github.com/user-attachments/assets/ed0a420c-2365-4cf3-b051-543165d36320" width="600px"></kbd></p>&nbsp;
>
> But guess what?
>
> STM32 toolchain's binary of GDB does not come with TUI on Windows.
>
> If you're on Linux, however, then the provided GDB does come with TUI,
> but it depends on `ncurses5`,
> which if you're on something like a recent version of Ubuntu,
> will not be available.
> In fact, the reason why GDB doesn't come with TUI mode on Windows is probably
> because they just didn't want to deal this `ncurses5` dependency.
>
> Nontheless, if you're stubborn like me
> and on a Debian-based Linux distribution (perhaps through Windows' WSL2),
> you might be able to fix this `ncurses5` dependency issue
> with this [Stack Overflow solution](https://askubuntu.com/questions/1537702/unable-to-install-libncurses5-in-ubuntu-server-24-04).
>
> ```bash
> sudo apt update
> cd ~/Downloads
> wget http://security.ubuntu.com/ubuntu/pool/universe/n/ncurses/libtinfo5_6.3-2ubuntu0.1_amd64.deb http://security.ubuntu.com/ubuntu/pool/universe/n/ncurses/libncurses5_6.3-2ubuntu0.1_amd64.deb 
> sudo apt install ./libtinfo5_6.3-2ubuntu0.1_amd64.deb ./libncurses5_6.3-2ubuntu0.1_amd64.deb
> ```

> [!TIP]
> If you're on Windows and don't like to write out `python`
> every time to invoke the `cli.py` script,
> you can add `;.PY` to the `PATHEXT` system environment variable.
>
> <p align="center"><kbd><img src="https://github.com/user-attachments/assets/a1a1d15f-6c61-4330-97c6-bea2274a05d9" width="600px"></kbd></p>

