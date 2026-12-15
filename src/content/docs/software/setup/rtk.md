---
title: 'RTK Setup'
description: 'Choose an RTK correction source and connect AgIO to it, so your GNSS receiver reaches centimetre accuracy.'
sidebar:
  order: 5
---

_Checked against AgIO 6.8.6._

On its own, a GNSS (global navigation satellite system, such as GPS) receiver
is accurate to about a metre: fine for guidance on wide implements, not good
enough for autosteer. With RTK (real-time kinematic) corrections it gets down to
a couple of centimetres. This page helps you choose a correction source and set
up AgIO to pass the corrections on to your receiver.

## How RTK works

RTK uses a base station: a GNSS receiver at a fixed, precisely known position
near you. It sees the same satellites as the receiver on your tractor, so it
can measure the errors the signals pick up on their way through the atmosphere
and send out corrections. Your receiver applies them and works out its own
position to within a couple of centimetres.

The corrections are sent in RTCM, a standard format for correction data. They
usually come over the internet through NTRIP (Networked Transport of RTCM via
Internet Protocol), the standard way to stream corrections. An NTRIP
**caster** is a server that collects the data of many base stations. Each base
station on a caster is a **mount point** (or mount).

![Diagram of how RTK corrections reach the GNSS receiver. The GNSS satellites are seen by both the base station at its fixed position and the GNSS receiver on the tractor. The base station sends its corrections, in RTCM format, to an NTRIP caster on the internet. In the tractor, the GNSS receiver sends its position to AgIO on the Windows tablet. AgIO receives the corrections from the caster, passes them on to the GNSS receiver and optionally sends the tractor's position (GGA) back to the caster.](/diagrams/rtk-corrections.drawio.svg)

## Choose a correction source

A correction source gives you the data of a base station near you, usually
through an NTRIP caster. Network services may combine several base stations or
calculate a virtual one at your position. You need one of these:

- **A government or state network.** Many countries and regions run one, some
  of them free for farmers. Ask other farmers, your dealer or on the
  [forum](https://discourse.agopengps.com) what is available where you are.
- **A free community caster**, such as [RTK2go](http://rtk2go.com) or
  [Centipede](https://docs.centipede.fr/). Volunteers share their base stations
  there. Coverage depends on whether somebody runs a base near you.
- **A commercial service.** A paid subscription to a network of base stations.
- **Your own base station.** A second receiver at a fixed point on your farm,
  which you can also share with your neighbours through a community caster. See
  [FreeRTK](https://github.com/lansalot/FreeRTK/blob/main/README.md). To keep
  it private instead, use a hosted caster such as
  [RoboGNSS](https://robognss.com), which is free for one base and two rovers.

Whichever you choose, the base station should be close to your fields. The
further away it is, the longer the receiver takes to get a fix and the less
accurate the position.

Most sources reach you over the internet, so the tablet needs a mobile data
connection in the field. If there's no mobile coverage, corrections can come
from a radio instead (see [Corrections from a radio or serial port](#corrections-from-a-radio-or-serial-port)).

## Connect AgIO to an NTRIP caster

Before you start, get these from your correction source:

- the caster address (a domain name without `http://`, or an IP address) and
  its port (a number, usually 2101)
- a username and password, if the caster needs them (some free casters use
  your email address as the username)
- which mount point to use, if your correction source tells you (otherwise
  you pick one from the caster's list in step 6)
- whether the caster needs your position (see step 8)

You then enter these values in AgIO's NTRIP dialog, as described in the steps
below. The numbers in the screenshots are the step numbers.

1. In AgIO, tap **RTCM** and choose **NTRIP**.
2. If the **NTRIP On** button at the bottom is red, tap it so it turns green.
   AgIO restarts to switch NTRIP on; then open the dialog again as in step 1.
   While NTRIP is off, you can't change anything on the tabs.

   ![The Source tab of the NTRIP Client Settings, with the fields for steps 2 to 6 marked](./img/agio-ntrip-source.png)

3. On the **Source** tab, enter the caster address under **Enter Broadcaster URL
   or IP** and tap **Verify URL or IP**. AgIO shows the IP address it found.
4. Enter the port under **Caster Port**.
5. If the caster needs them, enter your **Username** and **Password**.
6. Tap **Get Source Table** and pick your mount point from the list. AgIO shows
   how far each base station is from your current position, in kilometres.
   Select a mount point and tap the green check mark.

   ![The Source Data list of mount points, with the Distance column marked](./img/agio-ntrip-source-table.png)

7. On the **Position** tab, choose how the corrections get to your receiver
   under **Send To GPS Using**:
   - **UDP**, for a board connected over
     [Ethernet](/software/setup/ethernet/), such as the all-in-one board. The
     port is normally 2233.
   - **Serial**, for a receiver plugged into the tablet over USB.

   Switch off the one you don't use.

   ![The Position tab of the NTRIP Client Settings, with the fields for steps 7 to 10 marked](./img/agio-ntrip-position.png)

8. Set the **GGA Interval**. Many casters, and all network services that
   calculate a virtual base station for you, need to know roughly where you
   are: AgIO then sends your position (a GGA sentence, a standard NMEA
   message) at this interval. Leave the default of 10 seconds unless your
   correction source asks for something else. If your caster doesn't need your
   position, set the interval to 0 and skip the next step.
9. Choose which position AgIO sends: **Use GPS Fix** sends the receiver's
   position; with **Use Manual Fix**, AgIO sends the position you enter under
   **Manual Fix** instead.
10. Tap the green check mark to save. If you changed how the corrections are
    sent in step 7, AgIO restarts.

## Check that it works

**In AgIO**, the RTK area at the top left of the
[main display](/software/agio-orientation/#main-display) shows:

- **Authorizing** while AgIO logs in to the caster
- **Listening** once corrections arrive, with the amount of data received
  counting up
- **Send GGA** for a moment each time AgIO sends your position
- **Waiting** if no data has arrived for more than about 10 seconds

![The AgIO main window with the RTK area marked: 24 kb received, the status Listening and the timer](./img/agio-ntrip-listening.png)

If AgIO can't connect within about half a minute, it shows **Not Connecting To
Caster** and tries again. The button below the status counts down to the next
attempt.

**In AgOpenGPS**, the fix quality at the top left of the main screen shows what
the receiver does with the corrections, followed by the **Age** of the
correction data in seconds:

| Fix quality    | Meaning                                                                    |
| -------------- | -------------------------------------------------------------------------- |
| **RTK fix**    | Full RTK accuracy. This is what you need for autosteer.                    |
| **RTK Float**  | Corrections arrive, but the receiver hasn't solved its position fully yet. |
| **DGPS**       | Corrections are used, but only to improve the position a little.           |
| **GPS single** | No corrections are being used.                                             |

After a start, the receiver first shows RTK Float and then, once it has solved
its position, RTK fix. To be warned when the fix is lost while you work, switch
on the [RTK Fix Alarm](/software/agopengps-orientation/configuration/).

## If it doesn't work

- **Not Connecting To Caster:** check the caster address and port, and that the
  tablet has internet access. **Verify URL or IP** must find an IP address.
- **Authorizing, but never Listening:** check the username, password and mount
  point. Pick the mount point from the source table rather than typing it.
- **Waiting:** the caster accepted you but sends nothing. Check that the mount
  point is online in the source table and, if the caster needs your position,
  that the GGA interval isn't 0 and the receiver has a position.
- **Data arrives, but AgOpenGPS stays at GPS single:** the corrections don't
  reach the receiver. Check that AgIO sends them the right way (step 7): UDP
  with the right port, or serial. If you use UDP, unplug any USB connection to
  the receiver.
- **RTK Float that never gets to RTK fix:** the base station may be too far
  away, or the antenna may not have a clear view of the sky. Try a closer
  mount point and move away from buildings and trees.

## Corrections from a radio or serial port

Without mobile coverage, corrections can come from a radio link, for example
from your own base station.

### A radio modem connected to the tablet

1. In AgIO, tap **RTCM** and choose **Radio (Not XBee)**.
2. Choose the **Port** and **Baud** of the radio modem and connect with the plug
   button.
3. Add your channel with the buttons on the right and select it. The arrow at
   the top right sends its frequency to the radio modem.
4. Switch **Radio** on and tap the green check mark. AgIO doesn't accept this
   without a selected channel.

All settings are described under [Radio](/software/agio-orientation/rtk-corrections/#radio).

### Corrections arriving on a serial port

1. In AgIO, tap **RTCM** and choose **Serial Port**.
2. Choose the **Port** and **Baud** the corrections arrive on, for example from
   a radio with a serial output, and connect with the plug button.
3. Under **Send NTRIP To GPS Using**, choose how AgIO passes the corrections on
   to the receiver: serial, or UDP with its port.
4. Switch **Serial Pass On** and tap the green check mark. AgIO restarts.

All settings are described under
[Serial Port](/software/agio-orientation/rtk-corrections/#serial-port).

### Good to know

Only one source can be on at a time: switching on the radio or the serial port
switches NTRIP from the internet off. For a radio, AgIO shows **Listening**;
for a serial port, **RTCM Serial**.

A radio connected directly to the GNSS receiver doesn't go through AgIO at all.
