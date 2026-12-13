---
title: 'Steering via Danfoss valve'
description: "Steering with the tractor's Danfoss integrated autosteer valve: how to identify it, the chip and jumpers the board needs, how the valve is controlled, and how to wire it."
sidebar:
  label: 'Danfoss valve'
  order: 2
---

The Danfoss valve was the original integrated autosteer valve. Deere, AGCO, CNH
and others have used it. It was the easiest way for a tractor manufacturer to
add an autosteer valve: the valve is built right into the steering motor, so no
extra plumbing is needed.

## Identify a Danfoss valve

![A valve block with an electrical connector, mounted next to the step of a red tractor](./img/danfoss-photo-1.png)

![A Danfoss steering unit, with the electronics module and its connector on top](./img/danfoss-photo-2.png)

## What you need

- A tractor with a Danfoss valve
- The TC4427 chip on the board
- The jumpers on the board set for Danfoss (see
  [Set up the board](#set-up-the-board))

You don't need a Cytron motor driver.

:::note[Ordering the board from JLCPCB]
JLCPCB fits the TC4427 chip to version 4 builds if it's in stock when you
order.
:::

## How the valve is controlled

The valve doesn't get the usual left and right [PWM](/glossary/#pwm) signals on
separate channels. Instead, the right channel energises (unlocks) the valve, and
the left channel sends a varying PWM signal:

- 50% is straight ahead.
- About 15–25% is full left.
- About 75–85% is full right.

This scheme is part of the safety system: it keeps shorts and similar faults
from moving the steering by accident.

In short: the left output steers both left and right.

## Set up the board

The TC4427 chip (U14) and the Danfoss jumpers on the board:

![The board layout with the TC4427 chip marked in red and the two Danfoss jumpers marked in orange: Danfoss Us near the top, and Danfoss below the chip](./img/danfoss-pcb.png)

![The two Danfoss jumpers circled in red on an assembled board, next to the TC4427 chip](./img/danfoss-pcb-jumper.png)

The schematic of this part of the board:

![The schematic of the Danfoss part of the board: the LEFT output, the Danfoss Us jumper (H22), the LOCK output with its jumper (H21) and the TC4427 driver (U14)](./img/danfoss-schematic.png)

## Wire the valve

The original Danfoss solution was a 3-wire installation. Ground must be
connected too. Drive the lock from the board, not through a relay.

Sample pinout for PVEA, PVEH and PVES valves:

| Connector     | Pin 1 | Pin 2 | Pin 3  | Pin 4  |
| ------------- | ----- | ----- | ------ | ------ |
| 4-pin AMP     | Us    | Udc   | Ground | Error  |
| 4-pin Deutsch | Us    | Error | Ground | Udc    |
| 4-pin DIN     | Udc   | Us    | Error  | Ground |

:::caution
Always check the pinout of your own valve module.
:::

The AMP version in detail:

![The table and drawing for the standard PVE with AMP connector: pin 1 Us, pin 2 Udc, pin 3 ground, pin 4 error. On PVEM the error pin isn't used. The ground pins are connected internally](./img/danfoss-pinout.png)

A 4-pin connector for the Danfoss valve is on the
[Connectors](/hardware/components/connectors/#4-pin) page.
