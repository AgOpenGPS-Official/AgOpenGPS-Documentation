---
title: 'RTK Corrections'
description: 'The AgIO settings for RTK corrections from the internet (NTRIP), a radio modem or a serial port.'
sidebar:
  order: 2
---

_Screenshots from AgIO 6.8.6._

## NTRIP

This section explains the NTRIP client, which fetches RTK corrections over the
internet. Open it from the RTCM menu with **NTRIP**. For a step-by-step guide,
see [RTK Setup](/software/setup/rtk/).

![The Source tab of the NTRIP Client Settings, with numbered areas](./img/agio-rtk.png)

1. **NTRIP On** – Enable or disable NTRIP (Networked Transport of RTCM via
   Internet Protocol).
2. **Computer Name and Networks** – Displays your computer name and all active
   networks.
3. **Caster Address** – Enter the IP or URL of your caster.
4. **Verify URL or IP** – Tap to verify the caster is accessible. Its IP address
   is shown above the button.
5. **Caster Credentials** – Enter your caster username and password. The (o)
   buttons show what you typed.
6. **Mount** – The mount point of the base station you use. Tap **Get Source
   Table** to retrieve the list of mounts the caster offers, and select the
   appropriate one.
7. **Caster Port** – The port used by the caster (default is 2101).
8. **Advanced** – Settings you rarely need: the HTTP version, connecting over
   plain TCP, and the size of the packets AgIO sends. Leave them unchanged unless
   your caster needs something else.

![The Position tab of the NTRIP Client Settings, with numbered areas](./img/agio-rtk-position.png)

1. **Manual Fix** – A position to send to the caster when you don't want to use
   the GNSS position.
2. **Use GPS Fix / Use Manual Fix** – Choose which position AgIO sends to the
   caster.
3. **Current GPS Fix** – The current GNSS position. Tap **Send To Manual Fix** to
   copy it into the manual fix.
4. **Send To GPS Using** – Select whether to send RTK to the receiver via serial
   or UDP, and specify the UDP port. Disable unused methods.
5. **GGA Interval** – Set how often a GGA sentence is sent to the caster. More
   frequent updates use more data. Set this to 0 to disable.

## Radio

![The Radio Settings dialog in AgIO](./img/agio-ntrip-radio.png)

For RTK corrections from a radio modem connected to the tablet.

1. **Port and Baud** – The serial port of the radio modem and its baud rate.
   Connect and disconnect with the plug buttons next to them. The magnifying
   glass on the right scans for ports again.
2. **Channels** – Your list of radio channels, each with an ID, a name and a
   frequency. If you enter the location of a channel's base station, the list
   also shows how far away it is. Add, edit and delete channels with the buttons
   on the right.
3. **Set channel** (the arrow at the top right) – Sends the frequency of the
   selected channel to the radio modem.
4. **Command and Response** – Type any command for the radio modem, send it with
   the arrow next to it, and see its reply.
5. **Radio** – Uses the radio as the correction source. Switching it on switches
   NTRIP from the internet off.

## Serial Port

![The Serial Pass Thru Configuration dialog in AgIO](./img/agio-ntrip-serial.png)

For RTK corrections that arrive on a serial port, for example from an external
radio with a serial output. AgIO passes them on to the GNSS receiver. For a
step-by-step guide, see [RTK Setup](/software/setup/rtk/).

1. **Port and Baud** – The serial port the corrections arrive on, and its baud
   rate. Connect and disconnect with the plug buttons; the magnifying glass
   scans for ports again.
2. **Send NTRIP To GPS Using** – How AgIO passes the corrections on to the
   receiver: over a serial port, or over UDP to the given port.
3. **Serial Pass On** – Switches the pass-through on. NTRIP from the internet
   and the radio have to be off first.
