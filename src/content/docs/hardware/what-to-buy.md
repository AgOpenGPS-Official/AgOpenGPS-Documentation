---
title: 'What to buy'
description: 'The hardware you need for guidance, autosteer and RTK corrections.'
sidebar:
  order: 0
---

This page lists the hardware you need for each feature. Make the
[decisions in Getting started](/getting-started/#decisions-to-make-before-you-buy)
first, and read the pages linked here before you buy anything expensive.

## Guidance

- A [Windows tablet](/hardware/components/tablet/)
- A [GNSS receiver](/hardware/components/gnss-receivers/),
  such as a ZED-F9P, with an
  [antenna](/hardware/components/choosing-an-antenna/) and cable

If all you want is guidance (AgOpenGPS shows where to steer and you steer by
hand), that's all: plug the receiver into the tablet.

## Autosteer

On top of the guidance hardware:

- An [all-in-one board](/hardware/boards/all-in-one-boards/) (the current
  version is v4.5), with the headers, connectors and enclosure listed in
  [Parts for the board](/hardware/boards/all-in-one-boards/other-pieces/)
- A wiring harness from the board to the sensors and the steering actuator (see
  [Ampseal wiring harness](/hardware/boards/all-in-one-boards/ampseal-wiring-harness/))
- A [Teensy 4.1](/hardware/components/teensy-4-1/), the 'brain' of the
  board
- A [wheel angle sensor](/hardware/components/wheel-angle-sensor/) (not needed
  for steering over CAN bus)
- A [steering actuator](/hardware/steering-options/), such as a Keya motor kit,
  a DIY motor or a hydraulic valve. Some steering options, such as steering
  through the tractor's CAN bus, need different parts; see their pages.
- A [Cytron motor driver](/hardware/components/cytron-motor-driver/) to
  power the steering actuator, for the steering options that need one (see
  [Steering options](/hardware/steering-options/#which-option-suits-your-tractor))
- An [IMU](/hardware/components/imu-inertial-measurement-unit/) if you use
  a single antenna. With two antennas, you need a second receiver and antenna
  (or a dual-antenna receiver such as the UM982) instead.
- A steer switch to engage and disengage autosteer (optional but recommended;
  see
  [Ampseal wiring harness](/hardware/boards/all-in-one-boards/ampseal-wiring-harness/#main-switch))

## Section control and rate control

These need extra boards on the implement side. See
[Implement boards](/hardware/boards/implement-boards/).

## RTK corrections

RTK corrections take the receiver's accuracy down to a few centimetres. You can
either:

- Use an existing correction source, at no extra hardware cost: a government
  network, a free community network such as RTK2go or Centipede, or a commercial
  service.
  See [RTK setup](/software/setup/rtk/).
- [Build your own RTK base station](https://github.com/lansalot/FreeRTK/blob/main/README.md).

## Before you order

Read [Suppliers and scammers](/hardware/suppliers-and-scammers/). If anything is
unclear, ask on the [forum](https://discourse.agopengps.com) or in the
[Telegram group](https://t.me/AgOpenGPSInternational) before you buy.
