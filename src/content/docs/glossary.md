---
title: Glossary
description: What the abbreviations in the AgOpenGPS documentation stand for, and explanations of technical terms used throughout the Hardware and Software sections.
---

This page lists the [abbreviations](#abbreviations) used in this documentation.
Below them, it explains technical [terms](#terms) that come up throughout the
Hardware and Software sections.

## Abbreviations

| Abbreviation  | Stands for                                                                      |
| ------------- | ------------------------------------------------------------------------------- |
| AiO           | All-in-one (board)                                                              |
| AOG           | AgOpenGPS                                                                       |
| BOM           | Bill of materials                                                               |
| CAN           | Controller area network                                                         |
| COM port      | Communication port (a serial port in Windows)                                   |
| DGPS          | Differential GPS                                                                |
| GGA           | An NMEA sentence with the position and fix quality                              |
| GND           | Ground (electrical)                                                             |
| GNSS          | Global navigation satellite system (GPS, Galileo, GLONASS, BeiDou and others)   |
| GPS           | Global Positioning System (the US system, often used for GNSS in general)       |
| IDE           | Integrated development environment (a program for writing and uploading code)   |
| IMU           | Inertial measurement unit                                                       |
| IP            | Internet Protocol                                                               |
| ISOBUS        | ISO 11783, the standard for communication between tractor and implement         |
| KML           | Keyhole Markup Language (the Google Earth file format)                          |
| LS            | Load sensing (hydraulic system)                                                 |
| NC            | Normally closed (switches); not connected (pinout tables)                       |
| [NMEA](#nmea) | National Marine Electronics Association                                         |
| NO            | Normally open (switches)                                                        |
| NTRIP         | Networked Transport of RTCM via Internet Protocol                               |
| OC            | Open center (hydraulic system)                                                  |
| PCB           | Printed circuit board                                                           |
| [PGN](#pgn)   | Parameter group number                                                          |
| PWM           | Pulse-width modulation                                                          |
| RTCM          | Radio Technical Commission for Maritime Services (a format for correction data) |
| RTK           | Real-time kinematic                                                             |
| STL           | A 3D model file format used for 3D printing                                     |
| TCP           | Transmission Control Protocol                                                   |
| UDP           | User Datagram Protocol                                                          |
| VTG           | An NMEA sentence with the speed and direction of travel                         |
| WAS           | Wheel angle sensor                                                              |

## Terms

### Baud rate

**The speed of a serial connection.** You set it wherever a GNSS receiver or a
radio modem is connected over a serial port or USB cable. Both ends must use
the same baud rate, otherwise the data arrives as unreadable characters or not
at all. Modules connected over Ethernet don't have a baud rate.

_See also: [The USB connection drops](/troubleshooting/#the-usb-connection-drops),
[Serial Monitor](/software/agio-orientation/monitors/#serial-monitor)._

### Firmware

**The program that runs on a board or receiver, rather than on the tablet.**
Loading it onto the board is called flashing. The Teensy on your board needs
the AgOpenGPS firmware for that board, and the GNSS receiver needs its maker's
firmware and a configuration file.

_See also: [Configuring the Teensy](/hardware/boards/configuring-boards/configuring-the-teensy/),
[Configuring the F9P](/hardware/boards/configuring-boards/configuring-the-zed-f9p/)._

### Module

**A unit that does one job in an AgOpenGPS system and talks to AgIO.** The
steer module reads the wheel angle sensor and drives the steering, the machine
module switches sections, the hydraulic lift and tram lines, and the IMU module
measures heading and roll. One board can hold several modules: the all-in-one
board combines the steer module with the GNSS receiver.

On the hardware pages, "GPS module" or "GNSS module" means the GNSS receiver
board itself.

_See also: [Ethernet Setup](/software/setup/ethernet/)._

### NMEA

**The standard text format in which GNSS receivers send their data.** Each line
is a sentence with a short name that says what it holds, for example GGA for
the position and fix quality. Besides the standard sentences, AgIO also reads
AgOpenGPS's own PANDA and PAOGI, which add heading and roll, and some sentences
specific to certain receivers. Which sentences your receiver sends is set in
its configuration.

NMEA 2000, which comes up with CAN bus, is something different: a CAN bus
network for boats.

_See also: [Configuring the F9P](/hardware/boards/configuring-boards/configuring-the-zed-f9p/),
[Serial Monitor](/software/agio-orientation/monitors/#serial-monitor),
[UDP Monitor](/software/agio-orientation/monitors/#udp-monitor)._

### PGN

**The number that says what a message between AgIO and the modules is
about.** For example, PGN 254 (Steer Data) carries the speed and the steer
angle to the steer module. You only need PGNs if you build or debug your own
module. The
[PGN list](https://github.com/AgOpenGPS-Official/Boards/blob/main/PGN.md) in
the Boards repository describes every message.

_See also: [UDP Monitor](/software/agio-orientation/monitors/#udp-monitor)._

### PWM

**A way to control how much power a motor or valve gets, by switching it on and
off very quickly.** The longer it's on in each cycle, the more power gets
through. The steer module drives the steering motor or valve this way. In the
AgOpenGPS steering settings, PWM shows how hard the motor is driven, and you
set the most and the least power it gets.

_See also: [Auto Steer](/software/agopengps-orientation/auto-steer/#gain),
[Cytron motor driver](/hardware/other-components/cytron-motor-driver/)._
