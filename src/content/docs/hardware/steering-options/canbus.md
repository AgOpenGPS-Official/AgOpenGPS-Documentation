---
title: 'Steering over CAN bus'
description: "Steering a steer-ready tractor over its CAN bus: the CAN transceivers and Tony's CANBUS board, notes for Case/New Holland, Massey Ferguson, Fendt, Challenger, Claas and Valtra, and what it takes to engage."
sidebar:
  label: 'CAN bus'
  order: 1
---

On a steer-ready tractor, AgOpenGPS can steer through the tractor's own CAN bus.
The Teensy talks to the steering valve over the bus, and in some cases reads the
engage button from it.

## Learn about CAN bus

- [CANBUS for beginners](https://discourse.agopengps.com/t/canbus-for-beginners-super-simple/3814/884):
  CommonRail's guide on how to investigate the CAN bus of your tractor. Give it
  a good read.
- [How to sniff the CAN bus](https://youtu.be/O01Fy4dBw6s): a video on finding
  joystick codes and other messages.
- [CANBUS category on the forum](https://discourse.agopengps.com/c/hardware/canbus/33)
- [Steering an MF 6718S over CANBUS](https://discourse.agopengps.com/t/steering-a-22-mf-6718s-over-canbus/11955):
  a success story with the AIO board.

## Hardware

### CAN transceivers on the AIO board

The Teensy has three CAN controllers built in, but you still need transceivers.
The AIO 2.4 board has space for two transceivers, and the 4.x boards have space
for one. The part you need is the
[MCP2562](https://www.mouser.co.uk/ProductDetail/579-MCP2562T-E-SN).

These are tiny. You'll most likely solder them on here:

![PCB layout with two footprints for the CAN transceivers marked in red](./img/canbus-receivers-pcb.png)

### Tony's CANBUS board

CommonRail's [AOG_CAN_Teensy4.1](https://github.com/MechanicTony/AOG_CAN_Teensy4.1)
repository has the code you need for Tony's board. It also explains how to learn
about CAN bus and control your machine with it.

The board has three CAN channels:

| Channel | Bus                    | Used for                                                                 |
| ------- | ---------------------- | ------------------------------------------------------------------------ |
| CAN1    | Tractor bus or armrest | The engage message (button), when it's on a different bus from the valve |
| CAN2    | ISOBUS                 | Not really in use. You can put the NMEA 2000 position on it              |
| CAN3    | V-Bus (valve bus)      | Talking to the valve: read the angle, send the desired angle             |

Once you've assembled and flashed the board, set it up through its service menu
over serial, with the Arduino IDE or a similar tool. Usually:

1. Set **P** for Panda mode at 460k (just like the AIO board).
2. Select the brand the board should emulate.

## Machines

The generic CAN connector is a 9-pin diagnostic connector with this pinout:

![The pinout of the 9-pin SAE J1939 diagnostic connector: A ground, B unswitched power, C tractor bus CAN-H, D tractor bus CAN-L, E to G not specified, H implement bus CAN-H, J implement bus CAN-L](./img/can-connector-pinout.png)

### Case / New Holland

Turn on the necessary settings in the [HH menu](/hardware/files/NH_H3_Config.pdf).
There's also a CH3 setting, which must be **NO**, or you'll get errors.

You may need to
[calibrate the wheel angle sensor](/hardware/files/NH_Steering_Cal.pdf) as well.

Find the pins for the bus: they vary from tractor to tractor. Use a CAN sniffer
and the source code (`CAN_ALL_Brands`) to check that you see the right messages.
Their content doesn't matter, only the message header. For example:

```
0x0CACAA08, EXT); //CaseIH Curve Data & Valve State Message
```

### Massey Ferguson

Where the steering bus is:

![A compartment in a Massey Ferguson with two round connectors: the left one has a green and a yellow wire connected, the right one is capped](./img/can-massey-ferguson.png)

Some models also have a black 3-pin DT connector with a CAN terminator.

### Fendt

The V-Bus is for steering.

![The Fendt fuse box with the ISO-BUS, V-BUS, K-BUS and G-BUS connectors. Wires are connected to all but G-BUS](./img/can-fendt.png)

![A CAN board with a Teensy, three CAN transceivers and CAN1 to CAN3 terminals, with twisted pairs of wires connected](./img/can-fendt2.png)

### Tracked Challengers

The wheel angle sensor can't be sniffed. Connect to the 4-pin DT connector
behind the right cover. There's no engage button by default, so wire one to the
CAN board.

To engage: put it in gear, let it drive slowly, move the steering wheel a bit,
then engage from the tablet.

### Claas

You can only steer it if you break the factory Quicksteer. You'll have to modify
the wiring harness. The connectors you need are hard to get, but there's a
similar connector that fits if you break or grind off its positioning tabs.

Connectors for the CAN bus (buy these in pairs):

- 16-pin: 2-963217-1 + 2-964449-1
- 6-pin: 5-967241-1 + 2-962349-1

Take the two CAN circuits (tractor to CAN1, steering to CAN3) and 12 V from the
6-pin connector. Then change the PVED valve settings with the Teensy's serial
service tool.

### Valtra

It has a button to engage, but it never worked, so it's easier to add your own.
Otherwise, it's the same as for the others: find the pins with the right CAN
message, add your controller, and off you go.

## Engage the steering

Make sure that:

- The tractor is in gear and driving.
- You're not riding the clutch.
- The steering wheel moved in the last 30 seconds or so.
- The operator is in the seat. A faulty seat switch can also cause trouble.
- The speed is right. Sometimes you need to drive forward at more than 1.5 km/h
  and less than 25 km/h. Sometimes you can engage even in reverse.
- On Case, New Holland and CNH tractors, you've turned the main switch
  off and on again since you started the tractor. They need this every time.
- The road lockout or hydraulic lockout switch isn't on.
- Quicksteer, SpeedSteer or similar, if present, works.

Sometimes it also helps to set **External Enable** to **None** (see
[Auto Steer](/software/agopengps-orientation/auto-steer/#config)) and engage
from the tablet. You can sort out the physical button later.
