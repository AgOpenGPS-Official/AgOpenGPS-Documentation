---
title: 'Configuring the Teensy'
description: 'Loading the AgOpenGPS firmware onto the Teensy, with AOG-Configomatic or Teensy Loader.'
sidebar:
  order: 2
---

_Checked against AOG-Configomatic 2.0.0.41._

The Teensy on the all-in-one board needs the AgOpenGPS firmware before it works
with AgOpenGPS. This page shows how to load it with AOG-Configomatic, a small
Windows tool from the community, or with Teensy Loader from PJRC, the maker of
the Teensy. To compile the firmware yourself, see
[Compiling the Teensy firmware](/hardware/setup/compiling-the-teensy-firmware/).

## Before you start

- Take the Teensy off the board and connect it directly to the PC with a USB
  cable.
- Connect only the Teensy, not a GNSS receiver at the same time.
- Close the Arduino IDE, if you have it open.

## Load the firmware with AOG-Configomatic

Download the latest release of
[AOG-Configomatic](https://github.com/lansalot/AOGConfigOMatic/releases) and
start it. Then follow these steps. The numbers in the screenshot are the step
numbers.

![The Teensy tab of AOG-Configomatic with AIO-4.1 selected, and the tab, the firmware list, the Teensy list and the Program! button marked for steps 1 to 4](./img/aog-configomatic-teensy.png)

1. Choose the **Teensy** tab.
2. Under **Available firmwares**, open **All-In-One** and select the firmware
   for your board: **AIO-4.1** for a v4 board, **AIO-2.5** for a v2.5 board.
   The other folders have firmware for special setups, such as Keya motors or
   steering over CANBUS. Only use them if you know you need them.
3. Check that your Teensy appears under **Teensy**. It appears by itself when
   you connect it.
4. Click **Program!** and wait until the message area shows
   `Finished programming`.

Then put the Teensy back on the board.

### If it doesn't work

- **Program!** stays greyed out: AOG-Configomatic doesn't see a Teensy, or you
  selected a folder instead of a firmware. Check the USB cable and select a
  firmware, not a folder.
- `Couldn't reboot Teensy - try pressing the white button on it to trigger download and press Program again`:
  press the white button on the Teensy, then click **Program!** again.

  ![The white button on the Teensy, marked with a red arrow](./img/teensy-program-button.png)

- `Are you sure nothing else is using the Teensy?`: another program, such as
  the Arduino IDE, is using the Teensy. Close it, or unplug the Teensy and plug
  it in again, and click **Program!** again.

## Load the firmware with Teensy Loader

If AOG-Configomatic doesn't work for you, you can load the firmware with Teensy
Loader. From the Boards repository, download the firmware (the `.hex` file) and
`teensyLoader.exe` from the folder for your board:

- [AIO v4 Firmware](https://github.com/AgOpenGPS-Official/Boards/tree/main/TeensyModules/AIO%20v4%20Firmware)
  for a v4 board.
- [AIO v2.5/Firmware](https://github.com/AgOpenGPS-Official/Boards/tree/main/TeensyModules/AIO%20v2.5/Firmware)
  for a v2.5 board.

Then:

1. Start `teensyLoader.exe`, choose **File** › **Open HEX File** and select the
   firmware.
2. Connect the Teensy to the PC. The first time, Windows might install drivers;
   wait until it's done.
3. Click **Auto**, so that it lights up green. If nothing happens, press the
   white button on the Teensy.

   ![Teensy Loader, asking to press the button on the Teensy](./img/teensy-loader.png)

After a moment, the firmware is loaded. Then put the Teensy back on the
board. PJRC's
[Teensy Loader guide](https://www.pjrc.com/teensy/loader_win10.html) shows the
program in more detail.
