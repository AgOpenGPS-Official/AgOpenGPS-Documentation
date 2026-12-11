---
title: 'Configuring the F9P'
description: 'Updating the firmware and loading the configuration onto the ZED-F9P receiver, with AOG-Configomatic or U-Center.'
sidebar:
  order: 1
---

_Checked against AOG-Configomatic 2.0.0.41._

A new ZED-F9P receiver needs the right firmware and a configuration before it
sends what AgOpenGPS needs. This page shows how to load both with
AOG-Configomatic, a small Windows tool from the community, or with U-Center,
u-blox's own tool.

:::caution[Firmware 1.13 only]
The configurations are made for firmware 1.13. Don't use a newer version: with
1.32, users found the roll unstable with two antennas.
:::

## Before you start

- If the receiver goes on a board, check the board first, as described in
  [Electrical testing and validation](/hardware/boards/all-in-one-boards/electrical-testing-and-validation/).
- Always connect an antenna to the receiver before you power it up.
- With two receivers (dual antenna), configure them one at a time, and mark
  which one goes into the left socket and which into the right. Seen with the
  antenna connectors at the front, the board has a left and a right socket.
  The two receivers get different configurations.

How you connect the receiver to the PC depends on its type:

- **Standard receivers** have their own USB jacks. Use the one at the front,
  next to the antenna connector, not the one at the back. You don't need the
  board for these.
- **Micro receivers** sit on the board, which needs 12 V to power them. Connect
  the PC to the board's micro USB jack for that receiver.

![A micro F9P receiver in the right socket of the board, with an antenna and a USB cable connected](./img/f9p-connections.png)

## Configure the receiver with AOG-Configomatic

