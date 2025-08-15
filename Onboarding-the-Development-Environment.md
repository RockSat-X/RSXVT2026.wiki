To compile, flash, and debug the firmware we develop for this project,
we'll need to set up your development environment.

Now, there's two kinds of environments that can be set up depending on your level of effort.

The "easy" way is by using [Visual Studio Code](#the-beta-route).
This will likely be the most familiar development environment for you and by far the most user-friendly.
However,
if you're someone who uses Visual Studio Code,
it's a high chance you're also a Windows user,
and _**compilation on Windows is abysmally slow**_.

Furthermore,
the overall debugging experience of VSC has a lot of rough edges.
This is in part because I (Phuc Doan) do not use VSC,
so I have not put in all my efforts to make VSC a smooth experience (like ensuring IntelliSense works and whatnot).
I have only done enough to make sure building, flashing, and debugging work with VSC,
but nothing really beyond that.

But VSC just straight-up has issues of its own.
I've witnessed bugs with the debugger's expression watch window where expressions were not the correct value.
At times,
VSC will hang because of their crappy implementation of tasks and launches (I mean, who in their right mind thought JSON files were an appropriate format for something as complicated as this?).

If you're willing to go the extra mile,
either because you want to learn more about computers or just want faster compilation times,
then the second development environment can be done using [Linux](#the-sigma-chad-route) (which on Windows can be achieved using the Windows Linux Subsystem).

# The Beta Route.

Download [Visual Studio Code](https://code.visualstudio.com/Download).

(TODO)

# The Sigma Chad Route.

(TODO)

