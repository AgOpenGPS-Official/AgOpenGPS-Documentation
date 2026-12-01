---
title: 'Ethernet Setup'
description: 'Give the tablet a fixed IP address and switch on UDP in AgIO, so it can talk to your modules over Ethernet.'
sidebar:
  order: 4
---

_Checked against AgIO 6.8.6._

Your [modules](/glossary/#module), such as the steer module or the all-in-one board, talk to AgIO
over an Ethernet cable. For that to work, the tablet and the modules need
addresses on the same network. This page shows you how to give the tablet its
address, set up AgIO for Ethernet and check that the modules answer.

## How it works

Every device on the network has an IP address of four numbers, such as
192.168.5.126. For AgIO and the modules to reach each other, all their
addresses must start with the same three numbers, and each device needs its own
last number. This shared part is called the **subnet**. The modules and AgIO
start with the subnet 192.168.5, and each module type has its own fixed last
number:

| Module                                             | Address           |
| -------------------------------------------------- | ----------------- |
| Steer module (also on boards with a GNSS receiver) | 192.168.5.**126** |
| GNSS receiver only                                 | 192.168.5.**120** |
| Machine module                                     | 192.168.5.**123** |
| IMU module                                         | 192.168.5.**121** |

The tablet needs an address on the same subnet, with a last number from 1 to 254
that no module uses. This guide uses 192.168.5.10. With more than one module,
an Ethernet switch connects them all to the tablet's Ethernet port.

Other subnets work too, as long as the tablet, AgIO and all modules use the same
one. Stay with 192.168.5 unless another network of the tablet, such as your
Wi-Fi, already uses it. Then choose a different one, for example 192.168.6, and
move AgIO and the modules over with **Set Subnet** (see
[The subnets don't match](#the-subnets-dont-match)).

![Diagram of the network in the tractor. The Windows tablet running AgIO, at 192.168.5.10, is connected by an Ethernet cable to an Ethernet switch, which is only needed with more than one module. The switch connects the steer module at 192.168.5.126 and, optionally, the machine module at 192.168.5.123 and the IMU module at 192.168.5.121. Together they form the Ethernet network with the subnet 192.168.5. Optionally, the tablet is also connected to the internet over Wi-Fi or mobile data, which is a separate network.](/diagrams/ethernet-network.drawio.svg)

In AgIO, this Ethernet connection is called UDP, after the way AgIO and the
modules send each other messages. UDP sends each message off straight away,
without setting up a connection first. If a cable is unplugged for a moment, the
messages simply start arriving again when it's back.

:::note[Video]{icon="youtube"}
A [video on YouTube](https://www.youtube.com/watch?v=kb54ZQuGYJE) shows this
setup with an older version of AgIO. Some dialogs look different now; the steps
on this page are checked against AgIO 6.8.6.
:::

## Give the tablet a fixed IP address

The numbers in the screenshots are the step numbers.

1. Connect the tablet to the Ethernet switch with a network cable, or directly
   to the module if you have only one. Make sure the modules and the switch
   have power.
2. In Windows, open **Settings** > **Network & internet** > **Ethernet**. If the
   tablet has more than one Ethernet adapter, choose the one connected to the
   modules.
3. Next to **IP assignment**, tap **Edit**.

   ![The Ethernet page of the Windows Settings, with IP assignment and its Edit button marked for step 3](./img/windows-ethernet.png)

4. Choose **Manual** and switch **IPv4** on.
5. Under **IP address**, enter the tablet's address, for example 192.168.5.10.
   Any last number from 1 to 254 that no module uses will do.
6. Under **Subnet mask**, enter 255.255.255.0. This tells Windows that the
   first three numbers are the subnet. Leave **Gateway** empty and everything
   else as it is.
7. Tap **Save**.

   ![The Edit IP settings dialog filled in: Manual, IPv4 on, IP address 192.168.5.10, subnet mask 255.255.255.0 and an empty gateway, with the fields for steps 4 to 7 marked](./img/windows-edit-ip.png)

Windows now shows the address under **IPv4 address**. It also shows **No
internet** for this connection: that's expected, because the modules don't
connect you to the internet.

<details>
<summary>Using the Control Panel instead</summary>

You can set the same address in the older network settings of the Control
Panel. Press <kbd>Windows</kbd> + <kbd>R</kbd>, enter `ncpa.cpl` and tap **OK**.
Once UDP is on, **Network Prop** in AgIO's Ethernet Configuration dialog opens
the same window.

1. Right-click (or press and hold) the adapter connected to the modules and
   choose **Properties**.

   ![The Network Connections window, with the Ethernet adapter marked for step 1](./img/windows-network-connections.png)

2. Select **Internet Protocol Version 4 (TCP/IPv4)**. Don't clear its check
   box.
3. Tap **Properties**.

   ![The Ethernet Properties dialog, with Internet Protocol Version 4 (TCP/IPv4) and the Properties button marked for steps 2 and 3](./img/windows-adapter-properties.png)

4. Choose **Use the following IP address**, enter the tablet's address (see
   step 5 above) as the **IP address** and 255.255.255.0 as the **Subnet
   mask**, and leave the **Default gateway** empty.
5. Tap **OK**, and **OK** again in the Ethernet Properties dialog.

   ![The Internet Protocol Version 4 (TCP/IPv4) Properties dialog with the fixed IP address 192.168.5.10 and subnet mask 255.255.255.0, marked for steps 4 and 5](./img/windows-ipv4-properties.png)

</details>

## Switch on UDP in AgIO

1. In AgIO, make sure you use a profile of your own, not the default profile.
   Otherwise AgIO asks you to choose or create one first (see **Profiles**
   under [Settings Menu](/software/agio-orientation/#settings-menu)).
2. Tap the network icon in the **Connections** area of the
   [main window](/software/agio-orientation/#main-display). While UDP is off,
   AgIO shows **Off** above it.

   ![The AgIO main window with UDP off, with the network icon marked for step 2](./img/agio-ethernet-udp-off.png)

3. In the Ethernet Configuration dialog, tap **UDP Off** so it turns green and
   shows **UDP Is On**. Leave the address under **Linux Only !** as it is: AgIO
   uses it to talk to AgOpenGPS on the same tablet.

   ![The small Ethernet Configuration dialog as it opens, with the red UDP Off button marked for step 3 and the green check mark marked for step 4](./img/agio-ethernet-udp-dialog.png)

4. Tap the green check mark. AgIO tells you it will restart; confirm with the
   check mark and AgIO restarts with UDP on.

AgIO restarts whenever you tap the check mark in this dialog, even if you
didn't change anything.

## Check that it works

**In the AgIO main window**, the network icon is green. Above it, AgIO lists the
tablet's IP addresses, which should include 192.168.5.10. The icons of your
modules turn green as soon as each module answers.

![The AgIO main window with UDP on: the network icon is green and the IP addresses above it include 192.168.5.10, and the module icons on the right are green](./img/agio-ethernet-connected.png)

**In the Ethernet Configuration dialog**, you can see what AgIO finds on the
network. Tap the network icon again to open it; with UDP on, it opens this
larger dialog instead. Every 3 seconds it sends a scan to all modules, on every
subnet, and shows:

- on the left, the tablet's network adapters, with 192.168.5.10 marked **Up**
- under **Module Scan**, every module that answered, with its address and a
  green status
- below the list, the subnet the modules reached the tablet on: 192.168.5
- at the bottom, AgIO's **Current Subnet**, 192.168.5, on a green background

![The Ethernet Configuration dialog when everything works, with the adapter 192.168.5.10, the modules found by the scan, the subnet 192.168.5 they reported and the green Current Subnet marked](./img/agio-ethernet-scan.png)

All fields are described under
[Ethernet (UDP) Setup Dialog](/software/agio-orientation/connections/#ethernet-udp-setup-dialog).

## If it doesn't work

### The subnets don't match

AgIO shows **No Adapter For This Subnet** above the **Current Subnet**, or the
modules appear in the scan with an address on another subnet, while their icons
in the main window stay red. AgIO, the modules or both use a different subnet
from the tablet.

Check first that the tablet has its fixed address (see
[Give the tablet a fixed IP address](#give-the-tablet-a-fixed-ip-address)).
Then let AgIO put everything on the tablet's subnet:

1. In the Ethernet Configuration dialog, wait until the modules appear under
   **Module Scan**.
2. Tap **Auto Fill New Subnet**. AgIO fills in the subnet the modules reached
   the tablet on, and a red exclamation mark appears above **Set Subnet**.
3. Tap **Set Subnet**. AgIO switches to this subnet and sends it to all modules,
   which save it and restart. Modules that were on another subnet move to it.
   After a few seconds, the **Current Subnet** turns green and the modules
   answer.

![The Ethernet Configuration dialog with No Adapter For This Subnet and the Current Subnet 10.0.0, after Auto Fill New Subnet filled in 192.168.5. The modules found by the scan, Auto Fill New Subnet with the filled-in subnet and Set Subnet are marked for steps 1 to 3.](./img/agio-ethernet-subnet-fix.png)

**Auto Fill New Subnet** stays grey until a module answers. You can also enter
the subnet under **Enter New Subnet Address** yourself and tap **Set Subnet**.

### No module answers the scan

- Check that the modules, and the switch if you use one, have power, and that
  all cables are plugged in.
- In the list of adapters on the left, check that the adapter with 192.168.5.10
  is **Up**. Tap **Filter** to show the adapters that are down, too.
- Open the [UDP Monitor](/software/agio-orientation/monitors/#udp-monitor) to see which
  messages arrive.

### The icon of a module you don't have stays red

AgIO shows the IMU, steer and machine modules by default. Hide the ones you
don't use in the
[expanded view of the main window](/software/agio-orientation/#main-display-expanded-view).

### Wi-Fi drops when the Ethernet cable is connected

If the tablet's Wi-Fi address disappears from AgIO's list as soon as the
modules are connected, Windows is switching off Wi-Fi because it prefers the
wired connection. AgOpenGPS needs both: Ethernet for the modules, Wi-Fi or
mobile data for the internet, for example for
[RTK corrections](/software/setup/rtk/).

1. Download the
   [registry fix](https://raw.githubusercontent.com/AgOpenGPS-Official/Boards/main/Misc/Network-Drop-Fix.reg).
2. Double-click the file and confirm that you want to add it to the registry.

The file sets the Windows policy value `fMinimizeConnections` under
`HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\WcmSvc\GroupPolicy`
to 0, which lets Windows keep several network connections at the same time.
