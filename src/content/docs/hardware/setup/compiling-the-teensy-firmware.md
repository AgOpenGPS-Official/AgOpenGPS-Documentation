---
title: 'Compiling the Teensy firmware'
description: 'Compiling the firmware from source and loading it onto the Teensy with the Arduino IDE and Teensyduino.'
sidebar:
  order: 3
---

Usually you load a finished firmware onto the Teensy, as described in
[Configuring the Teensy](/hardware/setup/configuring-the-teensy/). Compile it
yourself only if you want to change the code or need a change that isn't in a
finished firmware yet. You need the Arduino IDE, the program for writing and
loading code onto boards like the Teensy, and Teensyduino, which adds support
for the Teensy to it.

:::caution[Arduino IDE 1.8.19 and Teensyduino 1.57]
Use Teensyduino 1.57: with newer versions, the Teensy keeps rebooting once
it's loaded. The Teensyduino 1.57 installer only works with the Arduino IDE
1.8.
:::

The screenshots on this page show older versions of the firmware and its
folders. The steps are the same.

## Install the software

1. Download the [Arduino IDE 1.8.19](https://www.arduino.cc/en/software):
   under **Legacy IDE (1.8.19)**, choose **Windows Win 7 and newer** and click
   **DOWNLOAD**. Also download
   [Teensyduino 1.57](https://www.pjrc.com/teensy/td_157/TeensyduinoInstall.exe).

   ![The Legacy IDE (1.8.19) section of the Arduino download page, with Windows Win 7 and newer and the DOWNLOAD button](../img/arduino-legacy-ide-download.png)

2. Install the Arduino IDE with the default settings. When Windows asks
   whether to install device software, click **Install**.

   ![Windows asking whether to install the Adafruit ports driver](../img/arduino-device-software-1.png)
   ![Windows asking whether to install the Arduino USB driver from Arduino srl](../img/arduino-device-software-2.png)
   ![Windows asking whether to install the Arduino USB driver from Arduino LLC](../img/arduino-device-software-3.png)

3. Start the Teensyduino installer and click **Next**.

   ![The first page of the Teensyduino 1.57 installer, listing the supported Arduino versions](../img/teensyduino-installer.png)

4. On **Virtual Serial Driver**, click **Next**. On Windows 10 and newer, no
   driver is needed.

   ![The Virtual Serial Driver page of the Teensyduino installer, saying that no driver installation is needed](../img/teensyduino-install-serial-driver.png)

5. On **Select Arduino Folder**, check that the folder of the Arduino IDE is
   selected, and click **Next**.

   ![The Select Arduino Folder page of the Teensyduino installer, with the Arduino folder selected](../img/teensyduino-arduino-folder.png)

6. On **Libraries to Install**, leave **All** selected and click **Next**.

   ![The Libraries to Install page of the Teensyduino installer, with All selected](../img/teensyduino-install-libraries.png)

7. When the installer shows **Finished**, click **Done**.

   ![The Finished page of the Teensyduino installer](../img/teensyduino-install-finished.png)

## Get the code

Download the
[Boards repository as a zip file](https://github.com/AgOpenGPS-Official/Boards/archive/refs/heads/main.zip),
right-click it and choose **Extract All**. In the extracted `Boards-main`
folder, the code for your board is in:

- `TeensyModules\AIO v4 Firmware\AIO_v4_Firmware` for a v4 board.
- `TeensyModules\AIO v2.5\Firmware\Autosteer_gps_teensy_v2_5` for a v2.5
  board.

## Compile and load the firmware

1. Take the Teensy off the board and connect it to the PC with a USB cable.
2. Start the Arduino IDE. If Windows Defender Firewall asks about Java, click
   **Allow access**.

   ![Windows Defender Firewall asking whether to allow Java, with the Allow access button](../img/arduino-java-firewall.png)

3. Choose **File** › **Open**, go to the folder for your board and open the
   file with the same name as the folder (type **Arduino file**). It opens in a new window; you
   can close the empty one.

   ![The Look in list of the Open dialog, with a red arrow at the firmware folder](../img/arduino-open-sketch-folder.png)
   ![The Open dialog of the Arduino IDE, with the Arduino file that has the same name as the folder selected](../img/arduino-open-sketch.png)

4. Choose **Tools** › **Board** › **Teensyduino** › **Teensy 4.1**.

   ![The Tools menu of the Arduino IDE, with Board, Teensyduino and Teensy 4.1](../img/arduino-select-board.png)

5. Choose **Tools** › **CPU Speed** › **450 MHz**. This keeps the chip a little
   cooler.

   ![The Tools menu of the Arduino IDE, with CPU Speed and 450 MHz](../img/arduino-select-cpu-speed.png)

6. Choose **Tools** › **Port** and the port that says **Teensy 4.1**.

   ![The Tools menu of the Arduino IDE, with Port and COM3 Serial (Teensy 4.1)](../img/arduino-select-port.png)

7. Click **Upload**, the arrow pointing right in the toolbar. The Arduino IDE
   compiles the firmware, which can take up to a couple of minutes, and loads
   it onto the Teensy. When the status bar shows **Done uploading.**, the
   firmware is on the Teensy. Teensy Loader opens as well; press the white
   button on the Teensy only if the upload doesn't finish.

   ![The toolbar of the Arduino IDE, with the Upload button framed, second from the left](../img/arduino-toolbar.png)
   ![The Arduino IDE compiling the firmware, with the progress bar at the bottom](../img/arduino-upload.png)
   ![The Arduino IDE after Done uploading, with Teensy Loader open](../img/arduino-teensy-flasher.png)

Warnings at the bottom of the window are fine. Red error messages mean that
something went wrong (see [If it doesn't work](#if-it-doesnt-work)).

## Check that it works

Choose **Tools** › **Serial Monitor**. The Serial Monitor shows the messages
the firmware writes when it starts, such as `Start setup`. Messages about
missing hardware, such as `ADC Connecton FAILED!`, are normal while the Teensy
is off the board.

![The Tools menu of the Arduino IDE, with Serial Monitor](../img/arduino-menu-serial-monitor.png)
![The Serial Monitor with the start-up messages of the firmware](../img/arduino-serial-monitor.png)

Then put the Teensy back on the board.

## If it doesn't work

- **Red error messages when compiling:** check that **Tools** › **Board** is
  set to **Teensy 4.1** (step 4). The selected board is shown at the bottom
  right of the window. With any other board, compiling fails, with different
  messages for each board.

  ![Error messages at the bottom of the Arduino IDE, with the status bar showing Teensy 4.0, the wrong board](../img/arduino-problems.png)

- **The Teensy keeps rebooting after loading, and Windows keeps playing the
  USB sound:** you used a Teensyduino version other than 1.57. Install 1.57,
  or load a finished firmware as described in
  [Configuring the Teensy](/hardware/setup/configuring-the-teensy/).
- **No port says Teensy 4.1:** open the Device Manager (right-click **Start**
  and choose **Device Manager**). Under **Ports (COM & LPT)**, the Teensy
  appears as **USB Serial Device (COMx)**, without a warning sign. If it
  doesn't appear, check the USB cable. To tell which port is the Teensy,
  unplug other devices that use a COM port, such as GNSS receivers.

  ![The Device Manager with Ports (COM & LPT) open, showing USB Serial Device (COM3)](../img/device-manager-ports.png)

For any other problem, see
[How to ask for help](/troubleshooting/#how-to-ask-for-help).
