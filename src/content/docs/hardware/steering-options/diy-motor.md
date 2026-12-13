---
title: 'Steering with DIY motor'
description: 'Building your own steering wheel motor: motors that work (Phidgets, MFA, AliExpress), mounting ideas, wiring, and freewheeling mods.'
sidebar:
  label: 'DIY motor'
  order: 4
---

With a DIY motor, your own electric motor turns the steering wheel, driven by
the Cytron motor driver. You have two choices: a 24 V or a 12 V motor.

## Choose a motor

### Phidgets 24 V motor

If you choose a steering wheel motor, the Phidgets is the one to
buy. There are alternatives, but PotatoFarmer has made an excellent 3D-printed
holder that fits it nicely (see [Mount the motor](#mount-the-motor)).

Specs: 24 V, 4.25:1 gearbox, 588 RPM rated speed, 5.1 kg·cm torque
([product page](https://www.phidgets.com/?tier=3&catid=19&pcid=16&prodid=993)).

![The Phidgets 24 V DC gear motor on its product page: 24V/5.1Kg-cm/588RPM, 4.25:1](./img/phidgets-motor.png)

A 24 V motor needs a 12–24 V step-up converter, such as
[this one on eBay](https://www.ebay.co.uk/itm/334688323208).

![A 12 V to 24 V step-up converter, 480 W, on its eBay page](./img/step-up-converter.png)

### MFA 12 V motor

This motor is mostly used by French users. You can get it from a couple of
places in Europe, or from the manufacturer:
[MFA 986D series](https://www.mfacomo.com/986d-series-dc-motor-gearbox-6-12v.html).
The manufacturer gives roughly 30% off if you order 5 or more.

Specs: 4:1 gearbox, 12 V, 1300 RPM, 3.3 kg·cm torque. You can likely add 10%,
because the tractor's voltage is around 13–14 V. That makes it less powerful
than the Phidgets, but good enough for U-turns.

It can easily draw 5–7 A at peak. On a v2 AIO board, make sure the board has
extra traces.

### AliExpress 12 V motor

[This motor on AliExpress](https://www.aliexpress.com/item/1005001644698564.html):
5.2:1 gearbox, 12 V, 950 RPM no-load speed.

![The drawing and spec table of the AliExpress motor, with the 5.2 reduction ratio and its 950 RPM no-load speed highlighted](./img/aliexpress-12v-motor.png)

### Other motors

We've seen all kinds of 12 V motors in use, from drills to the electric power
steering servo of an Opel Corsa C. The choice is yours.

## Mount the motor

For ideas on how to mount the motor to the wheel, see the
[STL file links and bracket ideas](https://discourse.agopengps.com/c/hardware/stl-file-links-and-bracket-ideas/39)
on the forum.

PotatoFarmer has made an awesome 3D-printed
[gear set and motor holder](https://discourse.agopengps.com/t/universal-fit-gear-system-with-quick-tach-motor-holder/6579).
There's also an
[STL for the MFA motor's small gear](https://discourse.agopengps.com/t/universal-fit-gear-system-with-quick-tach-motor-holder/6579/269).
Don't print it in PLA; use PETG or TPU.

If you prefer steel, see
[bricbric's designs](https://cults3d.com/en/users/entropiemaximun/creations):

![A steel bracket holding the motor below a 3D-printed gear on the steering wheel](./img/steel-motor-mount.png)

- If you don't have a bender:
  [Universal clutch](https://cults3d.com/en/3d-model/tool/universal-clutch)
- If you have a bender:
  [Universal clutch v2](https://cults3d.com/en/3d-model/tool/universal-clutch-v2-bending-steel)

See also the
[forum post](https://discourse.agopengps.com/t/small-teeth-and-friction-universal-mecanism/9669)
about it.

There's a useful
[mount for the MF 76-77](https://www.thingiverse.com/thing:5427025) on
Thingiverse:

![A 3D-printed gear on the steering wheel of a Massey Ferguson, with the motor's small gear below it](./img/mf-76-77-mount.png)

## Wire the motor

- **Wire size:** use at least 0.75 mm² wires. A 1.5 mm² wire is hard to fit into
  the Ampseal connector, so 1 mm² is likely good enough.
- **Direction:** it doesn't matter which motor wire goes where. You can reverse
  the direction in AgOpenGPS with **Invert Motor** (see
  [Auto Steer](/software/agopengps-orientation/auto-steer/#config)).
- **V4 board:** it can easily handle 12 V motors without extra traces. Power
  the Cytron through pin 18 of the Ampseal connector, which connects directly
  to the Cytron. Add a 10 A fuse before it.

## Freewheeling mods

When the motor isn't in use, it resists turning the steering wheel. With the
Cytron connected, it acts like a brake. You have a few options.

:::caution[Warning]
Playing with electronics is risky, so do so at your own risk.
:::

### Free wheel mod v0

bricbric's holder can physically detach the motor.

### Free wheel mod v1

Get a proper relay, such as the Bosch 0332019110. Trigger it with the Lock pin,
which is a switched 12 V output, and use it to disconnect one of your motor
wires.

### Free wheel mod v2

The newer AIO board has the option of connecting PWM2 to the Cytron for the
freewheeling mod ([video](https://www.youtube.com/watch?v=v6l7rEM7Ldk)).
On a v2.x board, see also the
[free wheel mod fix](/hardware/boards/all-in-one-boards/v2-issues-and-fixes/#free-wheel-mod-fix).

![The Cytron on the AIO board, with a blue jumper wire on the Cytron's input pins](../img/free-wheel-mod-v2.png)