Download the latest release of
[AOG-Configomatic](https://github.com/lansalot/AOGConfigOMatic/releases),
connect the receiver to the PC, and start AOG-Configomatic. Then follow these
steps. The numbers in the screenshot are the step numbers.

![The Ublox tab of AOG-Configomatic, with the buttons and options for steps 1 to 6 marked](./img/aog-configomatic-ublox.png)

1. Choose the **Ublox** tab.
2. Click **Rescan Ports** and select the receiver's port under **Serial
   ports**. If you're not sure which one it is, unplug the receiver, click
   **Rescan Ports** and see which port disappears.
3. Click **Connect**. At the top right, AOG-Configomatic shows the receiver's
   firmware version and either `Correct firmware version` (1.13) or
   `Incorrect fw version`. If the version is incorrect, go on with step 4,
   otherwise skip to step 5.
4. Click **Flash firmware** and confirm with **Yes**. Don't unplug the receiver
   until the message area shows `Flashing F9P firmware complete`. This takes a
   while. Then click **Connect** again and check that the firmware is now
   correct.
5. Choose the configuration:
   - **Single** for a single antenna.
   - **Dual - Right - Position** for the receiver in the right socket, with two
     antennas.
   - **Dual - Left - RelPos** for the receiver in the left socket, with two
     antennas.
6. Click **Configure F9P** and wait until the message area shows
   `Configuring receiver done`. The configuration is stored in the receiver, so
   you don't need to save it separately.

With two receivers, click **Disconnect** and connect the other receiver. With
micro receivers, power the board down and unplug the USB cable before you swap
them. Then repeat from step 2 with the other dual configuration, and set the
antenna offset in AgOpenGPS for the right antenna, which gives the position
(see
[Configuration › Antenna](/software/agopengps-orientation/configuration/#antenna)).

### Check that it works

While AOG-Configomatic is connected, the message area shows what the receiver
sends. With **Single** or **Dual - Right - Position**, you see lines starting
with `NMEA:`. With **Dual - Left - RelPos**, the receiver sends binary messages,
which show as `RELPOS message received (binary, not displayed)`.

### If it doesn't work

- `Please select a COM port`: select the receiver's port under **Serial ports**
  before you click **Connect**.
- `Error opening serial port - make sure anything using it (U-Center?) is closed!`:
  another program, such as U-Center or AgIO, is using the port. Close it and
  click **Connect** again.
- `No messages received - trying Xbee mode!`: AOG-Configomatic didn't get any
  data from the port and tries again at a slower speed. Check that you selected
  the right port and that the receiver has power.
- `Firmware MUST be version 1.13. Please flash it first.`: flash the firmware as
  in step 4 before you configure the receiver.
- `Serial port is not open - please Connect`: click **Connect** first.
- `Too many errors, aborting` or `Error sending configuration to receiver`:
  the configuration didn't reach the receiver. Click **Disconnect** and repeat
  from step 2.

## Configure the receiver with U-Center

If AOG-Configomatic doesn't work for you, you can do the same with U-Center.
You need:

- [U-Center v22.07](https://content.u-blox.com/sites/default/files/2022-09/u-centersetup_v22.07.zip).
  If U-Center doesn't start because a `.dll` file is missing, install
  Microsoft's
  [Visual C++ 2013 runtime](https://aka.ms/highdpimfc2013x86enu) and
  [Visual C++ 2015–2022 runtime](https://aka.ms/vs/17/release/vc_redist.x86.exe).
- The firmware and configuration files from the
  [Ublox F9P folder](https://github.com/AgOpenGPS-Official/Boards/tree/main/Ublox%20F9P)
  of the Boards repository (or all of the repository as a
  [zip file](https://github.com/AgOpenGPS-Official/Boards/archive/refs/heads/main.zip)).
  The `.bin` file is the firmware 1.13, and the `.txt` files are the
  configurations.

### Connect to the receiver

Connect the receiver to the PC and open U-Center. In the menus at the top left,
choose the receiver's COM port and a [baud rate](/glossary/#baud-rate) of
**460800**. If you're not sure which port it is, try them one after the other
until U-Center connects.

![The connection menu in U-Center, with the COM ports](./img/u-center-port.png)![The baud rate menu in U-Center, with 460800 selected](./img/u-center-baud.png)

### Update the firmware

Choose **Tools** › **Firmware Update**. Under **Firmware image**, select the
[firmware 1.13](https://github.com/AgOpenGPS-Official/Boards/blob/main/Ublox%20F9P/UBX_F9_100_HPG113.7e6e899c5597acddf2f5f2f70fdf5fbe.bin),
switch on **Use this baudrate for update** with **460800**, and click **Go**
at the bottom left. After a minute or two, if there's no error message, the
firmware is updated. The
[ArduSimple guide](https://www.ardusimple.com/zed-f9p-firmware-update-with-simplertk2b/)
shows the firmware update in more detail (skip its step 1, you already have the
firmware). The screenshot shows an older firmware file.

![The Firmware Update Utility in U-Center, with the firmware image and Use this baudrate for update set to 460800](./img/u-center-firmware-update.png)

### Load the configuration

Choose **Tools** › **Receiver Configuration**.

![The Tools menu in U-Center, with Receiver Configuration](./img/u-center-menu-receiver-configuration.png)

Click the **...** button next to **Configuration file** and select the file for
this receiver:

- [1.13 SingleAntennaRover.txt](https://github.com/AgOpenGPS-Official/Boards/blob/main/Ublox%20F9P/1.13%20SingleAntennaRover.txt)
  for a single antenna.
- [1.13 DualAntennaHeading_RelPos-Left.txt](https://github.com/AgOpenGPS-Official/Boards/blob/main/Ublox%20F9P/1.13%20DualAntennaHeading_RelPos-Left.txt)
  for the receiver in the left socket, with two antennas.
- [1.13 DualAntennaPosition_GGA VTG RTCM-Right.txt](https://github.com/AgOpenGPS-Official/Boards/blob/main/Ublox%20F9P/1.13%20DualAntennaPosition_GGA%20VTG%20RTCM-Right.txt)
  for the receiver in the right socket, with two antennas.

Then click **Transfer file -> GNSS**. The screenshot shows an older
configuration file.

![The Load/Save Receiver Configuration dialog in U-Center, with the button to choose the configuration file and Transfer file -> GNSS](./img/u-center-transfer-file.png)

When the transfer is done, store the configuration in the receiver: choose
**Receiver** › **Action** › **Save Config**. Alternatively, choose **View** ›
**Messages View**, open **UBX** › **CFG (Config)** › **CFG (Configuration)**,
select **Save current configuration** and all the devices, and click **Send**
at the bottom left.

![The Messages view in U-Center, with Save current configuration selected for all devices and the Send button](./img/u-center-save-config.png)

With two receivers, connect the other receiver. With micro receivers, power the
board down and unplug the USB cable before you swap them. Then repeat from
[Connect to the receiver](#connect-to-the-receiver) with the other dual
configuration, and set the antenna offset in AgOpenGPS for
the right antenna, which gives the position (see
[Configuration › Antenna](/software/agopengps-orientation/configuration/#antenna)).

:::note[RTK base station]
The folder also has a configuration for an RTK base station,
`1.32 RadioBaseStation.txt`. It is meant for firmware 1.32, which isn't in the
folder.
:::
