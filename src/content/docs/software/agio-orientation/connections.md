---
title: 'Connections'
description: "The AgIO dialogs for the network adapters and the modules' subnet, and for GNSS receivers and modules on serial ports."
sidebar:
  order: 1
---

_Screenshots from AgIO 6.8.6._

## Ethernet (UDP) Setup Dialog

![The Ethernet Configuration dialog, with numbered areas](./img/agio-ethernet-setup.png)

This dialog allows you to configure network adapters and subnets:

1. **Hostname** – The unique name for your computer on the network.
2. **Network Adapters List** – Shows all network adapters, their IP addresses,
   names/types, and packet statistics.
3. **Adapter Filter** – Filter to show only connected adapters ('Up') or all
   adapters ('Up + Down').
4. **Module Scan** – Lists the modules that answered, with their IP addresses
   and connection status (green = connected).
5. **Module Subnet** – The subnet the modules reached the tablet on, as they
   report it in their answer to the scan. All devices must be on the same
   subnet. Tap **Auto Fill New Subnet** to copy it into the fields below.
6. **Enter New Subnet Address** – Enter a new subnet manually.
7. **Set Subnet** – Sets the subnet address for AgIO and sends it to modules.
   The indicators should turn green if successful.
8. **Current Subnet** – Shows the current subnet set in AgIO. If no network
   adapter of the computer is on this subnet, AgIO warns you with 'No Adapter
   For This Subnet'.
9. **Network Prop** – Opens the network connections in the Windows Control
   Panel.
10. **UDP Off** – Switches UDP off.
11. **UDP Monitor** – Opens the [UDP Monitor](/software/agio-orientation/monitors/#udp-monitor).

For a step-by-step guide, see [Ethernet Setup](/software/setup/ethernet/).

## Serial Connections

![The Connect GPS dialog for serial connections, with numbered areas](./img/agio-gps.png)

This section covers connecting serial devices:

1. **GPS** – Choose the serial COM port and [baud rate](/glossary/#baud-rate) of a serial GNSS receiver,
   then tap the green connect button.
2. **RTCM** – If the RTK corrections go to the receiver through a different
   port than the GPS data, connect that port here.
3. **Module Connections** – Connect the IMU, steer and machine modules here.
   Plug in one at a time to identify each, then connect.
4. **Connection Status** – Shows the port of each connection and the data it
   receives.
5. **Rescan Ports** – If you connect an additional USB COM port, tap here to add
   it to the list of available ports.
