---
title: 'Troubleshooting'
description: 'Common problems, what to check, and how to ask for help.'
---

This page lists common problems with AgOpenGPS, AgIO and the hardware, sorted by
what you see, with what to check for each. If nothing here helps,
[ask the community](#how-to-ask-for-help).

## Problems during setup

Each setup guide ends with the common problems of its topic:

- [Install](/software/setup/install/#if-it-doesnt-work) – AgOpenGPS doesn't
  start or Windows blocks it.
- [Update](/software/setup/update/#if-it-doesnt-work) – The updater fails or
  something is wrong after the update.
- [Ethernet](/software/setup/ethernet/#if-it-doesnt-work) – The modules don't
  answer or their icons stay red.
- [RTK corrections](/software/setup/rtk/#if-it-doesnt-work) – AgIO doesn't
  connect to the caster or there's no RTK fix.

## AgOpenGPS has no position

![AgOpenGPS with a crossed-out position pin and an arrow pointing to the AgIO button](./img/agio-not-running.png)

AgOpenGPS shows a crossed-out position pin and `<-- AgIO ?`. This doesn't just
mean "Is AgIO running?". It means that AgOpenGPS receives no position, and that
can have several causes:

1. AgIO isn't running. Start it with the **AgIO** button the arrow points to.
2. AgIO runs, but doesn't get any data from the GNSS receiver. Check the network
   settings, see [Ethernet Setup](/software/setup/ethernet/).
3. AgIO gets data, but the receiver can't find its position. Make sure the
   antennas are outside with a clear view of the sky.

## The position shakes when standing still

- Check that the F9P is updated and configured correctly, see
  [Configuring the F9P](/hardware/boards/configuring-boards/configuring-the-zed-f9p/).
- Check the [update rate](/software/agopengps-orientation/#view-options). It
  should show 10 positions per second. If it shows only 1, the F9P isn't
  configured correctly.
- Make sure the antennas have a clear view of the sky and that the RTK
  corrections reach the receiver, see
  [Check that it works](/software/setup/rtk/#check-that-it-works) in the RTK
  guide.
- If the receiver is connected over Ethernet (UDP), don't connect it over USB at
  the same time. Disconnect all USB cables.

## The USB connection drops

In the tractor, vibration can make USB plugs come loose, and the connection is
lost for a moment. When it comes back, you may have to restart the connection in
AgIO. If you're building a board, connect it over
[Ethernet](/software/setup/ethernet/) instead.

## The Teensy shows "Swapping GPS ports"

The Teensy gets no valid data from the GNSS receiver, so every 10 seconds it
tries the other GNSS port. You see this message when you watch the Teensy in the
[Serial Monitor](/software/agio-orientation/monitors/#serial-monitor). Review
the flashing process in
[Configuring the F9P](/hardware/boards/configuring-boards/configuring-the-zed-f9p/)
and make sure the correct configuration files are loaded.

## How to ask for help

The problem you have has probably come up before, so first search this
documentation (search at the top of the page). If you're still stuck, there's a
great community of people willing to help you on the
[Discourse forum](https://discourse.agopengps.com) and in the
[Telegram group](https://t.me/AgOpenGPSInternational).

Make your question as descriptive as possible. Everyone's equipment and
experience are different, so assuming "someone will just know what I mean" can
lead to frustration and put people off getting involved.

Questions like these are hard to answer:

- I built my board and it's not working, help!!
- I turned it on and there's a red light, I'm not sure what to check.
- I wired it all up, and the tractor isn't steering.

A question like this gets a faster answer:

> I built the new Micro all-in-one board, it was assembled at JLCPCB. The
> following components were missing (list them). I've followed the wiring guide
> and believe it to be correct. When I plug it in to 12V, the green light
> illuminates, but when I press the MA button on the Cytron, the motor doesn't
> turn the steering wheel, but my multimeter shows 12V out on the Cytron.
> AgOpenGPS is detecting the board, but it won't steer the tractor. Here's a
> photo of my board, can anyone advise?

When asking for help, there's no such thing as "too much information". But
there sure is "too little"!
