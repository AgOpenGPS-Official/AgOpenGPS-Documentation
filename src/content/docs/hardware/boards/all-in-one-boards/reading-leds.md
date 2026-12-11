---
title: 'Reading LEDs'
description: 'What the LEDs on the board tell you about power, Ethernet, GNSS, RTK and steering.'
sidebar:
  order: 5
---

Reading LED indicators

![image](./img/reading-leds.png)

| Led      | Color | Description                                                                                         |
| -------- | ----- | --------------------------------------------------------------------------------------------------- |
| PWR/ETH  | RED   | Power On                                                                                            |
| PWR/ETH  | GREEN | Ethernet Active                                                                                     |
| GPS/RTK  | N/A   | GPS is not detected if present and blinks try [configure](/hardware/setup/configuring-the-zed-f9p/) |
| GPS/RTK  | RED   | GPS ON, NO RTK                                                                                      |
| GPS/RTK  | GREEN | GPS ON, RTK ON                                                                                      |
| AS / ACT | RED   | Steer Module connected and enabled; steer switch is off                                             |
| AS / ACT | GREEN | Steer connected and steer switch enabled it                                                         |
