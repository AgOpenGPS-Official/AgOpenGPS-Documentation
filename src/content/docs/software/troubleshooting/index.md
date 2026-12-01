---
title: 'Troubleshooting'
description: 'Common problems and what to check.'
sidebar:
  order: 5
childList: true
---

## AgOpenGPS

- When running, my machine position shakes even when I'm not moving
  - Check that your F9P is updated correctly
    [here](/hardware/boards/configuring-boards/configuring-the-zed-f9p/)
  - Check that it's outputting at the right resolution/frequency (figure at the
    bottom showing 10 - if it's one, configure F9P properly)
    ![image](./img/agopengps-resolution.png)
  - Ensure the antennas have a good view of the sky and that NTRIP is enabled
    and sending corrections over UDP (or serial, if using USB)
    ![image](./img/agio-check-ntrip.png)
  - If using UDP, do NOT have USB connected at the same time. UDP is preferred,
    so disconnect all USB connections ![image](./img/agio-disconnect-usb.png)
