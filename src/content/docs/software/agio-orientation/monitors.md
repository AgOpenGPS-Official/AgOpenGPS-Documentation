---
title: 'Monitors'
description: 'The UDP Monitor and Serial Monitor in AgIO, for seeing what AgIO, the modules and the GNSS receiver send each other.'
sidebar:
  order: 3
---

_Screenshots from AgIO 6.8.6._

AgIO has two monitors for finding out what goes on between AgIO, the modules and
the GNSS receiver. Open both from the
[Settings Menu](/software/agio-orientation/#settings-menu). The
[Ethernet (UDP) Setup Dialog](/software/agio-orientation/connections/#ethernet-udp-setup-dialog)
also has a button for the UDP Monitor.

## UDP Monitor

The UDP Monitor lists the messages AgIO sends and receives over Ethernet. Use it
to see whether AgIO and the modules talk to each other.

![The UDP Monitor, with numbered areas](./img/agio-udp-monitor.png)

1. **Columns** – One line per message:
   - **Time** – The seconds and milliseconds of the current minute.
   - **IP Address : Port** – The address and port the message went to or came
     from.
   - **PGN** – The [PGN](/glossary/#pgn) number of the message. `>` means
     AgIO sent the message, `<` means AgIO received it.
2. **Guide ->** – Opens the PGN Guide, a list of the PGN numbers with a short
   description of each.
3. **Clear** – Empties the list.
4. **Save** – Saves the list to the file zAgIO_UDP_log.txt in the folder with
   AgIO.exe.
5. **NTRIP** – Also lists the RTK corrections AgIO passes on to the receiver
   over UDP, as lines ending in `> NTRIP`. Green when on.
6. **NMEA** – Also lists the [NMEA](/glossary/#nmea) sentences the GNSS receiver
   sends over UDP. Green when on.
7. **Log** – Pauses the list and starts it again. Green while the list is
   running.
8. **Close** – Closes the UDP Monitor.

:::tip[No module answers?]
If no line with `<` appears, no module answers AgIO. Check the cabling and
the subnet, see [Ethernet Setup](/software/setup/ethernet/#if-it-doesnt-work).
:::

The PGN Guide lists the PGN numbers you see in the UDP Monitor:

![The PGN Guide window, listing PGN numbers from 254 Steer Data to 120 Hello GPS Reply with a description of each](./img/agio-pgn-guide.png)

## Serial Monitor

The Serial Monitor shows what arrives on a serial port, for example the output of
a Teensy connected over USB. With **Log**, it also shows the NMEA sentences AgIO
receives from the GNSS receiver.

![The Serial Monitor, with numbered areas](./img/agio-serial-monitor.png)

1. **Rescan Ports** – Updates the list of serial ports, for example after you
   plug in a USB device.
2. **Port and Baud** – The serial port and its baud rate, from 4800 to 460800.
   The baud rate has to match the device. As a hint, the window title suggests
   115200 for a Teensy and 38400 for an Arduino.
3. **Connect and Disconnect** – Opens and closes the port. A port that AgIO
   already uses for a connection can't be opened: AgIO shows **Unable to connect
   to Port**.
4. **Clear** – Empties the window.
5. **Save** – Saves the contents of the window to the file
   zAgIO_SerialMon_log.txt in the folder with AgIO.exe.
6. **Log** – Shows the NMEA sentences AgIO receives from the GNSS receiver, over
   USB or Ethernet, each with the time (minutes, seconds and milliseconds, UTC).
   This works independently of the port above. Green while it's on.
7. **Close** – Closes the Serial Monitor.
