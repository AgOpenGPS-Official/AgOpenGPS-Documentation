---
title: 'AgIO Orientation'
description: 'The AgIO main window, its menus, and the dialogs for connections, RTK corrections and monitoring.'
sidebar:
  label: 'AgIO'
  order: 3
childList: true
---

_Screenshots from AgIO 6.8.6._

## Main Display

![The AgIO main window, with numbered areas](./img/agio.png)

This section describes the main AgIO window and its key areas:

1. **RTK Information Area** – Displays the status of the RTK corrections:
   - The amount of correction data received in this session.
   - The status of the connection, for example 'Listening', 'Authorizing',
     'Waiting' or, for corrections from a serial port, 'RTCM Serial'.
   - A timer. While connecting, it counts down until the next connection
     attempt. Tap this outlined box to pause the RTK connection, and tap it
     again to restart it.

2. **Connections** – Displays the IP addresses of the computer's network
   connections. Tap the network icon to configure networking. If UDP is off, a
   dialog asks you to switch it on: tap **UDP Off** so it turns green, then
   tap OK. (Linux users: this is where you can change the loopback address.)
   Once UDP is on, the icon opens the
   [Ethernet setup dialog](/software/agio-orientation/connections/#ethernet-udp-setup-dialog) instead. Below the icon,
   **Com Ports** shows a serial port found on the computer, or 'None'. It's
   updated when AgIO starts and when you open the
   [serial connections](/software/agio-orientation/connections/#serial-connections) dialog.

   ![The small Ethernet Configuration dialog for switching UDP on](./img/agio-ethernet.png)

3. **Modules and Status** – Each icon represents a [module](/glossary/#module): IMU, steering, GNSS
   receiver and machine. Tap an icon to open the dialog for connecting to serial
   ports.

   Icon colors indicate status:
   - **Green:** Communicating normally
   - **Red:** Lost communication after being connected
   - **No color:** Not connected this session
   - The small numbers beside the GPS icon show data bytes sent and received.

4. **Flyout Button** – Tap to expand and view the full AgIO display (see next
   section).

5. **Position Information** – Shows the current latitude and longitude. Tap the
   icon to view a dialog with all [NMEA](/glossary/#nmea) information.

6. **Settings Menu** – See [Settings Menu](#settings-menu) below.

7. **RTCM Menu** – Choose where the RTK corrections come from. See
   [RTCM Menu](#rtcm-menu) below.

8. **AgOpenGPS** – Starts AgOpenGPS, or brings it to the front if it's already
   running.

Many settings need an AgIO profile. If you're still using the default profile,
AgIO asks you to create or choose one first (see **Profiles** under
[Settings Menu](#settings-menu)).

## Main Display (expanded view)

![The expanded AgIO main window, with numbered areas](./img/agio-full.png)

The full display provides detailed information and controls:

1. **Show/Hide Modules** – Hide unused modules by tapping 'X'. Tap '+' to
   restore them.
2. **RTK Caster IP Address and Mount** – Displays the IP address, mount, and
   packet bytes sent.
3. **Steer Module Information** – Shows steering angle, raw A/D converter
   counts, and switch status (updates once per second).
4. **Machine Module Section Status** – Displays section on/off status. If
   sections do not change to '1' when activated, check for issues.
5. **RTK Parsing** – Provides a rough estimation of station ID and sentences
   found. Note: RTK is complex; this is for reference only.
6. **Steer Ping and Tool Ping** – How long the steer module and the machine
   module took to answer, in milliseconds.
7. **GPS_OUT** – Starts GPS_Out, a separate program that sends the GNSS
   position on to other equipment.

To hide the full display, tap the blue arrow again.

## Settings Menu

![The AgIO settings menu](./img/agio-menu.png)

1. **Advanced Settings** – Start AgIO minimized, pop up AgIO when there's a
   warning, and start GPS_Out automatically.
2. **Profiles** – Create, open and save AgIO profiles. A profile stores all AgIO
   settings, including the RTK settings.
3. **Log Viewer** – Shows the AgIO event log.
4. **UDP Monitor** – View UDP packets sent and received by AgIO, including [PGNs](/glossary/#pgn),
   NTRIP, and NMEA strings. See [UDP Monitor](/software/agio-orientation/monitors/#udp-monitor).
5. **Serial Monitor** – Connect to any serial port and monitor its activity.
   See [Serial Monitor](/software/agio-orientation/monitors/#serial-monitor).
6. **AgDiag** – Starts AgDiag, a separate diagnostics program.
7. **Module Sim** – Starts ModSim, a separate program that simulates the
   modules.
8. **Linux Users** – Opens the dialog for switching UDP on and changing the
   loopback address. Only change the loopback address if you are using Linux or
   understand the implications.
9. **Device Manager** – Opens the Windows Device Manager.
10. **ISOBUS** – Settings for ISOBUS implement control: the CAN bus adapter and
    channel. This needs the separate
    [AOG-TaskController](https://github.com/GwnDaan/AOG-TaskController).

## RTCM Menu

![The AgIO RTCM menu](./img/agio-menu-ntrip.png)

1. **NTRIP** – Corrections from the internet: caster address, mount, username,
   and password. See [NTRIP](/software/agio-orientation/rtk-corrections/#ntrip).
2. **Radio (Not XBee)** – Corrections from a radio modem. See
   [Radio](/software/agio-orientation/rtk-corrections/#radio).
3. **Serial Port** – Corrections arriving on a serial port, e.g. from a phone
   over USB or an external radio with a serial output. See
   [Serial Port](/software/agio-orientation/rtk-corrections/#serial-port).

Only one of them can be on at a time.
