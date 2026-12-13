---
title: 'Steering with Keya motor'
description: 'Ordering, choosing the adapter, mounting, wiring and loading the firmware for the Keya motorised steering wheel.'
sidebar:
  label: 'Keya motor'
  order: 3
---

The Keya motor is a motorised steering wheel. It replaces the tractor's
steering wheel and sits on an adapter that fits the steering shaft. AgOpenGPS
controls it over CAN bus, so you don't need a Cytron motor driver.

For a walkthrough of a whole installation, see the
[installation thread on the forum](https://discourse.agopengps.com/t/keya-canbus-motor-great-success-many-happy-etc/14174)
and this [video](https://youtu.be/ANboPyvSWBE).

## Order the motor

Order the motor from
[Keya's official shop on AliExpress](https://www.aliexpress.com/item/1005006800593966.html)
(the full kit with the gen 4e motor), or the
[kit with the dual-spoked wheel](https://www.aliexpress.com/item/1005005599675332.html).
Other sellers offer lookalike motors. These don't always work correctly, and
Keya can't help with them. Keya's own motors are known to work well, and Keya
supports them.

![The Keya kit: the three-spoked steering wheel with the motor, mounting brackets, a cable harness, a USB adapter with its cable, and screws](./img/keya-kit.png)

When you order, choose the adapter for your tractor (see
[Choose the adapter](#choose-the-adapter)).

For the details of the motor, see the
[Keya reference manual](https://github.com/AgOpenGPS-Official/Boards/files/15389407/Keya.KY170DD01005-08G.v2.4.pdf)
(KY170DD01005-08G). Keya makes several generations of the motor:

![Keya's table of motor types: the 2nd generation (KY170DD01005-08F), the 3rd generation (KY170DD01005-08G) and the motor with absolute encoder (KY170DD01005-08G-V1), with their work modes, control signals and encoders](./img/keya-auto-steer-motor-types.png)

:::note[In Europe]
[Navisklep.pl](https://navisklep.pl/k/keya-motor/) also sells Keya motors with
the three-spoked wheel.
:::

## Choose the adapter

The adapter connects the motor to the tractor's steering shaft. When you order,
say which adapter you need, and whether you need more than one. On AliExpress,
**View more** shows all adapter types.

Keya's chart lists which adapter fits which tractor, with the number of teeth
and the shaft size. The chart below might be out of date, so check the one on
the AliExpress page.

![Keya's chart of adapters for different tractors, with adapter model, tractor brands and models, number of teeth and adapter size](./img/keya-adapter-list.png)

:::caution
Always measure the diameter and count the splines of your steering shaft
yourself. This table is only a reference.
:::

Adapters that users have fitted:

| Type | Tractor                                                                                                          |
| ---- | ---------------------------------------------------------------------------------------------------------------- |
| A    | Case 5150<br>Case Puma 160<br>Deutz Agrofarm<br>John Deere 7x30, 6x30, 6300, 8300<br>Landini 6-115H<br>NH T5.120 |
| A+   | NH TS125a<br>NH T6/T7                                                                                            |
| D    | Deutz 5110 TTV<br>Fendt 718 SCR, Favorit 511C                                                                    |
| F    | Bateman, Sands, Knight sprayers                                                                                  |
| N    | Case MX110<br>Claas Axion<br>Fendt 936<br>Massey Ferguson 5413<br>Case Magnum 310 2013                           |
| NH40 | NH T5050                                                                                                         |
| T    | Kubota B3400                                                                                                     |

Spare parts on AliExpress:

- [Steering wheel without motor](https://www.aliexpress.com/item/1005006723020417.html)
- Adapters:
  [type A](https://www.aliexpress.com/item/1005006590788935.html),
  [type D](https://www.aliexpress.com/item/1005006590913968.html),
  [type F](https://www.aliexpress.com/item/1005006591675066.html),
  [type N](https://www.aliexpress.com/item/1005006591480010.html),
  [type NH40](https://www.aliexpress.com/item/1005006591353337.html)

## Mount the motor

To mark out the holes for the brackets, print the
[Keya template](/hardware/files/KeyaTemplate.pdf).

Keya's dimension drawing shows the motor's measurements:

![Keya's dimension drawing of the motor, with its measurements, motor parameters and connector pin table](./img/keya-dimensions.png)

## Wire the motor

Depending on the generation, the motor has a round 7-pin connector or, on the
4th generation, an 8-pin Deutsch connector (DT04-8P). Both use the same pin
numbers:

| Pin | Signal           | Connect to                                  |
| --- | ---------------- | ------------------------------------------- |
| 1   | Power +          | 12 V, through an off switch                 |
| 2   | Power −          | Ground of the same supply                   |
| 3   | RS232 TX         | —                                           |
| 4   | RS232 RX         | —                                           |
| 5   | Ground (0 V)     | —                                           |
| 6   | CAN-H            | Pin 16 of the AIO board's Ampseal connector |
| 7   | CAN-L            | Pin 17 of the AIO board's Ampseal connector |
| 8   | SET (8-pin only) | —                                           |

Don't power the motor through the board. Give it its own supply, with a big off
switch for safety.

### Round 7-pin connector

![The motor's round 7-pin connector, with the pin numbers](./img/keya-connector.png)

![Wiring diagram, looking at the pins of the Keya motor socket and of the AIO board's Ampseal socket: the 12 V supply's positive goes through an off switch to Keya pin 1 (upper left) and its negative to pin 2 (upper right). Keya pin 6 (CAN-H, lower left) goes to Ampseal pin 16, the leftmost pin of the bottom row, and pin 7 (CAN-L, lower right) to pin 17, next to it](./img/keya-wiring-7-pin.svg)

### 8-pin Deutsch connector

![Wiring diagram, looking at the pins of the Keya Deutsch DT04-8P connector and of the AIO board's Ampseal socket. The Deutsch connector has pins 5 to 8 in the top row and 4 to 1 in the bottom row. The 12 V supply's positive goes through an off switch to pin 1 (bottom right) and its negative to pin 2, next to it. Pin 6 (CAN-H, top row, second from left) goes to Ampseal pin 16, the leftmost pin of the bottom row, and pin 7 (CAN-L, next to it) to pin 17](./img/keya-wiring-deutsch.svg)

### Cables and connectors

On AliExpress:

- Cables: [7-pin](https://www.aliexpress.com/item/1005007135464376.html),
  [12-pin](https://www.aliexpress.com/item/1005007144678100.html)
- [Replacement connectors](https://www.aliexpress.com/item/1005002498869200.html)

## Load the firmware

The Keya motor needs a modified [firmware](/glossary/#firmware) on the Teensy:
[AOG-Keya-CANBUS.hex](https://github.com/lansalot/AgOpenGPS_Boards/blob/Keya/TeensyModules/V4.1/Firmware/AOG-Keya-CANBUS.hex).
It's easier to use AOG-Configomatic, which has Keya firmware in the **Keya**
folder of its firmware list. For both ways, see
[Configuring the Teensy](/hardware/setup/configuring-the-teensy/).
