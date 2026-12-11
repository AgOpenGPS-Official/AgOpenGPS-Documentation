---
title: 'Messages and debugging'
description: 'The messages between AgIO and the modules, for building or debugging your own modules.'
sidebar:
  order: 6
---

#### Message formats

[PGNs](/glossary/#pgn) are described here:
https://github.com/AgOpenGPS-Official/Boards/blob/main/PGN.md

Based on the PGNs one can create [modules](/glossary/#module) for the Steering, GPS, Machine, IMU,
etc.

There's a detailed guide on ethernet configuration
[here](/software/setup/ethernet/)

If you are debugging in Wireshark, there's a work-in-progress protocol decoder
available here:
https://github.com/lansalot/AgOpenGPS-Tools/tree/main/Network%20Analysis

![image](./img/wireshark-protocol-decoder.png)

Just download and save in your Wireshark plugins folder (not any subfolders, eg
4.0). Please report any issues either on that AgOpenGPS-Tools repo, or to
andyinv on the forums or Telegram.
