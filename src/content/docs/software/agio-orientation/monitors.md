---
title: 'Monitors'
sidebar:
  order: 3
---

## UDP Monitor

![image](./img/agio-udp-monitor.png)

1. Clear Screen

2. Save to UDP log in main program directory.

3. Show/Hide all NTRIP Traffic

4. Show/Hide NMEA traffic

5. Start/Stop logging of all UDP traffic.

6. Exit

## Serial Monitor

![image](./img/agio-serial-monitor.png)

![image](./img/agio-serial-monitor-legend.png)

1. Connect to any USB com port and see what is happening. Use 115200 [Baud](/glossary/#baud-rate) for
   Teensy and 38400 for Arduino.

2. If you touch the "Log" button - it will show you the incoming [NMEA](/glossary/#nmea) sentence
   data to AgIO.

3. You can save what was displayed to a log file zAgIO_SerialMon_log.txt saved
   in the main program folder.

4. Touch the Garbage can to delete the window contents.

5. Help. Brings up this page in the Wiki.

6. If the Ethernet Setup dialog is open, and the Serial Monitor, and you are
   connected to the Nano USB of the steer module, you will be able to see a few
   diagnostic items like IP and Subnet, ADS1115 count value, Current A/D Value,
   and the Switch Byte. It gets updated every 2 seconds as the Scan is sent to
   the module.

![image](./img/agio-diagnostic.png)
