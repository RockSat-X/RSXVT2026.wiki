> [!IMPORTANT]
> I'm writing this from memory, so some details might be missing.
> I'm also doing this on Linux, so you might see some slight differences on your Windows computer.

Download the [Arduino IDE](https://www.arduino.cc/en/software/). As of writing, version 2.3.6 is sufficient.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/8cb38a25-5f24-46a9-a971-be346b65da0a" width="600px"></kbd></p>&nbsp;

Download the `esp32` board manager.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/88d19e02-e96d-4d31-88a1-19717715ca99" width="600px"></kbd></p>&nbsp;

After the long download of the `esp32` board manager is done, now connect your ESP32. If you have one that looks something like this:

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/2183506e-8fb2-484c-999a-55177e74c5e7" width="600px"></kbd></p>&nbsp;

Then select `ESP32-WROOM-DA Module` as the board at the appropriate port.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/8ff3ba6f-d2fe-490d-aa6c-d81e4c4c30ec" width="600px"></kbd></p>&nbsp;

If you have one that looks something like this:

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/53dfe7fc-1a7a-424e-8bde-3004c2dfb014" width="600px"></kbd></p>&nbsp;

Then select `XIAO ESP32S3` as the board at the appropriate port.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/445eae5b-9567-4faa-8f42-0d8c4d3b83a5" width="600px"></kbd></p>&nbsp;

> [!TIP]
> If you're not sure which port to use, plug and unplug your ESP32 to see which port disappear and pop up.
> You can also use Device Manager to assess whether or not you have the necessary drivers for the ESP32's port.
>
> <p align="center"><kbd><img src="https://github.com/user-attachments/assets/a78f3fce-4d96-4930-aa5a-549201892dc1" width="300px"></kbd></p>&nbsp;

Test if you can compile and upload to the ESP32.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/e494401b-6cb0-476d-85c4-fbe8bf105f75" width="600px"></kbd></p>&nbsp;

> [!TIP]
> If you encounter an issue with uploading, it might because you first need to press the `BOOT` button the ESP32 before the upload.
> After the upload is complete, you might also need to press the `RESET` button (although the program that's being upload is an empty one anyways, so you wouldn't really notice anything).
>
> If you're still having issues, double check you have the correct board and port selected.
>
> If you're even still having problems, this might because of driver issues. Unfortunately, there's not much I could do to help you there besides to say you need to scour the internet for a fix.

For demonstration of the RF capabilities of the ESP32s, open the `ESP_NOW_Broadcast_Master` and the `ESP_NOW_Broadcast_Slave` examples.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/cb6fb1ef-68a3-4b11-ac3c-1b8e944be193" width="600px"></kbd></p>&nbsp;

Upload the `ESP_NOW_Broadcast_Master` example to one of your ESP32s. Once it's done uploading, open the Serial Monitor and set the baud rate to `115200` since that's what the example uses. You should see that the ESP32 is broadcasting a `"Hello, World! #xyz"` message and reporting that in the Serial Monitor.

> [!TIP]
> If need be, you could also try pressing the `RESET` button after uploading to ensure that the firmware runs.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/bb8b8a3c-5527-4c16-bbcf-339fefa69dcc" width="600px"></kbd></p>&nbsp;

Now connect your second ESP32 and _**MAKE SURE TO SELECT THE BOARD AND PORT APPROPRIATELY FOR THE SECOND ESP32 FOR THE `ESP_NOW_Broadcast_Slave` EXAMPLE**_; otherwise, you risk reprogramming your first ESP32!

After you have uploaded the `ESP_NOW_Broadcast_Slave` to the second ESP32, open the Serial Monitor and set the baud rate to `115200` since that's what the example uses. You should see that the ESP32 is picking up the master ESP32's broadcast message of `"Hello, World! #xyz"`.

<p align="center"><kbd><img src="https://github.com/user-attachments/assets/58d3ad57-33fa-45a1-84c5-6933cc7b54cb" width="600px"></kbd></p>&nbsp;

If you got this far, you're all set.