---
title: 'Configuring the Teensy'
description: 'Loading the AgOpenGPS firmware onto the Teensy, with AOG-Configomatic or by hand.'
sidebar:
  order: 2
---

## Overview

In order for your Teensy to work in the AgOpenGPS system, you need to program it
with the relevant firmware. Sounds complex, but it isn't too hard really.

There three two options to do this:

- Using AOG-Configomatic (probably the most beginner-friendly method)
- Using the Teensyloader (the next easiest way)
- Using Teensyduinio (the not-so-easy way)

## AOG-Configomatic method

Go [here](https://github.com/lansalot/AOGConfigOMatic/releases) and check out
this AOG Teensy flashing tool, that will provide the firmware and everything for
you. All you should have to do is click two buttons. It provides a simple way to
pick and choose firmwares for you, and could save you having to look through
folders for the correct one for your use case.

![image](./img/teensy-flasher.png)

It will also configure the ublox F9P for you, so give it a try!

---

## Teensy Loader method

Download the hex file (this is the compiled software) and the program to load it
to the Teensy, from the repository:
https://github.com/AgOpenGPS-Official/Boards/tree/main/TeensyModules/AIO%20Micro%20v4/Firmware

![image](./img/github-teensy-firmware.png)

Run the TeensyLoader app:

![image](./img/teensy-loader.png)

and then select File, Open Hex, and open the hex file you downloaded.

![image](./img/teensy-loader.png)

Now would be a great time to plug the Teensy in - if this is the first time this
Teensy has been connected, it might well install some drivers, so give it a
moment to settle. When all is calm, press the green button to flash it. You
might have to press the white button on the Teensy too if nothing happens, to
allow the Teensy to pull the image down (generally, you only have to do this the
first time you flash it tho).

![image](./img/teensy-program-button.png)

Takes just a moment, then you're done!

## Teensyduinio method

See [Compiling the Teensy firmware](/hardware/setup/compiling-the-teensy-firmware/).
