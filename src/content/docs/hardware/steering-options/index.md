---
title: 'Steering options'
description: 'The ways AgOpenGPS can steer your tractor (CAN bus, Keya motor, DIY motor, hydraulic valve or Danfoss valve), and which one suits yours.'
sidebar:
  order: 2
childList: true
---

AgOpenGPS can steer your tractor in several ways. Which one suits you depends
mostly on whether the tractor is steer-ready, that is, it came with or was
prepared for factory autosteer, and if so, what kind of steering it has.

## Which option suits your tractor

### Your tractor is steer-ready

| Option                                                     | How it steers                                                           | Cytron motor driver |
| ---------------------------------------------------------- | ----------------------------------------------------------------------- | ------------------- |
| [CAN bus](/hardware/steering-options/canbus/)              | Over the tractor's CAN bus                                              | Not needed          |
| [Danfoss valve](/hardware/steering-options/danfoss-valve/) | Through the tractor's Danfoss integrated autosteer valve                | Not needed          |
| Factory PWM valve (no page yet)                            | A factory valve with separate left and right PWM inputs (not a Danfoss) | Needed              |

### Your tractor isn't steer-ready

| Option                                                         | How it steers                                    | Cytron motor driver |
| -------------------------------------------------------------- | ------------------------------------------------ | ------------------- |
| [Keya motor](/hardware/steering-options/keya-motor/)           | A bolt-on motorised steering wheel               | Not needed          |
| [DIY motor](/hardware/steering-options/diy-motor/)             | Your own electric motor turns the steering wheel | Needed              |
| [Hydraulic valve](/hardware/steering-options/hydraulic-valve/) | Your own valve block in the steering hydraulics  | Needed              |

## What you need

Apart from the steering itself, the options use the parts listed in
[What to buy](/hardware/what-to-buy/). All options except CAN bus also need a
[wheel angle sensor](/hardware/components/wheel-angle-sensor/), or you use the
one on the tractor.

What each option needs on top:

- **CAN bus:** a CAN transceiver (MCP2562) soldered onto the all-in-one board,
  or Tony's CANBUS board instead of the all-in-one board. Tony's board is a
  self-assembly board ([build files](https://github.com/AgOpenGPS-Official/Boards/tree/main/CANBUS/PCB));
  a micro F9P is recommended for it.
- **Danfoss valve:** the TC4227 chip on the all-in-one board (JLCPCB only
  fits it if it's in stock when you order) and jumpers set on the board.
- **Factory PWM valve:** a
  [Cytron motor driver](/hardware/components/cytron-motor-driver/).
- **Keya motor:** a modified firmware (AOG-Configomatic has it) and its own
  12 V supply with an off switch, not powered through the board.
- **DIY motor:** the motor, a mount, a Cytron motor driver, and a 12–24 V
  step-up converter for a 24 V motor.
- **Hydraulic valve:** an OC or LS valve block to match your steering unit, a
  pressure or turn sensor, a Cytron motor driver, and preferably a relay for the
  lock output.

The detail pages explain each of these.
