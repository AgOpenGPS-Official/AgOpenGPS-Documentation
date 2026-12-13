---
title: 'Steering with hydraulic valve'
description: 'Steering with an add-on hydraulic valve block: choosing an open-centre or load-sensing valve for your tractor, wiring, the turn sensor (count or pressure type), and starting settings.'
sidebar:
  label: 'Hydraulic valve'
  order: 5
---

With a hydraulic valve block, AgOpenGPS steers through the tractor's steering
hydraulics instead of turning the steering wheel with a motor. This works if
your tractor's hydraulic system is compatible. You still need the Cytron MD13S:
it moves the valves instead of a motor.

## Choose a valve

There are a few kinds of valves, depending on the Orbitrol (steering unit) on
your tractor. Count its hoses:

- **4 hoses:** you need an open-centre (OC) valve. It's connected between the
  pump and steering lines.
- **5 hoses:** it's a load-sensing (LS) system. You need an LS valve with a
  "Tee" connection. It's connected in parallel to the P and T lines, and
  between the LS and steering lines.

:::caution[Some tractors need special valves]
For example:

- Fendt (static)
- [John Deere 4XXX](https://discourse.agopengps.com/t/hydraulic-valve-assemblies-for-every-tractor-for-every-type-of-hydraulic-system/8011/586?u=bgunics)
- Case Quadtrac (90 L)

Double check these.
:::

The valve flow depends on the size of the tractor: a 150–200 hp tractor will
likely need 60 litres. The
[hydraulic valve thread on the forum](https://discourse.agopengps.com/t/hydraulic-valve-assemblies-for-every-tractor-for-every-type-of-hydraulic-system/8011)
might have tips. If you're unsure, add a note about your tractor to the order.

:::note[Where to buy]
[Navisklep.pl](https://navisklep.pl/en/k/hydraulic-blocks-hydraulic-valves/)
sells hydraulic blocks and valves.
:::

## The valve block

![The valve block with its connections labelled: steer valves to the board's LEFT + GND and RIGHT + GND, lock valves to 2× LOCK + GND through a relay, the remote or count sensor to Pres/Rem, and the pressure adjuster (turn in to lower)](./img/steer-hydraulic-block.png)

### OC valve

![The hydraulic schematic of the OC valve block, with the logic valve (2), the relief valve (1), the steering cylinder and the block's ports](./img/steer-oc-valve-drawing.png)

How it works
([credit goes to CommonRail](https://discourse.agopengps.com/t/hydraulic-valve-assemblies-for-every-tractor-for-every-type-of-hydraulic-system/8011/578?u=bgunics)):

- **Valve 2** is a logic valve. It makes a small LS closed-centre system inside
  the valve block for the autosteer. It keeps the P line a few bar higher than
  the internal LS line, which means a few bar higher than what's needed to turn
  the wheels at the moment.
- **Valve 1** is a relief valve. It limits the maximum pressure for the
  steering. When it trips, the LS line can't go any higher, and valve 2 lets the
  oil out of the T port.
- **The pressure sensor** is connected to the T line of the valve block. This
  line is connected to the P port of the Orbitrol, and because it's open centre,
  the oil flows freely to the tank. When you turn the steering wheel, the
  pressure in this line rises, because oil is needed to turn the wheels. The
  Orbitrol's steering lines are blocked, so the pressure rises quickly, and the
  sensor trips to tell autosteer to stop steering.

### LS valve

![The hydraulic schematic of the LS valve block, with the steering cylinder, the tank line, the pressure line to the Orbitrol and the LS line to the Orbitrol](./img/steer-ls-valve-drawing.png)

### Special valve for Fendt

![Two valve blocks side by side: a dynamic one, and a static one for Fendt](./img/steer-valve-fendt.png)

## Wire the valve

![Wiring diagram from the board's Ampseal connector to the valve block, with a relay and a Schottky diode](./img/hydraulic-block-electrical-connection.png)

In theory, the FET on the board can handle the power to lock the valve. In
practice, we've seen smoke in some cases. Best practice is to add a relay,
controlled by the Lock pin.

## Connect the turn sensor

The turn sensor tells autosteer to stop when you turn the steering wheel by
hand. There are two kinds.

### Count type

The sensor with 2 pins is connected between ground and the Pres/Rem connection.
The sensor is a SUCO 166 416 0 31 063 NC.

![The count type sensor, with its spade connector](./img/2pin-count-check-valve.png)

Set the jumper on the board to **Remote**:

![The jumper on the board set to Remote](./img/count-check-valve-jumper.png)

In AgOpenGPS, choose **Turn Sensor** with the value 1 (it only clicks once).

![The turn sensor settings in AgOpenGPS, with the Turn Sensor, Pressure Turn Sensor and Current Turn Sensor buttons](./img/agopengps-turn-sensor.png)

### Pressure type

The sensor with 3 pins has a 3-pin AMP Superseal 1.5 connector and needs 5 V
from the board (you can use the WAS 5 V).

The sensor is: 0606-25209-B-007 Pressure Transmitter 0 bar - 250 bar 0.5-4.5V
Ratiometric NPT1/4 AMPSuperseal 1.5 17-4PH Stainless Steel Cell

![The pressure type sensor, with its purple connector housing](./img/3pin-pressure-check-valve.png)

| Pin | Connect to |
| --- | ---------- |
| 1   | Signal     |
| 2   | Ground     |
| 3   | 5 V        |

![The pinout of the AMP Superseal 1.5 connector: pin 1 signal out, pin 2 ground, pin 3 supply](./img/amp-superseal-pinout.png)

Set the jumper on the board to **Pressure**.

In AgOpenGPS, choose **Pressure Turn Sensor** and set the value for your sensor. About
10% is the same as 0 bar.

The [Auto Steer](/software/agopengps-orientation/auto-steer/#sensors) page
explains the sensor settings in AgOpenGPS.

## Install the valve

### OC valve

![The connections of the OC valve block: lines to the Orbitrol's P, L/R and R/L ports, to the steering cylinder and to the pump](./img/oc-valve-installation.png)

### LS valve

![A tractor's steering system diagram, with the hoses from the valve block to the Orbitrol](./img/ls-valve-installation-1.png)

![The connections between the valve block and the Orbitrol, with T fittings in the T and P lines](./img/ls-valve-installation-2.png)

![A valve block installed on a tractor, with its hoses connected](./img/ls-valve-installation-3.png)

### Installation example

Marek has a great [set of pictures](https://photos.app.goo.gl/pQFi3ziAcnyhWgAR8)
of an installation on a Massey 5445.

## Plugs

If you have the two-pin plug for the left and right solenoids, you can connect
them with these: TE part 718-6867
([RS Components](https://uk.rs-online.com/web/p/automotive-connectors/7186867)).

![The TE 718-6867 two-pin plug](./img/plug-te-718-6867.png)

If you want to use 3-pin plugs with a built-in Schottky diode for the lock
valves, use these: Molex part S28200TC310R
([Kempston Controls](https://www.kempstoncontrols.co.uk/S28200TC310R/Molex/sku/457859)).

![The Molex S28200TC310R valve plug, with a clear housing and an LED](./img/plug-molex-s28200tc310r.png)

## Starting settings

Start with these values on the **Gain** tab (see
[Auto Steer](/software/agopengps-orientation/auto-steer/#gain)):

- **Proportional Gain:** depends on the size of the piston. 15 for small
  tractors, 40 for big ones.
- **Max Limit:** depends on the size of the piston, 100–180.
- **Minimum to Move:** 38–40.
